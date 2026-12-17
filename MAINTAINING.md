# Maintaining This Skills Repo

CI checks only skill frontmatter and size (`.github/workflows/validate-skills.yml`); nothing runs
the evals automatically. Skill accuracy is kept up over time by a **human + automation
process**: a monthly scheduled agent (a "routine") re-verifies every source-grounded skill
against its source and opens a PR for any fact that drifted, a second routine reviews that PR,
and a human reviews and merges. What a skill may carry depends on its format: a **thin** skill
(no reference files besides `SOURCES.md`) holds what an agent should *do*, not facts, while a
skill that is **not yet thin** also documents facts. A fact a thin skill needs that the docs
lack or state wrongly is a docs gap, reported for the docs, not a skill PR. This document is the
**plain-language overview** of that process (read this first); the routine definitions live in
the docs team's internal documentation (see [`skills-sync-routine.md`](./skills-sync-routine.md)
for the pointer), and the guardrails every routine inherits — including the public-surface
rule — live in the repo [`CLAUDE.md`](./CLAUDE.md).

## How the maintenance automation works

Two scheduled cloud routines (Claude Code "routines", stored in the claude.ai backend, run in
Anthropic's cloud — not on anyone's laptop) maintain this repo. With a human, they form a
**generator → critic → human loop**:

