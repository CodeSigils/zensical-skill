# Maintenance

Maintainer operations for this repository. This file is a practical runbook; canonical behavioral rules remain in their owning files (see [AGENTS.md](AGENTS.md) and [docs/README.md](docs/README.md)).

## Read first

- [AGENTS.md](AGENTS.md) — repository contract (freshness/roadmap gates, canonical-owner rule, commit policy, local-check contract, change boundaries, delivery authorization).
- [docs/README.md](docs/README.md) — planning-doc reading matrix.
- `.github/workflows/validate.yml` — authoritative CI jobs/check names.
- `.github/dependabot.yml` — authoritative Dependabot config.

## Local setup (once per clone)

Enable tracked hooks and the commit template:

```bash
git config core.hooksPath .githooks
git config commit.template .gitmessage
```

`.githooks/commit-msg` rejects commits missing a non-empty `what:` and `why:` field or a valid subject. CI (`scripts/check_commit_messages.py`) is the backstop.

## Commit format

Use an imperative commit subject and include these body fields in every commit:

```text
what: Describe the files or behavior changed.
why: Explain the user need, evidence, or design reason.
```

Run `python3 scripts/check_commit_messages.py HEAD` before handoff (or a range such as `HEAD~5..HEAD`). The checker enforces a subject of at most 72 characters plus non-empty `what:` and `why:` fields; add validation details when they affect confidence or future maintenance. Do not use `--amend`/force-push to "fix" a message after it has been pushed to a protected/shared branch—published commits are effectively immutable there; prefer a compliant commit on an unmerged branch/PR. If a rewrite is rejected, sync to the remote tip (for example `git fetch origin && git reset --hard origin/main`) rather than keeping a diverged rewritten history.

Do not keep a changelog file. User-facing history lives in git commit bodies (`what:`/`why:`) and the subject line; detailed rationale belongs in research/decision/report records, not a running list.

## Local validation

