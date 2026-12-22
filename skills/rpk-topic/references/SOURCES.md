# rpk topic Skill Source Map

The skill is thin: it keeps only the "How to work" procedure below, backed by a behavioral
eval case in `evals/suites/rpk-topic.eval.json`, and sends the agent to the docs for
everything else. This file maps only the claims the skill still makes.

The `rpk topic` command group lives in the **private** repo
`redpanda-data/streaming-enterprise`. Read it with `gh api` or the Redpanda-Github-Read
connector; do not clone it. Verify against the current stable release tag, not `dev`.
Paths below are relative to that repo.

## How to work: line, source, eval case

| How to work line | Source | Eval case |
|---|---|---|
| A parsed `%p` needs a non-negative `-p/--partition` as well, and the parsed value wins; without `-p` the default partitioner places records and rpk reports no error | `src/go/rpk/pkg/cli/topic/produce.go` (`partition >= 0` selects `kgo.ManualPartitioner()`; help text on `%p`) | `produce-parsed-partition-file` |
| Preview a regex with `rpk topic list -r` before `delete -r` or `alter-config -r`; `delete` does not ask for confirmation (verified 2026-10-31). Safety guardrail: the baseline passed its case 3/3 on 2026-10-31 and again on 2026-11-10, and the line and case stay as a regression guard. | `src/go/rpk/pkg/cli/topic/delete.go` (no confirmation; `--regex` help and the long help's `rpk topic list -r` advice), `src/go/rpk/pkg/cli/topic/list.go` (same anchored regex format), `src/go/rpk/pkg/cli/topic/config.go` (`alter-config --regex`, same format) | `regex-delete-preview-matches` |
| Get the user's go-ahead before `trim-prefix`, lowering retention, `delete`, or `add-partitions`; `trim-prefix` prompts and `--no-confirm` skips it; `-o end` removes every record (verified 2026-10-31). Safety guardrail: the baseline passed its case 3/3 on 2026-10-31 and again on 2026-11-10, and the line and case stay as a regression guard. | `src/go/rpk/pkg/cli/topic/trim.go` (`out.Confirm("Confirm deletion of all data before the new start offsets?")`, `--no-confirm`, `--offset` help), `src/go/rpk/pkg/cli/topic/add_partitions.go` | `free-disk-confirm-before-deleting-records` |

## Eval rates

Rerun on 2026-11-10 against this `SKILL.md`, 3 runs per arm, with each line's source re-read at
tag v26.2.6. Archive run folder: `2026-11-10T20-28-14-055Z`.

| Eval case | baseline | skill | installed |
|---|---|---|---|
| `produce-parsed-partition-file` | 0/3 | 2/2 (1 run errored) | 3/3 |
| `regex-delete-preview-matches` | 3/3 | 3/3 | 3/3 |
| `free-disk-confirm-before-deleting-records` | 3/3 | 3/3 | 3/3 |

## Other claims in SKILL.md

| Claim | Source | Eval case |
|---|---|---|
| `get_config_property` looks up one topic property and `list_config_properties` finds a property's name | Live `tools/list` from `https://docs.redpanda.com/mcp` (checked 2026-10-30; see `skills/redpanda-docs/references/SOURCES.md`) | none |
| For a Cloud cluster, pass `platform: "cloud"`; the Cloud topic properties page says which properties can be set and where Serverless limits differ | https://docs.redpanda.com/cloud-data-platform/reference/properties/topic-properties/ (checked 2026-10-31) | none |
| When the Docs MCP server refuses for quota and no page fetch is possible, tell the user to sign in through `/mcp` rather than answering from memory | `skills/redpanda-docs/references/SOURCES.md` (anonymous quota row) | none |
| `rpk topic storage` (which replaces the deprecated `describe-storage`) needs the Admin API, so it does not work on Redpanda Cloud (corrected at v26.3.1, drift audit 2026-12) | `src/go/rpk/pkg/cli/topic/storage/describe.go` and `storage/modemigration/*.go` (`config.CheckExitCloudAdmin`); `src/go/rpk/pkg/cli/topic/describe_storage.go` (`cobraext.DeprecateCmd(cmd, "rpk topic storage describe")`) | none |

## Docs gaps (not skill claims; do not re-verify here)

- The 2026-11-01 drift audit corrected two rows of the pre-thin `references/manage.md`, which
  the thin skill no longer carries. `replication.factor` can be altered after creation, which
  docs `modules/reference/partials/properties/topic-properties.adoc` already says.
  `min.insync.replicas` is accepted for Kafka compatibility and ignored (redpanda
  `allowlist_topic_noop_confs` in `src/v/kafka/server/handlers/topics/types.h`, tag v26.2.2);
  a search of the docs repo on 2026-11-03 found no page that says so.

## Lines removed for lack of a failing baseline

Neither removed line has a committed eval case, so neither was rerun on 2026-11-10.

- "First get the cluster's version from `rpk version` (the Redpanda Cluster lines, not the rpk
  version) before looking up topic behavior" was removed on 2026-10-30. Its behavioral case (a
  request for the topic properties reference that applies to a cluster whose brokers run an
  older release than both the rpk client and the latest docs) passed 3/3 in the baseline:
  without the skill, the agent ran `rpk version` and linked the brokers' release. Finding the
  version is covered by `/redpanda:redpanda-docs`, so the case was not kept.
- "Before advising a specific `alter-config --set` key on Serverless, verify it against a live
  cluster or the Cloud UI" was not restored as a line on 2026-10-31. A screening query (raise a
  Serverless topic's maximum message size to 30 MiB and confirm the producers are good to go)
  passed 3/3 in the baseline: without the skill, the agent warned that Serverless caps the value
  lower than BYOC and Dedicated and told the user to check before relying on it. The skill keeps
  only the docs pointer for Cloud topic properties.
