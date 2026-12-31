## Context

The staging baseline is origin/asf-staging at 7864bbfb0f.
The core pilot established direct discovery under .agents/skills.
The site has separate staging and production trees with different scripts and dependencies.

## Goals / Non-Goals

Support Codex and Pi in this branch without installing global skills.
Leave history reconciliation, generated output, deployment and tooling repairs outside adoption.

## Decisions

Use the [pilot commit](https://github.com/apache/causeway-agent-skills/commit/55d9a3a451f65ca50c9bae48f88ee7e0e3ee1c59).
Run the source checkout's scripts/sync.sh at the target root with --revision and the full ID.
Inspect additions before repeating with --apply and omit --harness.
Keep AGENTS.md independent of the managed files.
Cover the latest directory and tracked Node dependencies in local guidance.
Use separate feature worktrees and compare committed trees with the respective remote baselines.

## Risks / Trade-offs

Copy helpers remove files, depend on relative paths and stage unrelated changes.
Restrict checks to local read-only inspection, syntax checks and isolated discovery.
Compare Git status before and after repeat application because line-ending attributes can report existing generated files as modified.
Check raw bytes on any such path.
A merge to a publishing branch is a separate release decision.
