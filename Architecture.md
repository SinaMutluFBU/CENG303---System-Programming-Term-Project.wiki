# Architecture
Two containers on a private Docker network, orchestrated only with Bash (no Compose).

| Component | Details |
|---|---|
| sis-db | Official postgres:latest image; data in named volume sis-db-data mounted at /var/lib/postgresql (PostgreSQL 18 layout) |
| sis-app | Own multi-stage image (C++ CLI + libpqxx); runs as uid 10001, read-only root FS, all capabilities dropped |
| sis-net | User-defined bridge network, --internal (no internet access, DB port not published) |
| ./sis | Host wrapper: forwards each command with docker exec into sis-app |

## Why
- **pg_isready over TCP:** during first initialisation PostgreSQL runs a temporary server on the Unix socket only; checking TCP waits for the real server.
- **Idempotent scripts:** every resource is inspected first and only created if missing.
- **Multi-arch image:** built for amd64 and arm64 so it runs on Intel/AMD PCs and Apple Silicon Macs.
- **Decisions:** see issues labelled `decision` (#5, #6).