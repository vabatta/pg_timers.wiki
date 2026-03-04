This page covers the internal design of pg_timers: how the background worker operates, how shared memory coordinates signaling, and how timer actions are executed.

## Component Overview

The extension consists of three C source files and one header:

| File | Purpose |
|------|---------|
| `src/pg_timers.h` | Shared state struct, status constants, exported function signatures |
| `src/pg_timers.c` | Module initialization, GUC definitions, shared memory setup, worker registration |
| `src/bgworker.c` | Background worker main loop, timer execution engine, SPI queries |
| `src/functions.c` | SQL-callable C functions (`schedule_at`, `schedule_in`, `cancel`) |

## Shared Memory Structure

pg_timers allocates a single shared memory segment (`PgTimersSharedState`) accessible to all backends and the background worker:

```c
typedef struct PgTimersSharedState {
    LWLock     *lock;             // Protects all fields below
    Latch      *bgworker_latch;   // Worker's latch (NULL when worker is down)
    TimestampTz next_fire_at;     // Earliest pending timer (0 = none)
    bool        worker_attached;  // Worker is running
    pid_t       worker_pid;       // Worker's process ID
} PgTimersSharedState;
```

- **LWLock**: A named tranche (`"pg_timers"`) with a single lock. Acquired exclusively for brief reads and writes to the shared state. Backends acquire it when signaling; the worker acquires it when updating `next_fire_at`.
- **Latch**: Points to the worker's `MyLatch`. Backends call `SetLatch()` to wake the worker. Set to `NULL` when the worker isn't running.
- **next_fire_at**: The timestamp of the earliest pending timer. `0` means no pending timers. Used by backends to decide whether to signal the worker (only signal if the new timer is sooner).

### Initialization Flow

```mermaid
sequenceDiagram
    participant PG as PostgreSQL
    participant Init as _PG_init()
    participant SHM as Shared Memory

    PG->>Init: shared_preload_libraries loading
    Init->>Init: Define GUCs
    Init->>SHM: shmem_request → reserve space + LWLock tranche
    Init->>PG: Register background worker
    PG->>SHM: shmem_startup → init struct (lock, latch=NULL, next_fire_at=0)
```

## Background Worker Lifecycle

### Registration

In `_PG_init()`, the worker is registered with:

- **Name**: `"pg_timers worker"`
- **Flags**: `BGWORKER_SHMEM_ACCESS | BGWORKER_BACKEND_DATABASE_CONNECTION`
- **Start time**: `BgWorkerStart_RecoveryFinished` (after WAL recovery completes)
- **Restart time**: 5 seconds (automatic restart on crash)
- **Database**: Connects to `pg_timers.database` GUC value

### Startup

When PostgreSQL starts the worker (`pg_timers_bgworker_main`):

1. Installs SIGTERM handler (`pqsignal`)
2. Unblocks signals (`BackgroundWorkerUnblockSignals`)
3. Connects to the database (`BackgroundWorkerInitializeConnection`)
4. Registers exit callback (`on_shmem_exit`)
5. Acquires LWLock, stores `MyLatch` in shared state, sets `worker_attached = true` and `worker_pid`
6. Enters main loop

### Main Loop

```mermaid
flowchart TD
    A[Enter main loop] --> B{got_sigterm?}
    B -- No --> C[CHECK_FOR_INTERRUPTS]
    C --> D["tick() → process expired timers"]
    D --> E["WaitLatch(timeout_ms)"]
    E --> F{Wake reason?}
    F -- "Latch set (new timer)" --> G[ResetLatch]
    F -- "Timeout (timer due)" --> G
    F -- "Postmaster death" --> H["proc_exit(1)"]
    G --> B
    B -- Yes --> I["proc_exit(0)"]
```

The worker alternates between processing timers (`tick()`) and sleeping (`WaitLatch`). It wakes on three conditions:
- **Latch set** — a backend signaled that a new timer was inserted
- **Timeout** — the next timer is due
- **Postmaster death** — PostgreSQL is shutting down

### Shutdown

```mermaid
sequenceDiagram
    participant PM as Postmaster
    participant BW as Background Worker
    participant SHM as Shared Memory

    PM->>BW: SIGTERM
    BW->>BW: Set got_sigterm, wake latch
    BW->>BW: Main loop exits
    BW->>SHM: Clear worker_attached, bgworker_latch, worker_pid
    BW->>BW: proc_exit(0)
```

## Tick Phases

Each call to `tick()` is a single transaction that processes expired timers and computes the next sleep duration. It runs in four phases:

```mermaid
flowchart LR
    A["Phase 1<br/>Fetch expired"] --> B["Phase 2<br/>Execute actions"]
    B --> C["Phase 3<br/>Query next fire time"]
    C --> D["Phase 4<br/>Compute timeout"]
```

