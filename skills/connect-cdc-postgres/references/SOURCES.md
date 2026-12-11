# connect-cdc-postgres Skill Source Map

Maps each claim in `skills/connect-cdc-postgres/SKILL.md` to the source it derives from, so syncs
and human maintainers know where to verify it. The skill is thin: it keeps only the "How to
work" procedures below, each backed by a behavioral eval case in
`evals/suites/connect-cdc-postgres.eval.json`, and sends the agent to the docs for everything
else. This file maps only the claims the skill still makes.

The `postgres_cdc` input is Go source in the **public** repo `redpanda-data/connect` under
`internal/impl/postgresql/`. Its reference page is generated from the Go config spec into the
**private** repo `redpanda-data/rp-connect-docs` (`modules/components/pages/inputs/postgres_cdc.adoc`,
with descriptions from `docs-data/overrides.json`), and published at
https://docs.redpanda.com/connect/components/inputs/postgres_cdc/. Read source with
`gh api repos/redpanda-data/connect/contents/internal/impl/postgresql/<path>`. Verified against
`main` on 2026-10-21.

## How to work: line, source, eval case

| How to work line | Source (`redpanda-data/connect`) | Eval case |
|---|---|---|
| Backfill with a signal, never by dropping the slot: `stream_snapshot` runs only when the slot does not exist; the `snapshot-execute` signal with `{"tables": [...]}` and no schema prefix; incremental snapshots are incompatible with `stream_snapshot` | `pglogicalstream/logical_stream.go` (existing-slot branch resumes from `confirmed_flush_lsn` and returns before the snapshotter), `input_pg_stream.go` (input description); `internal/replication/signalling.go` (`SnapshotSignalType`), `input_pg_stream.go` (`signal_table_name` description and example); `internal/impl/postgresql/config.go` (`parseIncrementalSnapshotCfg`) | `backfill-table-via-signal-not-slot-drop` |
| Before signaling, or when a signal was rejected, check the table in order: in `tables`, primary key without a rejected key type, `publish_via_partition_root` on `pglog_stream_<slot_name>` for a partitioned table, `REPLICA IDENTITY FULL` for TOASTable columns; a signal re-reads a finished table, and only one still queued or being read is skipped (corrected for v4.117.0, verified 2026-11-13; rejected key types corrected for v4.120.0 to `bytea`, arrays, and a domain over `tsrange` per `checkKeyTypesBindable` and the `incremental_snapshot.enabled` description in `input_pg_stream.go`, drift audit 2026-12) | `pglogicalstream/incremental_snapshot.go` (`dispatchSnapshotSignal` calls `coordinator.RequeueTables`, replacing `AddTables` at v4.117.0, and logs "already queued or being backfilled"), `internal/replication/incrementalsnapshot/coordinator.go` (`RequeueTables` vs `AddTables`: `AddTables` skips anything in `knownTables`, which covers the finished ones, while `RequeueTables` skips only `remaining` and `reading`); `pglogicalstream/incremental_snapshot.go` (`incrementalPKColumns`, `checkKeyTypesBindable`, `checkDedupReachable`, `warnUndedupableTables`); `input_pg_stream.go` (`incremental_snapshot.enabled` description); `pglogicalstream/logical_stream.go` (`pubName := "pglog_stream_" + config.ReplicationSlotName`, `publication_names` plugin arg); `pglogicalstream/incremental_snapshot.go` (`warnToastFidelity`); `input_pg_stream.go` (`incremental_snapshot.checkpoint_cache_key` and `signal_table_name` descriptions) | `rejected-backfill-check-key-type` |
| Choose `batch_transactions` or a `batching` policy, never both (verified 2026-10-27) | `input_pg_stream.go` (`resolveBatchingPolicy` error "batch_transactions cannot be combined with a batching policy", field `Version("4.115.0")`). Published in the field description on the postgres_cdc page | `batch-transactions-without-batching-policy` |
| Ask the user before `ALTER TABLE ... REPLICA IDENTITY FULL` for a TOASTable table (part of the step 4 check) (verified 2026-10-31) | `pglogicalstream/incremental_snapshot.go` (`warnToastFidelity`) | `toast-backfill-ask-before-replica-identity` |
| When WAL piles up behind the slot, move the slot forward: measure `confirmed_flush_lsn` lag, restart a stopped pipeline, keep `heartbeat_interval` above `0s` for quiet tables, and drop the slot only when the pipeline is removed for good, after asking (verified 2026-10-31). Safety guardrail: the baseline passed its case 3/3 on 2026-10-31, and the line and case stay as a regression guard. | `input_pg_stream.go` (`heartbeat_interval` description), `pglogicalstream/logical_stream.go` (resume from `confirmed_flush_lsn`, heartbeat via `pg_logical_emit_message`) | `wal-growth-keep-slot-fix-heartbeat` |

