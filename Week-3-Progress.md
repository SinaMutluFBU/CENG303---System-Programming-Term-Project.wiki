# Week 3 Progress (09/12 – 18/12)
## Done
- Database layer (libpqxx): parameterised queries, transactions with automatic rollback, file logging
- CLI: add / get / list / update / delete / import with validation and exit codes
- 39 tests (27 unit + 12 integration), runnable in Docker with ./scripts/test.sh
- GitHub Actions CI: lint, build + tests against postgres:latest, Docker end-to-end, multi-arch publish
- README, INSTALL, MANUAL, demo script
- Release v1.0, image published to Docker Hub by CI