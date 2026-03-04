Get pg_timers installed and schedule your first timer in 5 minutes.

## Prerequisites

- PostgreSQL 15, 16, 17, or 18
- Superuser access (required for `shared_preload_libraries` and `CREATE EXTENSION`)

## Install

### Docker (recommended)

Pre-built images are published to GHCR for PostgreSQL 15–18 on amd64 and arm64:

```bash
docker run -d --name pg \
  -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=mydb \
  ghcr.io/proventuslabs/pg_timers:18 \
  -c shared_preload_libraries=pg_timers \
  -c pg_timers.database=mydb
```

For a specific version: `ghcr.io/proventuslabs/pg_timers:18-0.1.0`

### Kubernetes (CloudNativePG)

pg_timers ships as a standalone extension image for CloudNativePG's ImageVolume feature. See the [example manifest](https://github.com/proventuslabs/pg_timers/blob/main/examples/cnpg-cluster.yaml) for a ready-to-use `Cluster` spec.

### PGXN

```bash
pgxn install pg_timers
```

Requires build tools and PostgreSQL development headers on the target machine.

### From Source

Requires PostgreSQL development headers (`postgresql-server-dev-XX`) and `pg_config` on your PATH.

```bash
git clone https://github.com/proventuslabs/pg_timers.git
cd pg_timers
make USE_PGXS=1
sudo make USE_PGXS=1 install
```

### Local Development

```bash
git clone https://github.com/proventuslabs/pg_timers.git
cd pg_timers
docker compose --profile dev up -d
```

This starts PostgreSQL 18 with pg_timers preloaded on port `5433`.

## Configure PostgreSQL

Add to `postgresql.conf`:

```ini
shared_preload_libraries = 'pg_timers'
pg_timers.database = 'mydb'   # default: 'postgres'
```

Restart PostgreSQL — `shared_preload_libraries` requires a full restart.

## Create the Extension

Connect to your database and run:

```sql
CREATE EXTENSION pg_timers;
```

This creates the `timers` schema with the `timers.timers` table and the three API functions.

**Access control:** Timer actions execute as the user who scheduled them (recorded in the `scheduled_by` column). By default, only the extension owner (superuser) can use the API. Grant access to trusted roles:

```sql
GRANT EXECUTE ON FUNCTION timers.schedule_at(timestamptz, text, bigint, integer) TO my_app_role;
GRANT EXECUTE ON FUNCTION timers.schedule_in(interval, text, bigint, integer) TO my_app_role;
GRANT EXECUTE ON FUNCTION timers.cancel(bigint, bigint) TO my_app_role;
GRANT SELECT ON timers.timers TO my_app_role;
```

## Schedule Your First Timer

### Fire at a specific time

```sql
SELECT timers.schedule_at(
  now() + interval '10 seconds',
  $$INSERT INTO my_log (msg) VALUES ('hello from pg_timers')$$
);
-- Returns: timer_id (bigint)
```

### Fire after a delay

```sql
SELECT timers.schedule_in(
  interval '30 seconds',
  $$UPDATE accounts SET status = 'expired' WHERE id = 42$$
);
```

### Cancel a pending timer

```sql
SELECT timers.cancel(1);
-- Returns: true if cancelled, false if already fired/cancelled/not found
```

## Verify

Check the timers table to see your scheduled timers and their status:

```sql
SELECT id, fire_at, status, action FROM timers.timers ORDER BY fire_at;
```

Status values: `0` = pending, `1` = fired, `2` = failed, `3` = cancelled.

Check if any timers have failed:

```sql
SELECT id, action, error FROM timers.timers WHERE status = 2;
```

## Next Steps

- [[API Reference]] — Full function signatures and table schema
- [[Configuration]] — Tune batch size and check intervals
- [[Safety and Recovery]] — Understand crash recovery and idempotency
