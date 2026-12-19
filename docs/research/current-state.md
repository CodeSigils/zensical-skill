# Current research state

Reviewed: 2026-12-02.

This file owns what the project currently knows to be true. Its current claims
are reviewed on the date above unless an item gives a more specific date. A
claim that can no longer be re-checked against a primary source moves to
[index.md](index.md) as a dated record rather than being refreshed in place;
this file does not retain field chronology.

Sections describing a durable convention rather than a current fact are still
owned here, because an unowned convention is what drifts. When a rule also
appears in `AGENTS.md` or the runtime payload, this file records the evidence
behind it and the other file states it.

Related: [field record](index.md), [vision](../vision.md),
[roadmap](../roadmap.md), [documentation index](../README.md).

## Link effectiveness evidence

The [agent-concepts-study link-integrity research](https://github.com/CodeSigils/agent-concepts-study/blob/main/research/note-organization/link-integrity-and-stable-identifiers.md)
and its [anti-drift findings](https://github.com/CodeSigils/agent-concepts-study/blob/main/2026-07-26-DRIFT-minimum-anti-drift-strategy.md)
provide a useful cross-project reference. The transferable rules are:

- prefer stable identifiers and treat renames as repository-wide migrations;
- validate references recursively, including anchors and non-content pointers;
- separate navigation links from integrity checks and semantic relationships;
- keep one owner for each truth and link to it rather than duplicating prose;
- add links to solve a navigation need, not to inflate connectivity metrics; and
- test link controls with both valid and intentionally broken cases.

These are maintenance patterns, not universal Zensical behavior. Apply them
proportionately to the target repository and record the target's actual link
checker and deployment behavior.

Checked 2026-09-27 for the Code Sigils blog. The target owns no working link
checker: its scheduled workflow had been red on every run since it was added and
the failure was invisible, because the trigger was cron-only and the job was
marked `continue-on-error`. A real run exposed 12 references to 11 distinct dead
URLs. Zensical's native build-time validation covers internal links and anchors
only; the target's [GitHub Pages workflow](https://zensical.org/docs/publish-your-site/)
defines no link check at all, so external link monitoring is a target-owned
concern rather than a Zensical feature. Full account in
[index.md](index.md#external-link-checking-and-the-first-real-rot-incident-2026-09-27).

## Zola skill patterns worth transferring

The existing `zola-skill` provides several transferable maintenance patterns:

- concise runtime router with progressive disclosure;
- explicit light authoring, review-only, and modification workflows;
- source registry rows containing source, verified version/date, and caveat;
- evidence-based review findings with severity, path, evidence, impact,
  remediation, and validation;
- isolated build validation and a clear deployment boundary;
- realistic scenario prompts that include prohibited unsafe advice;
- documentation-index and phase-close gates that make drift visible.

The corresponding quality pattern is also transferable: precise trigger
selection, evidence-first inspection, authorization fidelity, minimal repairs,
reproducible validation, and an honest handoff. Zola's exact commands,
templates, and fixture expectations are not transferable facts.

These are architectural patterns, not Zensical facts. Zensical-specific syntax,
commands, configuration, and supported features must be verified separately.

## Version migration

- Zensical `0.1.1` (2026-11-10) is current; `0.1.0` shipped 2026-11-05 and the
  project is inside its announced beta period.
- The payload carries a bounded migration checklist in
  `zensical/references/migration.md`. It covers the changelog read, the pin
  and lockfile bump, extension-table reconciliation, plugin and config review,
  and rendered-output comparison.
- The first field migration ran on 2026-11-12: the Code Sigils blog moved from
  `0.0.65` to `0.1.1` with an unchanged sitemap URL set, identical feed
  entries apart from timestamps, and page differences limited to vendor
  assets, generator metadata, and upgraded markup. The explicit extension
  table matched the new defaults, with `anchor_linenums = false` kept.
- The scenario environment pin is `0.1.5` in
  `tests/scenario-env/pyproject.toml`.

## Current evidence limits

- The runtime payload passes the local Agent Skill structural validator and the
  pinned official `skills-ref` validator at agentskills commit
  `69ef37e9424c0a7ea9dd2293b559e43ec8176379`.
- The initial fixture scenarios run in isolated temporary copies through the
  committed, lockfile-pinned Zensical `0.1.5` scenario environment (pin in
  `tests/scenario-env/pyproject.toml`).
- Three CI jobs are wired into the repository: the commit-message policy, the
  scenario suite, and a job running the instruction-contract self-test, the
  runtime-contract self-test, the runtime contract, the site-hygiene preflight,
  the README inventory self-test, the README inventory check, and `ruff check .`.
  All local scripts share one exit contract: 0 clean, 1 findings, 2 could not
  run. CodeQL appears as a dynamic/default-setup check on pull requests; it is
  currently informational/non-required (see CI and maintenance policy below).
- The independent scenario suite covers tab rendering, reproducible
  accessibility findings, the deployment-instruction contract, and
  non-root deployment and sitemap output; it is not a complete site or WCAG
  conformance suite. Feeds are an admitted capability with no scenario yet;
  the Code Sigils live-blog evidence was reconciled against its retained source
  checkout and generated output on 2026-09-28 in the [field record](index.md#live-blog-rss-evidence-reconciliation-2026-09-28).
- Direct Skills CLI installation and project-scoped host smoke checks are
  recorded; GitHub Releases are out of scope, and long-running host-reload
  behavior remains unclaimed.

## Evidence and scope lessons from a Zola skill review

The Zola evidence reinforces four rules for this project:

- `skills-ref` conformance is a reproducible format gate only; pin its source
  revision before distribution.
- Structural checks, real-site behavior, host loading, and marketplace listing
  are separate evidence layers and must not be collapsed into one support
  claim.
- A capability enters the roadmap only under the capability-admission rule.
- Roadmap status is evidence, not aspiration; remove or relabel stale phase
  claims when implementation or validation changes.

The larger Zola fixture suite and future-capability document remain references,
not requirements. The current Zensical roadmap is intentionally smaller. The
blog acceptance workflow has since demonstrated a gap, and the one it
demonstrated, feeds, was admitted; the remaining deferred slices still need
their own real-site evidence.

## Acceptance-environment decision

The Code Sigils blog is the primary real-world testbed for this skill. Its
existing Zensical configuration and content exercise the components and
maintenance boundaries that matter to the first distribution. This is stronger
evidence than speculative fixtures, so the first behavioral validation should
run against the blog in an isolated branch or worktree. Synthetic fixtures
should be added only when a real-site failure needs a smaller reproducible case.

## Documentation governance state

Checked 2026-09-26. The canonical-owner rule is owned by `AGENTS.md` and its
documentation arm by `docs/roadmap.md` `## Capability-admission rule`. The
admission conditions are restated exactly twice: that section, and
`zensical/SKILL.md`, which keeps its own wording because an agent may read the
payload without the roadmap.

The current editorial-review state is deliberately small:

- [`article-review.md`](../../zensical/references/article-review.md) is an
  optional, target-guidance-first suggestion pass for explicit article work;
  it does not define a house voice, score, publication gate, or generic writing
  workflow.
- Its compact handoff distinguishes field notes, guides, and reference pages;
  it never invents first-person experience or turns one form into a template
  for another.
- Its prose-tell and punctuation guidance identifies clusters that can weaken
  clarity. It is contextual, carries no detector or threshold, and preserves
  punctuation required by the content or target voice.

The dated field applications and calibration evidence live in
[research/index.md](index.md#human-tone-field-application-2026-10-08), not in
this current-state record.

Maintainer documents carrying a `Reviewed:` marker are `docs/roadmap.md`,
`SECURITY.md`, `docs/research/editorial-voice.md`, and this file. The seven dated reports carry a date instead,
because a report's date records when it was written; four write it as a plain
`Date:` line and three as a bolded list label, so a marker search must accept
both forms. Nine of eleven payload
references carry a review footer naming a Zensical version and pointing at
the registry row (eight name 0.0.65, the migration checklist names 0.1.1);
`article-review.md` is version-independent and `source-registry.md` is the
registry.

Evidence and measurements for these statements are in
`docs/reports/2026-09-26-governance-recommendations-applied.md`.

## CI and maintenance policy (2026-12-02)

Checked 2026-12-02 against live repository settings, branch protection, workflow files, and PR #24.

- **Required checks / CodeQL**: `validate.yml` is the only workflow-managed CI. Branch protection on `main` requires `commit-policy`, `scenarios`, and `payload-checks` (GitHub Actions app). CodeQL appears as a dynamic/default-setup check on pull requests (NEUTRAL observed on PR #24) and is currently informational/non-required. This is intentional for the current single-maintainer, low-volume skill repository; if CodeQL becomes a required gate, make it an explicit workflow/protection decision and document the required check context.
- **Branch protection / review policy**: Classic branch protection on `main` has `strict=false`, no required pull-request reviews, no conversation resolution requirement, no linear-history requirement, no required signatures, and `enforce_admins=false`; force pushes/deletions are disabled. Rulesets API returned none. This is an intentional lightweight policy for a single-maintainer, low-volume skill repository, not a claim of full enforcement or review policy. Revisit if collaborator/release risk changes.
- **Dependency automation coverage**: Dependabot covers `github-actions` (`/`) and `uv` (`/tests/scenario-env`) with weekly Monday 06:00 UTC schedule, 7-day cooldown, open PR limit 5, and minor/patch grouping. Workflow-embedded tool pins (for example `uv` and `ruff` versions in `validate.yml`) are not covered by Dependabot and remain manual refresh points; handle them deliberately when refreshing CI tooling.
- **Repository hygiene**: `delete_branch_on_merge` is currently disabled at repository settings; branch cleanup is manual. Auto-merge is disabled. These are observed settings, not required policy changes.

## Research-source priority

Because a personal site spans Zensical behavior, accessibility, media, design,
providers, and editorial concerns, agents should use web search as a research
instrument without flattening all sources into one authority order. Inspect the
repository first; use current official Zensical documentation for Zensical-
specific behavior; then consult W3C or other standards and primary provider
documentation for cross-cutting claims. Community guides are useful for
alternatives and practical observations when clearly labelled. Cached blog
posts and search snippets are discovery leads, not evidence.

## Automatic selection observation

A four-prompt read-only Codex pilot on the Code Sigils blog observed one
explicitly Zensical site-maintenance request read the installed skill, while a
site tab-validation request and two out-of-scope requests had no skill read in
their emitted event streams. Discovery in the latter sessions and the cause of
the missed read are unconfirmed. See the [dated field record](index.md#codex-automatic-selection-pilot-on-the-code-sigils-blog-2026-10-18)
for prompts, versions, and limits. A same-day re-run after the description
rewrite observed the installed skill read in both in-scope prompts, including
the tab-validation prompt that had produced no read; both positive turns then
ended on a usage limit before their final answers, so the re-run shows
selection, not completion. (checked 2026-10-18)