Canonical contract and required handoff checks: [AGENTS.md](AGENTS.md#local-check-contract) and [AGENTS.md](AGENTS.md#commit-message-enforcement). CI-equivalent commands:

```bash
python3 scripts/check_commit_messages.py HEAD
python3 zensical/scripts/check_instruction_contract.py --self-test
python3 zensical/scripts/check_runtime_contract.py --self-test
python3 scripts/check_readme_inventory.py
bash zensical/scripts/check_site_hygiene.sh .
bash scripts/run_scenarios.sh          # when payload rendering / scenario env changes
uvx ruff@0.15.16 check .
```

Check exit codes are uniform for local checks: `0` clean, `1` findings, `2` could not run. Treat `2` as an environment limit, not a repository defect. Before handoff/push, run the commit-message check for the intended range and report outcomes; do not amend/force-push published protected-branch history.

## CI (`validate.yml`)

Workflow: `.github/workflows/validate.yml` (`push` + `pull_request` to `main`, `contents: read`, cancel-in-progress concurrency).

| Job | Purpose | Required check |
|---|---|---|
| `commit-policy` | Commit subject/`what:`/`why:` policy (`scripts/check_commit_messages.py`); skips Dependabot-authored and GitHub-generated merge commits by identity | Yes |
| `scenarios` | Locked scenario suite (`bash scripts/run_scenarios.sh`) | Yes |
| `payload-checks` | Instruction/runtime contract self-tests + checks, site hygiene, README inventory self-test/check, `uvx ruff@0.15.16 check .` | Yes |

GitHub CodeQL default setup also runs (`dynamic`) but is not a required branch-protection check.

## Branch protection / repository settings

Live state checked 2026-12-19 (`gh api repos/CodeSigils/zensical-skill/branches/main/protection`, `gh api repos/CodeSigils/zensical-skill`):

- Required status checks: `commit-policy`, `scenarios`, `payload-checks` (strict=`false`, not "up to date" required).
- `enforce_admins`: false. `required_linear_history`: false. No required PR reviews. No required conversation resolution. Force-push/deletions disabled.
- Merge methods: merge/squash/rebase allowed. `allow_auto_merge`: false. `delete_branch_on_merge`: true. `allow_update_branch`: true. Default branch: `main`.

Rationale: keep required checks, but do not require strict up-to-date branches (`strict=false`) to avoid unnecessary BEHIND churn (especially for Dependabot PRs) when no merge queue/update-branch forcing policy is needed. `allow_update_branch=true` keeps manual/UI update available; `delete_branch_on_merge=true` reduces stale merged-branch cleanup.

When changing settings, inspect before/after, make the minimum change, keep required checks intact, and record evidence (command/output summary) in the PR/handoff.

## Dependabot

Config: `.github/dependabot.yml`.

- Ecosystems: `github-actions` (`/`) and `uv` (`/tests/scenario-env`).
- Schedule: weekly Monday 06:00 UTC. `cooldown.default-days: 7`. `open-pull-requests-limit: 5` per ecosystem.
- Grouped minor/patch updates (`routine-actions`, `scenario-env`); commit prefix `chore` with scope; labels `dependencies` + ecosystem.
- Commit-policy CI skips Dependabot-authored commits by identity, so Dependabot PRs are not blocked by the human `what:`/`why:` body requirement.

Triage is read-only. Merge/push is delivery and requires explicit human authorization (see [AGENTS.md](AGENTS.md) change boundaries). Prefer ready human PRs over routine dependency bumps when they conflict; if a Dependabot PR is behind/conflicting, use `@dependabot rebase` or the normal update path after inspecting the real CI failure.

## Runtime distribution / installed copies

- Canonical runtime payload is [`zensical/`](zensical/). Installed copies are distribution artifacts, not a second source of truth.
- Before reporting a payload change as done, diff against every installed copy you can locate on this machine and say plainly which files are stale.
- When the user works against an installed copy in the same session, refresh it before other work: a correct source tree the active host never loads is not delivered.
- Refresh only payload files, never the host's own configuration; report exactly which files were copied.
- When no installed copy is in play, say so once and move on.

## Merge / PR flow

- Never push directly to `main` by habit for normal work; use a branch + PR. Do not commit/push/publish/deploy without explicit user authorization (AGENTS).
- Before push/merge, inspect `git status`, branch/upstream, PR checks, and merge state. Do not merge on stale-green assumptions; re-check after base moves.
- After an authorized merge, sync local `main` with `origin/main`, confirm the merged branch is deleted (remote auto-delete enabled; delete local only when safely merged), `git fetch --prune`, and report final `git status --short --branch`.
- **Stale merged-branch audit (periodic/when branches accumulate):** run `git branch -vv --all`; for each non-default candidate confirm merged PR/host evidence or that its tip is an ancestor of updated `main`. Delete only confirmed-merged local branches (`git branch -d`; `-D` only with explicit evidence). Delete matching remote branches only when policy allows and merge evidence is recorded, then `git fetch --prune`. Never delete unmerged/ambiguous/active branches.

## Review discipline

Before treating a failed command as a repository finding, rule out the reviewer's own environment (unavailable network, unwritable temp dir, missing binary, sandbox restriction). Compare the configured CI workflow before concluding the repository is at fault. Report a command that could not run as an environment limit, not as a defect, and do not repeat the same unavailable capability.

Default to one discovery pass and one post-fix verification pass. The verification pass checks applied fixes and looks for regressions the fixes introduced. Continue past those two only when verification exposes a new, concrete behavioral risk.

During review, notice repeated semantic values as possible duplication/drift smells. If a version, runner, OS, path, SHA, feature flag, port, or similar value is repeated and should change together, recommend a visible named canonical source. The count is a signal, not a doctrine: keep incidental literals, examples, prose, fixtures, and repetition that improves clarity. Report evidence and trade-off before extracting anything.

## Docs / drift checks

- After meaningful changes, follow AGENTS documentation/roadmap/freshness gates. Update the canonical owner, not duplicates.
- For stale-accuracy audits, compare current claims in README/AGENTS/docs/checklists against live workflow/config/settings and current payload/scripts. Treat historical evidence records as historical; do not rewrite them as current.
