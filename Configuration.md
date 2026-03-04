pg_timers exposes four GUC (Grand Unified Configuration) parameters, all prefixed with `pg_timers.`.

## Parameters

### `pg_timers.database`

| Property | Value |
|----------|-------|
| Type | string |
| Default | `"postgres"` |
| Context | `POSTMASTER` |

The database the background worker connects to. The worker runs in exactly one database per PostgreSQL instance. Only timers created in this database are processed.

**Requires a full PostgreSQL restart to change.**

```ini
pg_timers.database = 'myapp'
```

---

### `pg_timers.max_timers_per_tick`

| Property | Value |
|----------|-------|
| Type | integer |
| Default | `64` |
| Range | 1 – 10000 |
| Context | `SIGHUP` |

Maximum number of expired timers fetched and executed per wake cycle (tick). Higher values increase throughput but lengthen individual tick durations.

**Reloadable** — apply with `SELECT pg_reload_conf()` or `pg_ctl reload`.

```ini
pg_timers.max_timers_per_tick = 256
```

---

### `pg_timers.check_interval_ms`

| Property | Value |
|----------|-------|
| Type | integer |
| Default | `0` (disabled) |
| Range | 0 – 2147483647 |
| Context | `SIGHUP` |

Maximum sleep time in milliseconds between ticks. When set to `0`, the worker sleeps until the next timer is due (or indefinitely if no timers are pending). When set to a positive value, the worker wakes at least this often, even if no timers are due.

Acts as a safety net to catch timers that might be missed due to edge cases (e.g., timers inserted during shutdown/restart transitions).

**Reloadable** — apply with `SELECT pg_reload_conf()` or `pg_ctl reload`.

```ini
pg_timers.check_interval_ms = 60000   # wake at least every 60s
```

---

### `pg_timers.action_timeout_ms`

| Property | Value |
|----------|-------|
| Type | integer |
| Default | `0` (disabled) |
| Range | 0 – 2147483647 |
| Context | `SIGHUP` |

Statement timeout in milliseconds applied to each timer action. When set to `0`, no timeout is enforced. When set to a positive value, each action is executed with `SET LOCAL statement_timeout = <value>` inside its subtransaction, killing runaway queries.

**Reloadable** — apply with `SELECT pg_reload_conf()` or `pg_ctl reload`.

```ini
pg_timers.action_timeout_ms = 30000   # kill actions after 30s
```

## Tuning Scenarios

### High-Throughput

Many timers firing per second. Maximize batch size to reduce per-tick overhead:

```ini
pg_timers.max_timers_per_tick = 1000
pg_timers.check_interval_ms = 0        # wake-on-demand is sufficient
```

### Latency-Sensitive

Timers must fire as close to their `fire_at` as possible. Keep batch size moderate so no single tick blocks for too long:

```ini
pg_timers.max_timers_per_tick = 32
pg_timers.check_interval_ms = 0
```

### Safety-Net Sweep

Belt-and-suspenders approach. Even if latch signaling is missed, the worker wakes periodically:

```ini
pg_timers.max_timers_per_tick = 64
pg_timers.check_interval_ms = 30000    # sweep every 30s regardless
```

## Full Example

```ini
# postgresql.conf
shared_preload_libraries = 'pg_timers'

pg_timers.database = 'production'
pg_timers.max_timers_per_tick = 128
pg_timers.check_interval_ms = 60000
pg_timers.action_timeout_ms = 30000
```
