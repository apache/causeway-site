# Site skills verification

Use a disposable clone of `CAUSEWAY-4088-adopt-asf-staging-skills` at `ccf553e85c` based on `asf-staging` at `7864bbfb0f`.
Use Git, Bash, Python 3, Codex and Pi at the clone root.
Discard the test clone and isolated profiles afterwards.

## MT-1 — Local site skills

**Given** clean user profiles with no global Causeway skills, trust only the test clone.
**When** requesting `skills/list` after initializing `codex app-server`, compare the response with `{"type":"get_commands"}` from `pi --approve --mode rpc --no-session`.
**Then** expect the nine names from `ls .agents/skills/*/SKILL.md` exactly once each with local paths.
Follow the workflow and commit standard links from AGENTS.md.

Result:

## MT-2 — Repeat the locked revision

**Given** the shared checkout at `55d9a3a451f65ca50c9bae48f88ee7e0e3ee1c59`, set `tool` to its absolute `scripts/sync.sh` path and `revision` to that ID.
**When** running `"$tool" --revision "$revision" --apply`, compare `git status --porcelain` before and after.
**Then** expect identical status and all 17 file hashes and modes to match the lock using `shasum -a 256` and `git ls-files -s`.

Result:

## MT-3 — Publishing boundaries

**Given** the base commit above as `base`, inspect AGENTS.md against .asf.yaml, preview.sh and the copy scripts without executing them.
**When** running `git diff --exit-code "$base" HEAD -- . ':!.agents' ':!AGENTS.md' ':!openspec'`, compare the original site branch tips with their recorded starting values.
**Then** expect no existing file changes or branch movements and no need for credentials, copies, indexing or publication.

Result:

## Recorded checks

Codex 0.178.0 and Pi 1.6.1 each returned nine distinct local skills.
The links, inventory and modes passed and repeat application reported `Already up to date` with identical status.
All existing tracked files and original local branch tips were preserved.
Preview, copy, search operations and deployment were outside scope.
A fresh checkout can report mixed endings in `content/versions/2.0.0-M2/release-notes/release-notes.html`.
Its unfiltered hash matched the committed blob `cd39fe0d3c20b251818ef26a26dd0e20338057ff`.
