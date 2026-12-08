# Week 2 Progress (02/12 – 08/12)
## Done
- start.sh: internal bridge network, named volumes, PostgreSQL, pg_isready wait (idempotent)
- stop.sh / status.sh / reset.sh / push.sh – all shellcheck clean
- Multi-stage Dockerfile, hardened app container (non-root uid 10001, read-only, no capabilities)
- ./sis wrapper using docker exec
- First Docker Hub image (amd64 + arm64): https://hub.docker.com/r/KULLANICI_ADIN/sis-project-app
## Verified
- start.sh twice in a row: second run reuses everything, no errors
- stop.sh keeps the data volume; reset.sh asks for confirmation
## Next week
- Database layer, CRUD, validation, transactions, tests, CI, documentation, v1.0