1. **The drift audit** (monthly) re-verifies *every* source-grounded skill against its source
   from scratch, in the ADP, Cloud, Core, and SQL skills. For each fact that drifted, it corrects
   or removes it, preferably by pointing at the docs page that states it, and opens one PR,
   titled `skills: drift audit (YYYY-MM)`, against `main`. It never adds a fact to a thin skill: a
   fact the published docs lack or state wrongly goes under "Docs gaps" in its provenance report.
   A new "How to work" line comes only with a draft behavioral eval case (see "Thin skills and the
   evals"). If nothing drifted, it opens no PR (a no-op is a success, not a failure) and still
   posts its report.
2. **The critic** (read-only, daily) reviews each drift audit PR: it re-verifies every claim
   against the product source and posts its review to a private standing issue in the docs team's
   standards repo (nothing is posted on the public PR). **It cannot approve, merge, or edit.**
3. **A human maintainer reviews and merges the PR.** The routines never merge their own work;
   merging (and responding to review comments) is always a human decision.

| Routine | Skills it covers | Source of truth | Schedule |
|---------|-----------------|-----------------|----------|
| Skills drift audit | every source-grounded skill (`skills/adp*`, `skills/cloud-serverless`, `skills/cloud-byoc`, `skills/cloud-dedicated`, `skills/streaming*`, `skills/rpk*`, `skills/sql*`; **not** `cloud-byoc-sizing`) | per skill's `SOURCES.md` (see "Source maps" below) | monthly, 1st |
| Skills sync critic | reviews drift audit PRs | per skill's `SOURCES.md` | daily, read-only |

Until late 2026 a weekly sync routine for each product also opened PRs here. They were retired
once the skills became thin: a thin skill holds behavior, not facts, so the drift audit and the
evals cover what is left. There is **no failure alerting**, so a silently-skipped run is caught
only by the weekly dashboard check (see "Operating the routines").

## The durability principle (why this differs from prose-docs automation)

**No skill hardcodes volatile specifics.** A thin skill carries no API surface at all: CLI flags,
service names, config-key names, endpoint paths, and enum values are facts, and they live in the
docs. A skill that is not yet thin documents the *shape and semantics* of an API surface (CLI
flags, service names, config-key names, endpoint paths, enum values), because those are stable,
until it is converted. Neither may **hardcode** values that rotate frequently (model lists,
category counts, pricing, region lists, version numbers, metric names, per-release property
*defaults*). Those are deferred
to **live introspection** (`rpk ai model list`, `rpk cloud region list`, `rpk <cmd> --help`, the
live `/metrics` endpoint, the auto-generated reference docs).

Consequence: **most product changes do NOT require a skill change.** The drift audit is built to
no-op on volatile-only churn — "documenting the changelog" is the #1 failure mode to avoid. This
rule is a HARD RULE in the repo `CLAUDE.md`, which every routine (and interactive session) inherits.

## The four-step verification process

Applied on **every** change, by the drift audit, the critic, and human maintainers alike:

1. **Grounded spec.** Identify the authoritative source paths (proto/Go/C++ source, generated docs,
   golden CLI snapshots). Write from source, not memory.
2. **Adversarial review at maximum effort.** Cross-check every command, flag, config key, endpoint,
   enum, and code example against the actual source. Assume the draft is wrong until source confirms.
3. **Coverage pass.** For a skill that is not yet thin, verify key enterprise differentiators and
   their nested settings are present. For a thin skill, verify the skill restates no facts beyond
   what its "How to work" lines need, and that each line still maps to a source and an eval case
   in `SOURCES.md`; feature coverage is the docs' job.
4. **Final verification.** Read as a user would: examples copy-pasteable, decision rules clear;
   re-confirm against the live surface where one exists.

## Source maps (`SOURCES.md`) — the contract between skills and source

Every source-grounded skill carries a `SOURCES.md` (at `skills/<name>/references/SOURCES.md`, or
`skills/adp*/SOURCES.md`) mapping each skill file to the exact source paths its claims derive from,
plus a **"Deferred to live introspection"** section (what NOT to hardcode) and a **"TODO / re-verify"**
section. This is what the drift audit and critic read first, and where a human starts
when re-verifying. **Every source-grounded skill has one** (ADP, Cloud, Core and SQL), and so does the `redpanda-docs` lookup skill, which the drift audit re-verifies too.
Each names its authoritative source repo(s):

- **ADP / Cloud** → `cloudv2` (+ `cloud-docs`), private.
- **Core** → `redpanda-data/redpanda` (public) + `docs` (private). A release counts as shipped once the
  release-notes page has a `== vX.Y.Z (date)` section for it. `v26.2.2` is the last release published
  as a GitHub Release, and the public repo carries no tag or branch head for later releases, so verify
  in this order: the public source at the release's tag, when one exists; otherwise the generated docs
  in `docs` (property partials, rpk reference), but only once the commit that last regenerated them
  names that release or a later one (the rpk reference can lag several releases behind the property
  partials, and generated docs from an earlier release are not evidence for or against a later
  release's change); otherwise describe the change only as far as the release notes state it, with a
  version marker, and record it as a TODO in the skill's `SOURCES.md`.
- **SQL** → `cloud-docs` module `sql` and the `reference/sql` pages (private), which set the scope: a skill covers only what the published Cloud docs document for users. `redpanda-data/oxla` (private) confirms the behavior of documented surfaces at the shipped tag and never adds undocumented ones (no engine config, env vars, admin API, raw metrics, or self-hosted deployment).
- **`redpanda-docs`** → the live Docs MCP `tools/list`, `redpanda-data/docs-site` (private), and the
  `rpk` and `rpk connect` version commands in `streaming-enterprise` (private) and `benthos`.

When adding a new source-grounded skill, add a `SOURCES.md` beside it and register it in the
drift-audit scope.

A thin skill's `SOURCES.md` maps only the claims the skill still makes: each "How to work" line
with its source and its eval case id, plus the few other claims in `SKILL.md`. When a skill is
converted, its `SOURCES.md` is trimmed in the same PR, so the drift audit stops re-checking
claims the skill no longer makes. Docs gaps the evals found may be listed in a separate section,
as items for the docs, not claims to re-verify.

## Thin skills and the evals

The evals in `evals/` (see `evals/README.md`) decide what a thin skill keeps. The routines cannot
run them, so a maintainer does.

- **New "How to work" line.** A routine or person may propose one only together with a draft
  behavioral eval case in `evals/suites/<skill>.eval.json`, and the line, its source, and the
  case id in `SOURCES.md`. The PR stays unmerged until a maintainer runs the case
  (`node evals/run-evals.mjs --case <id> --arms baseline,skill,installed`) and the baseline
  fails it while the skill arms pass. The maintainer records the pass rates in the PR. If the
  baseline passes, the line comes out, unless it guards against data loss, an irreversible
  change, or changing a cluster's network exposure. Such a safety guardrail stays, is recorded
  in `SOURCES.md` with its baseline result, and keeps its case as a regression guard.
- **Scheduled re-run.** "The baseline fails it" stops being true as models improve. Each month,
  when the drift audit runs, a maintainer re-runs the behavioral cases of every thin skill
  (`--arms baseline,installed`). A line whose case the baseline now passes is flagged for
  removal in a PR (safety guardrails excepted); a line whose case the installed arm fails is a skill or docs problem to fix.
- **Converting a skill.** Convert one skill at a time, after its own evals show which of its
  facts the docs already cover. Every fact the skill drops that the docs lack is a docs gap,
  and the conversion waits until the docs cover it.

## Docs gaps: from report to fix

A thin skill cannot work around a missing or wrong fact in the docs, so the gap stays visible to
users until the docs change. The handoff point is the **"Docs gaps" section of the drift audit's
provenance report** (and of each eval run's summary): every item names the fact, the published
page that lacks it, and the source that confirms it. The docs team reads that section, turns each
item into a docs ticket, and tracks it to closure. A later provenance report repeats a gap only
while the published docs still lack the fact. A skill PR never waits on, or substitutes for, that ticket.

### Hand-maintained skills

`skills/cloud-byoc-sizing` is **not** source-grounded: it bundles a sizing calculator
(`scripts/sizing.js`) and its docs describe that model, not a product API. No routine
generates changes for it. Changes are made by hand following "Changing the Model" in its
`references/sizing-model.md`, and verified with `node --test skills/cloud-byoc-sizing/scripts/sizing.test.js`.
It still carries a `SOURCES.md` (CI requires one) that maps each doc to the script functions
it describes.

### The `redpanda-connect` plugin

The marketplace lists the `redpanda-connect` plugin from the `main` branch of the Connect repo.
Its content is written and reviewed in that repo only. Nothing in this repo reviews it, and no
routine here generates changes for it.

## Operating the routines

- **Where they live / how to manage them:** the dashboard at https://claude.ai/code/routines, or the
  `RemoteTrigger` tool / `/schedule` skill (actions: list, get, create, update, run). You cannot
  delete a routine via the API — use the dashboard.
- **Monitoring (there is NO automated alerting).** A silently-failing run notifies no one. The
  standing responsibility is to **check the dashboard ~weekly** for failed or empty runs; each run's
  transcript (in the dashboard) is the source of truth for what it did. A failed drift audit
  leaves a month with no check, so look for its run after the 1st of each month.
- **Reviewing drift audit PRs.** The public PR description is deliberately minimal (public-surface
  rule in `CLAUDE.md`). The full run record — source paths that disproved each claim, docs gaps,
  TODOs — is the drift audit's provenance report, and the critic's `[skills-sync critic]` review lands
  beside it; both are comments on private standing issues in the docs team's standards repo,
  delivered to the docs-team Slack channel. Read both, then apply the docs-team review standards and
  merge. Anything flagged as a TODO needs a human decision — don't guess.
- **Kill switch.** To stop a routine immediately, disable it: `RemoteTrigger` `update`
  `{"enabled": false}` on its trigger ID, or toggle it off in the dashboard. This stops future fires;
  it does not interrupt a run already in flight.
- **Branch cleanup.** The drift audit pushes `claude/drift-audit-*` branches. The routine
  environment cannot delete remote branches, so the repo's **"Automatically delete head
  branches"** setting is on, and merged branches self-clean.

### Operational gotchas

The docs team's internal routine documentation is the full reference for these; the essentials
are repeated here so this repo stands alone:

- **`claude/` branch prefix is required** — pushes to any other branch name are rejected.
- **`gh` is installed** in the routine environment, but each routine's prompt names the only
  `gh` commands it may run. Routines push with `git` via Bash.
- **Private source repos are never cloned** (cloning a private repo hangs the run) — they are read
  via the read-only Redpanda-Github-Read MCP connector. Only `redpanda-data/skills` is cloned.
- **GitHub App write access** to `redpanda-data/skills` is required for the drift audit to open PRs
  (granted by adding the Claude GitHub App to the repo per the Routines docs — an org action).
- Cron is 5-field UTC, minimum interval 1 hour; PRs/commits are authored as the routine's creator
  (so downstream automation selects by PR title + `claude/` branch, not by author).
