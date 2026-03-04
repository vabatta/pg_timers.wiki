pg_timers is designed for native compatibility with [Citus](https://www.citusdata.com/), the PostgreSQL extension for horizontal scaling.

## The `shard_key` Column

Every timer has a `shard_key` column (`bigint NOT NULL DEFAULT 0`). This serves as the distribution column when the timers table is distributed across Citus worker nodes.

The primary key is `(shard_key, id)` — shard key first — which is required by Citus for distributed tables (the distribution column must be part of all unique constraints).

All internal queries include `shard_key` in their WHERE clauses:

```sql
-- Mark fired (includes shard_key)
UPDATE timers.timers SET status = 1, fired_at = clock_timestamp()
WHERE id = $1 AND shard_key = $2 AND status = 0

-- Cancel (includes shard_key)
UPDATE timers.timers SET status = 3
WHERE id = $1 AND shard_key = $2 AND status = 0
```

This ensures all operations are single-shard queries, avoiding cross-node scatter-gather.

## Distributing the Timers Table

After creating the extension on all nodes:

```sql
SELECT create_distributed_table('timers.timers', 'shard_key');
```

This distributes timers across worker nodes based on `shard_key`.

## Per-Shard Timer Patterns

Use meaningful shard keys to co-locate related timers:

```sql
-- Timers for tenant 1 land on the same shard
SELECT timers.schedule_in(
  interval '1 hour',
  $$UPDATE tenants SET trial_expired = true WHERE id = 1$$,
  1  -- shard_key = tenant_id
);

-- Cancel requires the same shard_key
SELECT timers.cancel(timer_id, 1);
```

**Design tip:** Use tenant IDs, user IDs, or other natural partition keys as `shard_key` values to co-locate timers with related data.

## Multi-Node Execution

```mermaid
graph TD
    subgraph Coordinator
        C_BW["pg_timers worker"] --> C_S["Local shards"]
    end
    subgraph Worker Node 1
        W1_BW["pg_timers worker"] --> W1_S["Shards A, B"]
    end
    subgraph Worker Node 2
        W2_BW["pg_timers worker"] --> W2_S["Shards C, D"]
    end

    C_S -.-|"distributed via<br/>shard_key"| W1_S
    C_S -.-|"distributed via<br/>shard_key"| W2_S
```

Each Citus node (coordinator and workers) runs its own pg_timers background worker independently:

- Each node's worker queries only its local shards
- The partial index `timers_pending_idx` efficiently finds pending timers per node
- No cross-node communication is required for timer execution
- Each node processes its own subset of timers in parallel with other nodes

### Setup

1. Install pg_timers on every node (coordinator + workers)
2. Add to `postgresql.conf` on every node:
   ```ini
   shared_preload_libraries = 'pg_timers'
   pg_timers.database = 'mydb'
   ```
3. Create the extension and distribute:
   ```sql
   CREATE EXTENSION pg_timers;
   SELECT create_distributed_table('timers.timers', 'shard_key');
   ```

## Limitations

- **One worker per node** — each PostgreSQL instance runs a single pg_timers background worker. Timer execution on each node is sequential within a tick (up to `max_timers_per_tick` at a time).
- **Coordinator timers** — if the coordinator node holds shards (Citus reference tables or if using `shard_key = 0` default), those timers are processed by the coordinator's worker. Ensure pg_timers is configured on the coordinator if it holds timer data.
- **Single database** — the worker connects to one database per node. All timers must be in that database.