### Phase 1: Fetch Expired Timers

```sql
SELECT id, shard_key, action
FROM timers.timers
WHERE status = 0 AND fire_at <= clock_timestamp()
ORDER BY fire_at
LIMIT $1  -- pg_timers.max_timers_per_tick
FOR UPDATE SKIP LOCKED
```

Fetches up to `max_timers_per_tick` expired timers, oldest first, acquiring row locks. `SKIP LOCKED` skips any timers currently locked by a concurrent `cancel()` call. Row locks are held until the tick transaction commits, preventing cancel races. Results are copied into `TopTransactionContext` memory.

### Phase 2: Execute Actions

For each fetched timer:

1. `execute_timer_action(action)` runs the SQL inside a **subtransaction** (`BeginInternalSubTransaction`)
2. On success: `ReleaseCurrentSubTransaction()`, then mark as fired:
   ```sql
   UPDATE timers.timers SET status = 1, fired_at = clock_timestamp()
   WHERE id = $1 AND shard_key = $2 AND status = 0
   ```
3. On failure: `RollbackAndReleaseCurrentSubTransaction()`, capture error, then mark as failed:
   ```sql
   UPDATE timers.timers SET status = 2, fired_at = clock_timestamp(), error = $3
   WHERE id = $1 AND shard_key = $2 AND status = 0
   ```

Each timer runs in its own subtransaction, so one failure doesn't affect others.

### Phase 3: Query Next Fire Time

```sql
SELECT min(fire_at) FROM timers.timers WHERE status = 0
```

Gets the earliest remaining pending timer. Returns `NULL` if none exist.

### Phase 4: Compute Timeout

- If no pending timers: sleep indefinitely (or up to `check_interval_ms` if set)
- If pending: compute milliseconds until `next_fire_at`, clamped to `check_interval_ms` if set
- If the computed timeout would overflow (far-future timer): cap to `INT_MAX` (~24.8 days), then recompute on next wake
- If overdue (negative delta): return 0 (wake immediately)
- Updates `next_fire_at` in shared state under LWLock

Returns `timeout_ms` to the main loop for `WaitLatch`.

## Latch Signaling Flow

When a backend inserts a timer, the signal is **deferred until after the transaction commits** via `RegisterXactCallback`. This ensures the timer row is visible to the worker's snapshot when it wakes:

```mermaid
sequenceDiagram
    participant BE as Backend
    participant SHM as Shared Memory
    participant BW as Worker

    BE->>BE: INSERT INTO timers.timers
    BE->>BE: Record pending_fire_at
    BE->>BE: COMMIT
    Note over BE: XactCallback fires
    BE->>SHM: LWLockAcquire(exclusive)
    alt fire_at < next_fire_at
        BE->>SHM: Update next_fire_at
    end
    BE->>SHM: Copy latch ptr + pid
    BE->>SHM: LWLockRelease
    BE->>BW: kill(pid, 0) verify alive
    BE->>BW: SetLatch(latch) → wake
    BW->>BW: ResetLatch
    BW->>BW: tick()
    BW->>BW: WaitLatch(next timeout)
```

Key design points:
- The signal is deferred to `XACT_EVENT_COMMIT` so the timer row is guaranteed visible when the worker queries
- On `XACT_EVENT_ABORT`, the pending signal is discarded
- Multiple inserts in one transaction track the earliest `fire_at`
- `SetLatch()` is called **outside** the LWLock to minimize lock hold time
- A `kill(pid, 0)` check ensures the worker process is still alive before accessing its latch
- The worker only wakes if the new timer is sooner than the current `next_fire_at`

## Prepared SPI Statements

The worker maintains four prepared statements across its lifetime:

| Plan | SQL | Args | Prepared On |
|------|-----|------|-------------|
| `fetch_plan` | `SELECT id, shard_key, action FROM timers.timers WHERE status = 0 AND fire_at <= clock_timestamp() ORDER BY fire_at LIMIT $1 FOR UPDATE SKIP LOCKED` | INT4 | First tick |
| `mark_fired_plan` | `UPDATE timers.timers SET status = 1, fired_at = clock_timestamp() WHERE id = $1 AND shard_key = $2 AND status = 0` | INT8, INT8 | First successful fire |
| `mark_failed_plan` | `UPDATE timers.timers SET status = 2, fired_at = clock_timestamp(), error = $3 WHERE id = $1 AND shard_key = $2 AND status = 0` | INT8, INT8, TEXT | First failed fire |
| `next_fire_plan` | `SELECT min(fire_at) FROM timers.timers WHERE status = 0` | (none) | First tick |

Plans are prepared lazily (`prepare_once`) and kept alive via `SPI_keepplan()`, persisting across `SPI_finish()`/`SPI_connect()` cycles for the worker's entire lifetime.
