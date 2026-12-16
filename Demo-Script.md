# Demo Script
See docs/DEMO.md in the repository. Summary:
1. `./scripts/start.sh` twice (idempotency), `./scripts/status.sh`
2. CRUD cycle with `./sis`, error cases with exit codes
3. `./sis import --file examples/students_bad.csv` → rollback
4. `./scripts/stop.sh` + `./scripts/start.sh` → data persists
5. `./scripts/test.sh` → 39/39