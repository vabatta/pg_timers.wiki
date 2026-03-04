All functions and objects live in the `timers` schema.

## Functions

### `timers.schedule_at`

Schedule a SQL action to execute at a specific timestamp.

```sql
timers.schedule_at(
  fire_at    timestamptz,
  action     text,
  shard_key  bigint  DEFAULT 0,
  timeout_ms integer DEFAULT 0
) RETURNS bigint
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `fire_at` | `timestamptz` | When to execute the action |
| `action` | `text` | SQL statement to execute |
| `shard_key` | `bigint` | Distribution key for Citus (default `0`) |
| `timeout_ms` | `integer` | Statement timeout in ms for this action (`0` = no limit) |

**Returns** the `id` of the created timer (bigint).

**Behavior:**
- Inserts a row into `timers.timers` with `status = 0` (pending)
- Signals the background worker via latch if this timer is sooner than the current next-due timer
- The worker wakes and executes the action at or shortly after `fire_at`
- Far-future timers (up to year 294,276 AD, the `timestamptz` maximum) are valid; the worker sleeps in capped intervals until due

**Example:**

```sql
SELECT timers.schedule_at(
  '2025-06-15 09:00:00-04',
  $$NOTIFY reminders, 'meeting starting'$$
);
```

---

### `timers.schedule_in`

Schedule a SQL action to execute after a delay from now.

```sql
timers.schedule_in(
  fire_in    interval,
  action     text,
  shard_key  bigint  DEFAULT 0,
  timeout_ms integer DEFAULT 0
) RETURNS bigint
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `fire_in` | `interval` | Delay from now until execution |
| `action` | `text` | SQL statement to execute |
| `shard_key` | `bigint` | Distribution key for Citus (default `0`) |
| `timeout_ms` | `integer` | Statement timeout in ms for this action (`0` = no limit) |

**Returns** the `id` of the created timer (bigint).

**Behavior:**
- Computes `fire_at` as `clock_timestamp() + fire_in` — uses wall-clock time, not transaction time (`now()`)
- Otherwise identical to `schedule_at`

**Example:**

```sql
SELECT timers.schedule_in(
  interval '5 minutes',
  $$DELETE FROM sessions WHERE expires_at < now()$$
);
```

---

### `timers.cancel`

Cancel a pending timer before it fires.

```sql
timers.cancel(
  timer_id  bigint,
  shard_key bigint DEFAULT 0
) RETURNS boolean
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `timer_id` | `bigint` | ID of the timer to cancel |
| `shard_key` | `bigint` | Must match the timer's shard_key (default `0`) |

**Returns** `true` if the timer was pending and is now cancelled, `false` otherwise.

**Behavior:**
- Executes `UPDATE timers.timers SET status = 3 WHERE id = $1 AND shard_key = $2 AND status = 0`
- Returns `true` only if exactly 1 row was updated
- Returns `false` if the timer doesn't exist, has already fired, already failed, or was already cancelled
- Race-safe: if `cancel` and the background worker fire concurrently, exactly one succeeds (see [[Safety and Recovery]])

**Example:**

```sql
SELECT timers.cancel(42);
-- true  → was pending, now cancelled
-- false → already fired, failed, cancelled, or not found
```

---

**All three functions are:**
- Language: C
- Volatility: VOLATILE
- Strictness: STRICT (returns NULL if any argument is NULL)
- Access: `PUBLIC` is revoked at install time; grant to trusted roles explicitly

**Security note:** Timer actions are executed by the background worker as the user who scheduled them (recorded in the `scheduled_by` column), not as the superuser. If the scheduling role is dropped, the timer fails with an error. Use the `timeout_ms` parameter to limit runaway queries.

## Table: `timers.timers`

| Column | Type | Default | Nullable | Description |
|--------|------|---------|----------|-------------|
| `id` | `bigint` | `GENERATED ALWAYS AS IDENTITY` | No | Auto-incrementing timer ID |
| `shard_key` | `bigint` | `0` | No | Distribution key for Citus |
| `fire_at` | `timestamptz` | — | No | When to execute |
| `action` | `text` | — | No | SQL statement to execute |
| `scheduled_by` | `name` | `session_user` | No | User who scheduled the timer |
| `timeout_ms` | `integer` | `0` | No | Statement timeout for action execution (0 = no limit) |
| `status` | `smallint` | `0` | No | Timer status (see below) |
| `created_at` | `timestamptz` | `clock_timestamp()` | No | When the timer was created |
| `fired_at` | `timestamptz` | — | Yes | When the timer actually executed (NULL until fired/failed) |
| `error` | `text` | — | Yes | Error message if `status = 2` |

**Primary key:** `(shard_key, id)` — shard key first for Citus compatibility.

## Index: `timers_pending_idx`

```sql
CREATE INDEX timers_pending_idx ON timers.timers (fire_at) WHERE status = 0;
```

Partial index covering only pending timers. This keeps lookups fast regardless of how many fired/failed/cancelled timers accumulate.

## Status Codes

```mermaid
stateDiagram-v2
    [*] --> Pending: schedule_at / schedule_in
    Pending --> Fired: action executed OK
    Pending --> Failed: action raised error
    Pending --> Cancelled: cancel()
    Fired --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

| Code | Name | Description | Transitions |
|------|------|-------------|-------------|
| `0` | Pending | Scheduled, waiting to fire | → 1 (fired), 2 (failed), 3 (cancelled) |
| `1` | Fired | Executed successfully | Final state |
| `2` | Failed | Executed but raised an error | Final state |
| `3` | Cancelled | Cancelled before execution | Final state |

States 1, 2, and 3 are terminal — no further transitions occur.

## Monitoring Queries

**Pending timers due soon:**

```sql
SELECT id, fire_at, action
FROM timers.timers
WHERE status = 0
ORDER BY fire_at
LIMIT 20;
```

**Recently failed timers:**

```sql
SELECT id, action, error, fired_at
FROM timers.timers
WHERE status = 2
ORDER BY fired_at DESC
LIMIT 10;
```

**Timer status summary:**

```sql
SELECT
  CASE status
    WHEN 0 THEN 'pending'
    WHEN 1 THEN 'fired'
    WHEN 2 THEN 'failed'
    WHEN 3 THEN 'cancelled'
  END AS status_name,
  count(*)
FROM timers.timers
GROUP BY status
ORDER BY status;
```

**Overdue timers (pending but past due):**

```sql
SELECT id, fire_at, clock_timestamp() - fire_at AS overdue_by, action
FROM timers.timers
WHERE status = 0 AND fire_at < clock_timestamp()
ORDER BY fire_at;
```
