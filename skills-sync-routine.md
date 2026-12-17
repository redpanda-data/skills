# Skills Sync Routines

Two scheduled routines maintain this repo:

- **A monthly drift audit** re-verifies every source-grounded skill against its
  sources and opens one PR, titled `skills: drift audit (YYYY-MM)`, that
  corrects the facts that drifted.
- **A read-only critic** checks once a day for a new drift audit PR and reviews
  it against the same sources. It posts its review privately to the docs team,
  never on the PR, and it never approves, pushes, or merges.

A person reviews and merges every PR. The guardrails every routine follows,
including what may appear in this public repo, are in [`CLAUDE.md`](./CLAUDE.md).

Until late 2026, a weekly sync routine for each product also opened PRs here.
Those were retired once the skills became thin. A thin skill holds what an
agent should do, not facts that change with each release, so the drift audit
covers what is left. The Redpanda Connect skills moved to the
`redpanda-connect` plugin in the Connect repo, so no routine here covers them.

The routine definitions and the runbook for changing them are in the docs
team's internal documentation, linked from `resources/skills-routines.md` in
the private `redpanda-data/docs-team-standards` repository. That is also where
the routines post their provenance and review reports, per the public-surface
rule in `CLAUDE.md`. Each live routine is the source of truth for its own
prompt and settings.
