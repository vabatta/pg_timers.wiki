Guide for building, testing, and contributing to pg_timers.

## Prerequisites

- PostgreSQL 15–18 development headers
- C compiler (gcc or clang)
- GNU Make
- Docker and Docker Compose (for containerized development)

## Docker Compose

The fastest way to get a development environment:

```bash
# Start PostgreSQL with pg_timers loaded
make dev
# or: docker compose --profile dev up -d

# Connect via psql
make psql
# or: psql -h localhost -p 5433 -U postgres -d testdb

# Stop and clean up
make down
# or: docker compose --profile dev down -v
```

The dev container runs PostgreSQL 18 by default on port `5433` with:
- `shared_preload_libraries = 'pg_timers'`
- `pg_timers.database = 'testdb'`
- Password: `test`

To use a different PostgreSQL version:

```bash
PG_MAJOR=16 docker compose --profile dev up -d --build
```

## Nix Flake

If you use Nix, the flake provides dev shells for PostgreSQL 15–18:

```bash
nix develop          # PG 18 (default)
nix develop .#pg15   # PG 15
nix develop .#pg16   # PG 16
nix develop .#pg18   # PG 18
```

Each shell provides `pg_config`, development headers, `gcc`, `make`, and sets `USE_PGXS=1`.

## Building from Source

```bash
make USE_PGXS=1 clean
make USE_PGXS=1
sudo make USE_PGXS=1 install
```

Or use the Makefile shortcut:

```bash
make build
```

## Running Tests

Tests use [pgTAP](https://pgtap.org/) — a TAP-compliant testing framework for PostgreSQL.

### Via Docker Compose

```bash
make test
# or: docker compose --profile test run --rm test
```

This starts a PostgreSQL container, loads the extension, and runs all test files via `pg_prove`.

To test against a specific PostgreSQL version:

```bash
PG_MAJOR=15 make test
```

### Test Files

| File | Tests | What it covers |
|------|-------|----------------|
| `t/001_schema.sql` | 14 | Extension installed, schema exists, table columns and types, partial index |
| `t/002_functions.sql` | 9 | Function existence, signatures, C language implementation |
| `t/003_scheduling.sql` | 10 | schedule_at/in behavior, shard_key storage, cancel semantics |
| `t/004_integration.sql` | 3 | End-to-end: timer fires, failed timer marked, good timer marked |
| `t/005_check_interval.sql` | 3 | GUC default value, SIGHUP context, negative value rejection |

## CI

GitHub Actions runs tests against PostgreSQL 15, 16, 17, and 18 in parallel on every push and PR to `main`.

See `.github/workflows/ci.yml`. Each job runs:

```bash
PG_MAJOR=$version docker compose --profile test run --rm test
```

## Release Process

Releases are managed by [Release Please](https://github.com/googleapis/release-please):

```mermaid
flowchart LR
    A["Conventional Commits<br/>on main"] --> B["Release Please<br/>opens PR"]
    B --> C["Merge PR<br/>→ GitHub Release"]
    C --> D["Docker images<br/>GHCR"]
    C --> E["PGXN<br/>publish"]
    C --> F["CNPG images<br/>GHCR"]
```

1. Use [Conventional Commits](https://www.conventionalcommits.org/) in commit messages:
   - `feat: ...` — new features (minor bump)
   - `fix: ...` — bug fixes (patch bump)
   - `feat!: ...` or `BREAKING CHANGE:` — breaking changes (major bump)
2. Release Please opens a release PR that bumps `version.txt`, `pg_timers.control`, and `META.json`
3. Merging the release PR creates a GitHub Release and triggers:
   - **Docker images** → `ghcr.io/proventuslabs/pg_timers:{pg}-{version}` (PG 15–18, amd64+arm64)
   - **PGXN publish** → `pgxn install pg_timers` (requires `PGXN_USERNAME`/`PGXN_PASSWORD` secrets)
   - **CNPG extension images** → `ghcr.io/proventuslabs/pg_timers-cnpg:{pg}-{version}` for CloudNativePG ImageVolume

## Code Structure

```
pg_timers/
├── src/
│   ├── pg_timers.h       # Shared state struct, constants, function declarations
│   ├── pg_timers.c       # _PG_init, GUCs, shmem setup, worker registration
│   ├── bgworker.c        # Background worker main loop, tick(), SPI queries
│   └── functions.c       # SQL-callable C functions (schedule_at/in, cancel)
├── sql/
│   └── migrations/           # SQL migrations (stitched at build time)
│       ├── 001_table.sql
│       ├── 002_functions.sql
│       └── 003_permissions.sql
├── t/
│   ├── 001_schema.sql    # pgTAP schema tests
│   ├── 002_functions.sql # pgTAP function tests
│   ├── 003_scheduling.sql# pgTAP scheduling tests
│   ├── 004_integration.sql # End-to-end integration test
│   └── 005_check_interval.sql # GUC tests
├── examples/
│   └── cnpg-cluster.yaml # CloudNativePG Cluster example
├── Dockerfile            # Dev/test image (includes pgTAP)
├── Dockerfile.release    # Production image (multi-stage, minimal)
├── Dockerfile.cnpg       # CloudNativePG extension-only image
├── docker-compose.yml
├── Makefile
├── META.json             # PGXN metadata
├── flake.nix
├── pg_timers.control     # Extension metadata
└── .github/workflows/
    ├── ci.yml            # Test matrix (PG 15–18)
    └── release.yml       # Release: Docker, PGXN, CNPG images
```
