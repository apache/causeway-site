# Causeway site — staging

This guidance applies to changes targeting `asf-staging`.
Work at the repository root on a feature branch based on the intended publishing branch.
Confirm the branch and initial status with `git status -sb`.
Write Markdown prose with one sentence per source line.
Follow the [branch and commit conventions](.agents/standards/commit-messages.md).

## Publishing boundaries

Check [.asf.yaml](.asf.yaml) before preparing a change.
Treat a push or merge to a publishing branch as a deployment requiring explicit authorization.
Keep staging and production changes separate.
Never include credentials, local environment files or logs in a change or expose their contents.

Treat `content/` as published output.
Distinguish maintained scripts, templates and search configuration from generated pages, indexes and vendored dependencies.
For documentation fixes, locate the upstream source before editing generated HTML.
Both [copy helpers](copyover.sh) and the [nested checkout variant](copyover2.sh) remove files under `content/`, depend on relative checkout paths and run `git add .`.
They can copy into a different checkout when invoked from a worktree with a different name.
Do not run them for verification.

The staging rule names `asf-staging`.
Preserve the separate `latest/` tree and tracked `node_modules/` during tooling changes.
The [package manifest](package.json) declares `serve`.
Avoid dependency installs in this checkout because they can rewrite tracked files.
Mixed line endings in historic HTML can appear modified on checkout.
Compare `git hash-object --no-filters PATH` with `git rev-parse HEAD:PATH` before attributing such a difference to your work.

## Verification

For agent-only changes check links, formatting, examples and skill references.
Run `git diff --check` and `git diff --cached --check` and compare staged paths with the intended change.
Stage only named files.
Report failures, skips and any unverified behaviour.
No site build, credentials or publication are needed.

For shell changes use the script's interpreter for syntax checks, for example `bash -n copyover.sh`.
For a requested local page check, verify that `content/` exists and use a trusted `serve` installation.
Run `serve -l tcp://127.0.0.1:4000 content` from the repository root and stop it after testing.
The [preview helper](preview.sh) uses port 4000 without explicitly restricting the listener to loopback.

## OpenSpec

OpenSpec is optional.
Use the OpenSpec CLI with the [local workflow](.agents/standards/openspec-workflow.md).
Start with `$openspec` for routing or `$openspec-oneshot` to run through archive.
Keep one active change per worktree.
By default have a second agent run `openspec-review` after implementation and before archive.
Commit the report separately and only push on request.
Run `openspec validate "<name>" --type change --strict` before archive and validate affected main specs after sync.
Keep archived changes and synced specs together.

## Updating skills

The [lock](.agents/upstream.lock) identifies the reviewed [source](https://github.com/apache/causeway-agent-skills).
Propose shared changes upstream and maintain branch guidance here.
Set `tool` to the reviewed checkout's absolute `scripts/sync.sh` path and `revision` to its full commit ID.
Preview with `"$tool" --revision "$revision"`, inspect the plan and run `"$tool" --revision "$revision" --apply` in the intended feature worktree.
Repeat the preview and commit the managed files and lock together without harness links.