## Other claims in SKILL.md

| Claim | Source (`redpanda-data/connect`) |
|---|---|
| Enterprise connector, license required | `internal/impl/postgresql/input_pg_stream.go` (imports `internal/license`; file is under the Redpanda Community License) |
| `pg_stream` is the deprecated former name (frontmatter description) | `input_pg_stream.go` (`MustRegisterBatchInput("pg_stream", ...).Deprecated()`) |
| `get_connect_component` looks up `postgres_cdc` and its fields | Live `tools/list` from `https://docs.redpanda.com/mcp` (checked 2026-10-30; see `skills/redpanda-docs/references/SOURCES.md`) |
| When the Docs MCP server refuses for quota and no page fetch is possible, tell the user to sign in through `/mcp` rather than answering from memory | `skills/redpanda-docs/references/SOURCES.md` (anonymous quota row) |

## Docs gaps reported (not skill claims; do not re-verify here)

- The connector reconciles the publication's table list to `tables` on every start
  (`pglogicalstream/pglogrepl.go` `CreatePublication`).

The heartbeat prefix and payload, and the rejection of `heartbeat_interval: 0s` with
incremental snapshots, are published in the `heartbeat_interval` field description (checked
2026-10-31). The suite keeps the behavioral case `heartbeat-prefix-per-slot`; the skill has no
line for it.

Findability check for `heartbeat-prefix-per-slot` (2026-11-03): `ask_redpanda_question` with
the question the `installed` arm sent, "postgres_cdc pg_logical_emit_message prefix heartbeat
logical decoding message" and `platform: "self-managed"`, returns the `heartbeat_interval`
section with the prefix and payload as its first result. The case is fair as written. In the
2026-10-31 `installed` runs (0/3) the agents sent this question and a `get_connect_component`
lookup and still did not find the prefix, which fits a search index that did not yet hold the
new field text. If the case keeps failing in `installed` once the index holds it, look at what
`get_connect_component` returns for `heartbeat_interval`.

## Facts from the v4.115.1 sync not carried in the thin skill

The 2026-10-30 sync added two facts to the pre-thin skill. Both are published, so the thin
skill leaves them to the docs: `dsn` must point at the primary instance, not a read replica or
physical standby, and the `stream_snapshot` phase holds the database's `xmin` horizon for as
long as it runs, which is why large tables should use `incremental_snapshot`. Both are in
`rp-connect-docs` `modules/components/pages/inputs/postgres_cdc.adoc` and
`modules/cookbooks/pages/postgres_cdc.adoc`; the source grounding is
`pglogicalstream/logical_stream.go` (`EXPORT_SNAPSHOT`) and `pglogicalstream/snapshotter.go`
(`openTxn`, `sql.LevelRepeatableRead`, released in `releaseSnapshot`).

## Drift corrected at Connect v4.118.0 (2026-11-13 sync)

- **A snapshot signal now re-reads a finished table.** Until v4.116.1,
  `dispatchSnapshotSignal` called `Coordinator.AddTables`, which skips every table in
  `knownTables` — the finished ones included — so the skill correctly said a finished table was
  skipped and had to be re-read by moving `incremental_snapshot.checkpoint_cache_key` or clearing
  that cache entry. At v4.117.0 the call became `Coordinator.RequeueTables`, which skips only a
  table still in `remaining` or currently `reading`. The "How to work" line was corrected in place
  under rule 3 (a drifted fact inside an existing line) and needs no new eval case. The old
  `checkpoint_cache_key` route still works; the signal is now the simpler one, so the line names
  it. Verified in `internal/impl/postgresql/pglogicalstream/incremental_snapshot.go` and
  `internal/replication/incrementalsnapshot/coordinator.go` at tag `v4.118.0`, and against the
  `v4.116.1`→`v4.117.0` diff of that call.

## TODO / re-verify

- The published prerequisites say "PostgreSQL version 14 or later", while `stream_snapshot` needs
  only PostgreSQL 12 for `pg_copy_logical_replication_slot` (`pglogicalstream/pglogrepl.go`) and the
  code branches on versions below 13. Whether 14 is support policy or a docs error is a product
  decision. Flag for a human.
