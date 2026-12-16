# Testing
- **Unit (27):** validator, argument parser, CSV reader, App against an in-memory repository, config quoting
- **Integration (12):** real PostgreSQL in isolated schema `sis_test` — CRUD, duplicate ID / e-mail, rollback of a failed update, atomic import, unreachable server
- Run: `./scripts/test.sh` (inside Docker) — result: 100% tests passed, 0 failed out of 39
- CI runs the same tests on every push and pull request