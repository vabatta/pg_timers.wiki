pg_timers is designed for reliable timer execution. This page covers crash recovery, concurrency safety, and considerations for idempotent action design.

## Transactional Execution Model

Each tick (wake cycle) runs as a **single database transaction**:

1. `SPI_connect()` — begin transaction
2. Fetch expired timers
3. Execute each action in a subtransaction
4. Mark results (fired/failed)
5. Query next fire time
6. `SPI_finish()` — commit transaction

If the worker crashes or PostgreSQL shuts down mid-tick, the entire transaction rolls back via WAL recovery. No partial results are committed.

## Subtransaction Isolation

Each timer action runs inside its own subtransaction:

```
Tick Transaction
├── Subtransaction: Timer A action → success → ReleaseCurrentSubTransaction
├── Subtransaction: Timer B action → ERROR  → RollbackAndReleaseCurrentSubTransaction
└── Subtransaction: Timer C action → success → ReleaseCurrentSubTransaction
```

- Timer B's failure is caught and rolled back independently
- Timer B is marked `status = 2` (failed) with the error message stored in the `error` column
- Timers A and C succeed normally — they are not affected by B's failure
- All status updates (including B's failure marking) commit together at the end of the tick

## Crash Recovery

**Scenario:** The worker crashes (or PostgreSQL crashes) while processing timers.

**What happens:**

1. The in-progress tick transaction was never committed
2. WAL recovery rolls back all changes from that tick (including any status updates and action side effects within PostgreSQL)
3. All timers that were being processed remain `status = 0` (pending)
4. PostgreSQL restarts the background worker after 5 seconds (`bgw_restart_time`)
5. The worker reconnects, queries pending timers, and retries them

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

1. **Worker holds the lock first:** The worker's `FOR UPDATE` acquired the row lock during fetch. The cancel's UPDATE blocks until the worker's tick transaction commits. By then, `status = 1` (fired), and the cancel UPDATE matches zero rows — returns `false`.

2. **Cancel acquires the lock first:** The cancel UPDATE sets `status = 3` and holds the row lock. The worker's `FOR UPDATE SKIP LOCKED` skips this timer entirely — it is never fetched or executed.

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
