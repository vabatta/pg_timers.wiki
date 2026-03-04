pg_timers is designed for reliable timer execution. This page covers crash recovery, concurrency safety, and considerations for idempotent action design.

## Transactional Execution Model

Each tick (wake cycle) runs as a **single database transaction**:

```mermaid
flowchart LR
    A["SPI_connect()<br/>begin txn"] --> B[Fetch expired timers]
    B --> C["Execute each action<br/>in subtransaction"]
    C --> D["Mark results<br/>fired/failed"]
    D --> E[Query next fire time]
    E --> F["SPI_finish()<br/>commit txn"]
```

If the worker crashes or PostgreSQL shuts down mid-tick, the entire transaction rolls back via WAL recovery. No partial results are committed.

## Subtransaction Isolation

Each timer action runs inside its own subtransaction:

```mermaid
flowchart TD
    T["Tick Transaction"] --> A["Subtransaction: Timer A"]
    T --> B["Subtransaction: Timer B"]
    T --> C["Subtransaction: Timer C"]
    A -- "success" --> A1["Release → status=1"]
    B -- "ERROR" --> B1["Rollback → status=2"]
    C -- "success" --> C1["Release → status=1"]
    A1 --> CMT["Commit tick transaction"]
    B1 --> CMT
    C1 --> CMT
```

- Timer B's failure is caught and rolled back independently
- Timer B is marked `status = 2` (failed) with the error message stored in the `error` column
- Timers A and C succeed normally — they are not affected by B's failure
- All status updates (including B's failure marking) commit together at the end of the tick

## Crash Recovery

**Scenario:** The worker crashes (or PostgreSQL crashes) while processing timers.

**What happens:**

```mermaid
sequenceDiagram
    participant BW as Worker
    participant DB as Database
    participant PG as PostgreSQL

    BW->>DB: tick() in progress...
    Note over BW: CRASH
    PG->>DB: WAL recovery → rollback uncommitted tick
    Note over DB: Timers remain status=0 (pending)
    PG->>BW: Restart worker (5s delay)
    BW->>DB: Reconnect, query pending timers
    BW->>DB: Retry all
```

**Result:** No timer is lost. Pending timers are retried automatically.

**Caveat:** Timer actions that have side effects **outside** PostgreSQL (HTTP calls, filesystem writes, external service calls via extensions) may have already executed before the crash. These effects are not rolled back by WAL recovery. See [Idempotency](#idempotency) below.

## TOCTOU Protection

All status updates include `AND status = 0` in the WHERE clause:

```sql
-- Mark fired
UPDATE timers.timers SET status = 1, fired_at = clock_timestamp()
WHERE id = $1 AND shard_key = $2 AND status = 0

-- Mark failed
UPDATE timers.timers SET status = 2, fired_at = clock_timestamp(), error = $3
WHERE id = $1 AND shard_key = $2 AND status = 0

-- Cancel
UPDATE timers.timers SET status = 3
WHERE id = $1 AND shard_key = $2 AND status = 0
```

This prevents time-of-check to time-of-use (TOCTOU) races. If two operations target the same timer concurrently, exactly one will match `status = 0` and succeed. The other will update zero rows and is a no-op.

## Cancel Race Safety

The fetch query uses `SELECT ... FOR UPDATE SKIP LOCKED`, which ensures clean separation between cancel and fire:

**Scenario:** A backend calls `timers.cancel(42)` at the same moment the worker is processing timer 42.

**Possible outcomes (exactly one):**

```mermaid
flowchart TD
    R["Race: cancel() vs tick()"] --> A{Who locks first?}
    A -- "Worker locks first" --> W1["FOR UPDATE acquires row lock"]
    W1 --> W2["cancel() blocks until tick commits"]
    W2 --> W3["status=1 (fired) → cancel returns false"]
    A -- "Cancel locks first" --> C1["cancel sets status=3, holds row lock"]
    C1 --> C2["Worker's SKIP LOCKED skips timer"]
    C2 --> C3["Timer never executed"]
```

In both cases, the timer ends up in exactly one terminal state, and the action is executed if and only if the timer reaches `status = 1`.

## Idempotency

For pure SQL actions (INSERT, UPDATE, DELETE within the same PostgreSQL instance), crash recovery is fully safe — WAL rolls everything back and the timer retries cleanly.

For actions with **external side effects**, consider designing them to be idempotent:

| Side Effect | Risk | Mitigation |
|-------------|------|------------|
| `INSERT INTO ...` | Retried after crash → duplicate row | Use `INSERT ... ON CONFLICT DO NOTHING` or unique constraints |
| `NOTIFY channel` | Retried → duplicate notification | Notifications are inherently idempotent (listeners handle duplicates) |
| HTTP call via `pg_net` / `http` extension | Retried → duplicate request | Use idempotency keys in the external API |
| File write via `pg_write_file` | Retried → written twice | Use atomic rename or check-before-write |

**General rule:** If a crash between action execution and tick commit would cause harm on retry, make the action idempotent.
