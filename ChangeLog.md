PgProxy
==============================================

Unreleased - dependency upgrades (2026-12-26)
----------------------------------------------
* Upgrade direct dependencies to latest: go-mysql-org/go-mysql v1.7.0 -> v1.17.1, go-sql-driver/mysql v1.6.0 -> v1.11.0, jackc/pgx/v4 v4.18.1 -> jackc/pgx/v5 v5.14.0, pingcap/errors to v0.11.5-0.20260310054046-9c8b3586e4b2; indirect dependencies updated accordingly; go directive bumped 1.18 -> 1.27.3.
* Migrate pgx v4 API to v5: `pgxpool.ConnectConfig` -> `pgxpool.NewWithConfig` in `cmd/replay/replay.go` and `incoming/mysql.pgbackend.go`.
* Behavior note: pgx v5 creates connection pools lazily, so `NewPgBackend` no longer dials PostgreSQL at startup (pgx v4 `ConnectConfig` did). A bad DSN now surfaces on first query instead of at construction.
* Why: keep the project on maintained dependency versions; pgx v4 and go-mysql v1.7 are no longer receiving fixes.
* Verified: `go build ./...` passes; `go mod tidy -diff` reports no changes; changed files are `gofmt` clean. `go vet ./...` (main.go:210 unreachable code), `translator` `TestExampleSet` panic, and `incoming` `TestSample` failure were verified to fail identically on master b60a26c — pre-existing issues unrelated to this upgrade (they need follow-up on separate branches).

0.0.1(in progress)
----------------------------------------------
* [X] MySQL direct proxy fundamental
  * [X] connection phase
  * [X] command phase
* [X] MySQL protocol fundamental support
* [X] MySQL SQL Sniffer fundamental
* [ ] Pg sql replay from sql sniffer: verify mysql compatibility
