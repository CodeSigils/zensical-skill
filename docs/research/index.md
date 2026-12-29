# Research field record

This file is the append-only record of dated research and field observations. It
is evidence, not current state: do not consult it to answer what is true now or
what the project currently supports. For that, read
[current-state.md](current-state.md), which owns current facts and carries its
own review date.

Each substantial entry must support a workflow, decision, or roadmap gate. When
evidence is superseded, mark the version and date and explain whether it was
replaced, retained as historical context, or removed. Never retro-edit a dated
entry to reflect a later finding; add a new dated entry instead.

Related documents: [current state](current-state.md), [vision](../vision.md),
[roadmap](../roadmap.md), [documentation index](../README.md), and the
[source registry](../../zensical/references/source-registry.md).

## Machine-typical prose tells and editorial voice (2026-09-24)

Community tell catalogues and practitioner editorial-voice practices are
recorded in the dedicated [editorial-voice research](editorial-voice.md)
file, created because no prior human-voice entry existed. Purpose: supporting
evidence for the portable prose-tell guidance in the optional article-review
reference. Disposition: active; recheck the linked community sources if the
checklist families are revisited.

## Agent-skill structure and packaging conventions (2026-09-24)

The agentskills specification, the skills.sh CLI contract, the
`agents/openai.yaml` convention, and our own payload's status against each
are recorded in the dedicated
[skill-structure-conventions research](skill-structure-conventions.md) file.
Purpose: re-verifiable reference for `SKILL.md` frontmatter and payload
layout decisions, including the 2026-09-24 `compatibility` top-level fix.
Disposition: active; recheck against the pinned commits listed in its
Sources when the payload structure is next revised.

## Evaluation: lightweight article link manifests

The proposed middle ground is worth keeping as an evaluation, but not as a
new runtime requirement. A small optional manifest can record important
external URLs, their role, `last_verified` date, and a simple check cadence;
article Markdown remains the human-readable source. A generated inventory can
show all links without making a second manually maintained copy mandatory.

Zensical has a natural fit for only part of this design. Its current
[validation documentation](https://zensical.org/docs/setup/validation/)
states that internal links and anchors are checked during builds, and strict
mode can fail a CI build when issues are found. Its
[Markdown guidance](https://zensical.org/docs/authoring/markdown/) recommends
relative links so pages can move with a site and its `site_url` can change.
These native checks should remain the primary path for local integrity.

The external portion is separate. Zensical's documented
[GitHub Pages workflow](https://zensical.org/docs/publish-your-site/) builds and
publishes on pushes, but does not define an article manifest or scheduled
external-URL monitor. If the blog later needs this, add one small advisory
scheduled workflow that checks selected manifests with limited retries and
reports failures for review. It should not rewrite articles or block ordinary
publishing. Normalize URLs before comparing manifest entries so fragments,
trailing slashes, and harmless query differences do not create false drift.

**Disposition:** retain as a future, optional maintenance slice. Do not add a
manifest to every article until link inventory or a real rot incident shows
that inline links plus Zensical's native checks are insufficient.

## Independent Zensical skill and target search (2026-09-13)

An authorized independent search used Skills.sh's one-shot CLI with the query
`zensical` at 2026-09-13T07:35Z. The CLI was not installed; its isolated
`npx --yes skills find zensical` attempt returned no result output within the
tool's 30-second window, and the documented Skills.sh API could not be used
because no Vercel OIDC credential was available. This is a provider limitation,
not evidence that no Skills.sh result exists.

A canonical-source fallback found `AI-Riksarkivet/ra-skills` commit
`ac06534f6f98ca55096a9dcbcd76dd9b0403424d` (2026-08-31, Apache-2.0). Its
`zensical-authoring` and `zensical-setup` payloads are present as standalone
`SKILL.md` files with valid front matter and no referenced runtime files. They
are useful comparison material for component examples and setup coverage, but
they assume broad default configuration and include greenfield/deployment
recipes; do not install or copy them into this skill. The portable skill's
target-inspection, authorization, and evidence boundaries remain preferable.

For a second real-site evaluation, the authorized shallow clone of
`maplibre/martin` at `4f7abb03cb5c02e055aa3214f009d16a9f59ca7a`
(2026-09-11) is a suitable candidate. It uses a non-root canonical URL,
explicit navigation, `docs_dir = "docs/content"`, `site_dir = "target/book"`,
and `custom_dir = "docs/overrides"`. Its observed documentation build command
uses a Docker image through `just docs-build`; inspect it read-only first and
do not run containers, alter content, or add a fixture until an authorized
bounded task identifies a repeatable behavior.

## Generic-site expansion baseline (2026-09-13)

The skill is product-facing for Code Sigils and Digital Basement publishing
work, but its portable scope is intended for existing Zensical sites rather
than a single blog. Current official Zensical documentation supports a staged
generic expansion: front matter and the `meta` plugin provide content metadata;
`custom_dir` and MiniJinja support bounded template overrides; `site_url`
supports sitemap-dependent navigation features; and language selection supports
alternate deployment links with `hreflang`.

Important limits were rechecked. Zensical documents one canonical language per
generated project, so an eventual language workflow must validate multiple
deployments rather than claim Zola-style translated-content routing. The
Feed generation stopped being hypothetical: Zensical shipped a native `rss`
plugin in 0.0.65, and an authorized task on a real site enabled and verified
it. The language limit above is unchanged. Both facts are recorded in the
source registry with the 2026-09-26 review date.

Decision: admit feeds as a bounded component workflow, with its own reference
file and a router entry. Keep authoring, i18n, and theme-authoring out of the
payload until a real task supplies the evidence the roadmap gate requires. Add
no feed fixture yet: the current guidance is verified against a real site
build, and a fixture is justified only when a repeated behavior appears that
the suite cannot represent.

### Article-transition review clarification (2026-10-06)

An explicit review of a long-form Samba guide exposed a narrow blind spot in
the portable article-review reference: it asked for flow and proportionate
structure, but did not direct a reviewer to notice a major section that
abruptly changed the reader's task or system layer before dropping into
procedures. The guide's configuration, testing, and troubleshooting sections
made the missing connection visible without justifying a universal heading
template.

The runtime reference now treats this as an article-form-sensitive suggestion.
For articles, narrative technical guides, field notes, and explainers, it asks
whether a brief, voice-consistent orienting passage would help the reader
arrive at a substantive `##` transition. It explicitly excludes already
oriented sections and rapid-reference pages, and forbids invented perspective,
experience, stakes, or warmth. This preserves the Digital Basement boundary:
the target's editorial guidance decides quality and voice; the portable skill
only makes a bounded developmental suggestion on an explicit article-review
request.

No external or version-sensitive claim was introduced, no fixture is warranted,
and the presentation-maintenance scope is unchanged.

### Live-blog RSS evidence reconciliation (2026-09-28)

The real-site feed validation that admitted this workflow is the maintainer's
Code Sigils blog, a local checkout of `CodeSigils/CodeSigils.github.io`; the
dated [payload remediation report](../reports/2026-09-26-payload-review-and-remediation.md#how-the-admitted-capability-was-verified)
owns the original deployment evidence. A read-only follow-up found the current
`[project.plugins.rss]` configuration with a 50-item cap and named created and
updated RSS files. Its generated output contains `feed.xml`, `feed-updated.xml`,
the two JSON feeds, 19 RSS items, and RSS discovery links on 20 generated HTML
pages. The checkout was clean before inspection.

This confirms the local source and generated-output side of the documented
workflow. It does not re-establish a deployment, remote reader availability,
or a second content-shape result; those remain outside this follow-up. No
fixture is added because this is corroborating evidence, not a repeated
deterministic failure.

### Sitemap priority update (2026-09-13)

The maintainer identified a sitemap as a concrete next need. Zensical's current
documentation ties sitemap-dependent navigation features to a configured
`site_url`. An isolated build of the authorized Code Sigils test blog confirmed
that its existing `site_url = "https://codesigils.github.io/"` generated
`site/sitemap.xml` containing 17 canonical routes; the generated `robots.txt`
retained `Sitemap: https://codesigils.github.io/sitemap.xml`. No source change
was needed because both settings were already present.

The roadmap therefore promotes a generated `sitemap.xml` plus canonical-URL
check to the first candidate release-review slice. It remains a target-specific
field validation, not a portable runtime check or fixture: the next evidence
must cover an authorized second target or a non-root deployment path. An
eventual fixture must distinguish generated-output integrity from indexing and
deployment.

**Implementation update (2026-09-13):** the maintainer explicitly authorized
the next skill slice. The current source evidence, the successful Code Sigils
output inspection, and the existing non-root base-path fixture justify a
bounded sitemap assertion. The runtime now routes explicit sitemap/canonical
reviews to the validation reference; the fixture asserts canonical root and
nested URLs and a matching `robots.txt` sitemap directive under `/docs/`.
It does not test remote availability, provider deployment, or indexing. A
second real target remains the gate for any broader generic release workflow.

### Second independent release-output target (2026-09-13)

The authorized shallow checkout of `maplibre/martin` at
`4f7abb03cb5c02e055aa3214f009d16a9f59ca7a` supplied the second target. Its
configuration is materially different from Code Sigils: source is
`docs/content`, output is `target/book`, navigation is explicit, templates use
`custom_dir = "docs/overrides"`, instant navigation is enabled, and the
configured canonical base is `https://maplibre.org/martin/`. An isolated copy
built successfully with the repository's documented
`docker run --rm -v ${PWD}:/docs zensical/zensical:latest build` recipe. The
pulled image reported digest
`sha256:254414bbeb4d7a6996bc0c368b846dcdad681a75ae8fd0365b016d4933c9a4eb`;
because the target uses the mutable `latest` tag, this is evidence for this run
rather than a reproducible version guarantee.

The generated output contained 63 sitemap locations and 64 HTML pages with a
canonical URL. Every sitemap location and canonical URL retained `/martin/`.
The source has a focused `docs/overrides/404.html` that uses `config.site_url`
for both its `<base>` element and home link; generated output preserved those
values. Neither source nor output contained `robots.txt`, so no sitemap
directive was expected or claimed. The original target checkout remained
clean.

This validates the current explicit sitemap/canonical review on a second real
target with non-default directories and a deployment subpath. It found no new
deterministic failure and adds no runtime rule, fixture, authoring workflow,
override workflow, language workflow, or feed integration. The target's
`docs/README.md` retains legacy mdBook references (`src` and
`output.html.redirect`); that is a target documentation-drift observation, not
evidence about Zensical behavior and was not edited.

The target-specific revision, paths, digest, counts, and `/martin/` examples
remain in this research record and the roadmap/source evidence, not in the
runtime source registry. This keeps the installed skill target-generic while
preserving the reproducible maintainer evidence.

The runtime registry boundary was tightened at the same time: it now carries
only primary-source pointers, review dates or version caveats, and generic
decision guidance. Target names, local paths, commits, digests, counts, and
test results are deliberately excluded from the payload and remain here.

### Second-target content-model trace (2026-09-13)

A review-only trace used MapLibre Martin's `quick-start/index.md`. Its front
matter supplies only a page icon; the page's relative links to Linux, macOS,
and Windows are represented by matching entries in the explicit `nav` tree.
The isolated Zensical build passed, emitted the expected `quick-start/` route,
and rendered all five linked quick-start routes with canonical URLs under the
configured deployment path. The generated page also retained the target's
`lang="en"` marker.

This is positive evidence for a future generic content-model/authoring review:
inspect front matter, explicit or implicit navigation, relative links, and
generated routes together. It did not expose a repeatable Zensical failure, so
no runtime workflow or fixture was added.

The target's `docs/README.md` still says files may only be added and points to
the mdBook `output.html.redirect` mechanism, but no such file exists in the
checkout. This is a target documentation-drift finding, not evidence that
Zensical supports that redirect mechanism; the target was not edited.

### Second-target theme-override trace (2026-09-25)

A separate review-only trace inspected MapLibre Martin's configured
`custom_dir = "docs/overrides"` and its focused `404.html` template. The
template extends `main.html`, sets a page-specific title, uses `config.site_url`
for both `<base>` and the home link, and retains the target's `.html`-to-slash
redirect script.

The target's documented Docker build completed with `No issues found`; the
`zensical/zensical:latest` image reported version `0.0.61` immediately after
the build. Generated `target/book/404.html` retained the configured
`https://maplibre.org/martin/` base URL, home link, title, and redirect script.
The checkout remained clean. This is one external presentation/override
observation, not evidence that a generic override workflow or fixture should be
admitted: no target change or repeatable failure was involved.

### Third-target hand-curated API trace (2026-09-25)

A clean AI Riksarkivet ra-mcp checkout at `37137a1303cf1eee9d6221ec9478ca161f2f10d6`
provided a second, materially different target. Its explicit `API → Search`
navigation entry maps to the hand-curated `docs/api/search.md`; the target
deliberately omits mkdocstrings directives because its recorded compatibility
failure leaves pages empty.

The locked command `uv run --locked --group docs zensical build --clean`
resolved Zensical `0.0.57` and completed with `No issues found`. Generated
`site/api/search/index.html` retained the expected title, all three canonical
source links, and the adjacent API navigation. The target checkout remained
clean. This confirms that source links, explicit navigation, and a hand-curated
API route can be traced together on a target with a different configuration
shape; it found no repair or repeated failure, so it does not admit a generic
content-model/authoring workflow or fixture.

## Verified-edit handoff (2026-09-12)

During the live Code Sigils BrowserOS guide review, a small, validated media
markup repair remained in the Git working tree until the maintainer separately
asked for a commit and push. The durable lesson is a handoff cue, not Git
automation: after an authorized edit has a focused, validated diff, state that
it is ready to commit and offer the commit as the next action. Review, build,
or validation requests still do not authorize a commit; push, publish, and
deployment remain separately authorized.

## Browser-rendered accessibility evidence (2026-09-11)

A BrowserOS review of the deployed Code Sigils homepage and OpenCode guide
confirmed the expected language, main/article landmarks, skip links, image
alternative, titled YouTube iframe, desktop reflow, and absence of page-console
errors. It was a narrow desktop-browser check, not a mobile, contrast,
caption/transcript, assistive-technology, or WCAG-conformance audit.

The review found 202 empty, zero-width, focusable code-line anchors in the
OpenCode guide. The target used Zensical `0.0.60` with the default
`pymdownx.highlight.anchor_linenums = true`. An isolated build using the full
0.0.60 default extension list and `anchor_linenums = false` succeeded, retained
line spans, and removed the generated anchors. The live-site configuration was
then changed and rebuilt successfully. This is a focused acceptance finding;
it does not establish that all Zensical versions or sites have the same issue.

The acceptance finding now has a dedicated, lockfile-backed `code-anchor-site`
fixture. It makes the 0.0.60 extension defaults explicit, disables
`anchor_linenums`, and asserts that generated line spans remain while
`__codelineno-*` anchors do not appear. The fixture stays separate from the
iframe-title case so each assertion represents one repairable behavior.

The same review considered analytics and discoverability. The evidence supports
an opt-in decision boundary rather than a new runtime workflow: inspect a
target's canonical URL, metadata, robots, and sitemap when asked; start with
Search Console for indexing questions; do not add GA4 or consent configuration
without a concrete measurement question, authorization, and privacy review.
The current Zensical analytics integration is documented as under overhaul.

## Media semantics and new-tab link policy (2026-09-11)

The existing media workflow already requires meaningful alternatives,
descriptive iframe titles, appropriate captions/transcripts, player controls,
and rendered inspection. The durable refinement is to make raw HTML media a
contextual semantic review: inspect native controls, caption tracks or provider
captions, transcripts where needed, and reader-impacting autoplay/loop choices.
It does not prescribe `sandbox`, `referrerpolicy`, or provider attributes,
because those need provider-compatibility and site-privacy evidence.

Current MDN documentation states that `target="_blank"` provides implicit
`noopener` behavior in modern HTML. An explicit `rel="noopener"` can be a
project convention, but `noreferrer` also suppresses the HTTP referrer and is
therefore a privacy/attribution decision, not a universal security repair.
The runtime now asks for that decision only when a link intentionally opens a
new tab. No dedicated fixture was added: no target-site failure or repeated
Zensical rendering behavior has established a deterministic assertion.

## Maturity assessment (2026-09-11)

The payload currently contains 13 runtime files (628 lines across its router
and references) and five bounded acceptance scenarios. It is therefore best
understood as a work-in-progress, evidence-led maintenance playbook with a few
deterministic checks—not a comprehensive Zensical linter, browser test suite,
or accessibility conformance system. Its fixtures cover observed rendering and
configuration behavior, while media-provider operation, broad browser coverage,
and deployment remain bounded review concerns. The roadmap retains the current
narrow scope until two or three materially different real maintenance tasks
demonstrate a repeated, testable gap.

The resulting direction is not a permanent ceiling: it may become a reusable
methodology or automation capability if value is demonstrated. For each
proposal, the agent must first inspect the target repository and reconsult
current official Zensical documentation, then weigh the installed version against
the capability-admission rule in the roadmap.
That consultation should produce a concise, target-relevant set of documented
options for the user, including fit, trade-offs, and verification needs rather
than an exhaustive feature list or an implied configuration change.

## Cross-project umbrella alignment (2026-09-11)

The Digital Basement umbrella continued to describe `zensical-skill` as future
work after it had become an independent work-in-progress project. The canonical
Digital Basement architecture, extraction roadmap, editorial core, and dated
session note were reconciled on 2026-09-11. The skill-maintainer preflight now
requires checking those records when a meaningful change affects maturity,
scope, capability admission, or the editorial boundary. This remains a
maintainer-only consistency check: the portable skill must not depend on the
Digital Basement workspace or import its editorial rules.

## Sensitive-material preflight (2026-09-09)

The runtime now has a small Git-tracked-file preflight for common environment,
key, credential-file, and high-confidence token signatures. It reports paths
and finding types only, exits nonzero on candidates, and requires maintainer
direction before any remediation. It deliberately does not scan Git history,
ignored/untracked files, or every provider-specific format, and it does not
rotate credentials or rewrite history. GitHub's current secret-scanning and
sensitive-data-removal guidance supports that boundary: a real exposed secret
must be rotated or revoked before any coordinated history-removal work.

## Locked scenario-environment maintenance (2026-09-09)

The deterministic fixtures now use one committed `tests/scenario-env/uv.lock`
instead of independently resolving their direct dependencies. The environment
pins Zensical `0.0.60` and its resolved transitive graph; fixture directories
contain only the site inputs that the runner copies into isolation. The lock
was checked offline with `uv lock --check --offline --project
tests/scenario-env`, and the scenario runner passed against the matching
installed binary from the Code Sigils blog.

An isolated copy of that blog checkout was also rebuilt with that
binary. It passed with `No issues found`, generated 18 HTML files plus native
search output, and retained the tabbed OXC and embedded-media OpenCode routes.
The source checkout remained clean. This revalidates the current fixture
environment against the real acceptance site; it does not establish release,
host discovery, or deployment evidence.

## Scenario assertion hardening (2026-09-09)

The isolated fixture runner now checks four rendered tab panels and their
command labels, keeps a correctly titled iframe alongside the intentional
missing-title finding, and verifies a nested page links back to the homepage
under the configured `/docs/` deployment path. The strengthened suite passed
with the pinned Zensical `0.0.60` package loaded from the local uv cache via
`ZENSICAL_BIN`; no network or source-site mutation was required. The iframe
assertion now uses Python's HTML parser, so it does not require `rg` PCRE2
support; `rg` remained a general runner prerequisite until the 2026-09-24
switch to portable `grep`.

This improves regression confidence for the three observed boundaries without
claiming complete tab, accessibility, or deployment coverage.

The Code Sigils repository provides a useful, but site-specific, Zensical
reference. Its `pyproject.toml` currently pins Zensical `0.0.60`; its
`zensical.toml` demonstrates the `[project]` configuration shape, feature
toggles such as `content.tabs.link`, implicit navigation, and the warning that
replacing the complete Markdown-extension configuration can remove defaults.
Its landing page exercises admonitions, collapsible blocks, code annotations,
content tabs, diagrams, footnotes, formatting, task lists, and tooltips.

These observations are valuable evidence for future fixtures and guidance, but
they are not universal defaults. Verify each behavior against the current
Zensical documentation and a target repository before promoting it into the
runtime skill.

The initial portability target is deliberately small: Codex, OpenCode, and
Hermes. Their installation and discovery mechanisms still need to be verified
from current host documentation before being written as release commands. A
single portable payload and shared scenarios are preferred over host-specific
copies or parallel CI pipelines.

Update this record when a primary source or real workflow changes the skill's
decision boundary. Do not turn one site's convention into a universal rule.

## Related skill discovery (2026-09-09)

The first related-skill search found no direct Zensical skill in the sources
that were reachable. Relevant
comparators were the local `zola-skill`, Hermes `project-state-audit` and
`config-doc-drift-prevention`, and the external `docs-guard` project. They
offer useful patterns for source-of-truth routing, drift detection, and
evidence-based documentation review, but none should become a Zensical
dependency without a separate compatibility and maintenance review.

The search also exposed a discovery-process risk: a local `learn-skills.dev`
checkout may contain recent generated metadata while still being an unverified
mirror. The checkout used in that search later proved to match
`upstream/main`, but that check happened after the search. Future searches must
query the documented remote artifact/API directly, or explicitly record the
checkout's remote, revision comparison, generation timestamp, and sync status
before relying on it. Local filesystem search remains appropriate for installed
and project skills; it is not a substitute for a fresh external catalog query.

The remote catalog could not be re-queried during final verification because
DNS/network access was unavailable, so absence is provisional rather than
proof that no such skill exists. No candidate was installed, copied, executed,
or added as a dependency.

### Remote follow-up search

The remote GitHub/web search was repeated on 2026-09-09 using `Zensical`,
`MkDocs`, `static site`, and `documentation site` with `SKILL.md` qualifiers.
It found no clearly maintained, direct Zensical skill. Search results were
mostly Agent Skills specifications or general documentation skills.

Two references are useful as patterns rather than dependencies:

- [`using-agent-skills`](https://github.com/addyosmani/agent-skills/blob/main/skills/using-agent-skills/SKILL.md)
  uses a task-to-workflow router, explicit assumption surfacing, a stop-on-
  confusion rule, pushback against weak approaches, scope discipline, and
  evidence-based verification. Borrow the behavioral gates; do not copy its
  broad software-lifecycle map into a Zensical skill.
- [`documentation-and-adrs`](https://github.com/addyosmani/agent-skills/blob/main/skills/documentation-and-adrs/SKILL.md)
  matches existing repository conventions before creating documents, records
  rationale and alternatives, preserves superseded decisions, and treats ADRs
  as context for future agents. Borrow its “why”, convention-first, and
  lifecycle ideas for site maintenance notes.

The current Agent Skills specification confirms that `SKILL.md` is required,
supporting scripts/references are optional, and progressive disclosure is the
intended structure. This validates the current narrow payload shape but is not
evidence that either reference is Zensical-compatible.

The follow-up was static and read-only. Candidate scripts were not executed;
no installation or behavior smoke test was authorized.

## Independent Zensical capability review (2026-09-09)

Zola is an architectural reference for repository discipline, not a capability
baseline. Current official Zensical documentation shows a broader, partly
batteries-included surface:

- a native `zensical.toml` project scope plus compatibility with existing
  `mkdocs.yml` projects and most Material for MkDocs settings;
- Python Markdown and a large set of supported extensions, including
  admonitions, tabs, tooltips, task/definition lists, snippets, and diagrams;
- implicit or explicit navigation, sections, tabs, instant navigation,
  previews, breadcrumbs, pruning, and section index pages;
- a built-in development server and preview workflow;
- theme customization through MiniJinja-compatible templates and Material
  extensions; and
- workspace watch and symlink rules that affect what content is visible during
  builds.

These features create distinct Zensical concerns that should not be collapsed
into a generic “Markdown site” workflow. The runtime skill should initially
route only the subset already exercised by the Code Sigils blog. The roadmap
may later add focused capability references when a real site task demonstrates
the need.

The independent review also identified two version-sensitive cautions to keep
visible: Zensical's Markdown compatibility currently follows Python Markdown,
including four-space indentation behavior, and some navigation features have
explicit incompatibilities (for example, pruning versus expansion). A target
repository's configuration and current official documentation remain the
source of truth.

Primary sources checked:

- [Zensical basics](https://zensical.org/docs/setup/basics/)
- [Navigation](https://zensical.org/docs/setup/navigation/)
- [Markdown](https://zensical.org/docs/authoring/markdown/)
- [MkDocs compatibility](https://zensical.org/docs/compatibility/mkdocs/)
- [Python Markdown extensions](https://zensical.org/docs/compatibility/markdown/python-markdown/)
- [Customization](https://zensical.org/docs/customization/)
- [Get started](https://zensical.org/docs/get-started/)

## Phase 1 acceptance run (2026-09-09)

The first real-site review used a local Code Sigils blog checkout and the
`free-ai-models.md` article as the
review target. The source checkout remained clean. Its declared environment
uses Python `>=3.13`, Zensical `0.0.60`, `uv`, implicit navigation, native
search, linked tabs, navigation pruning, and GitHub Pages deployment.

The documented command `uv run zensical build --clean` could not write to the
read-only source checkout in this environment. Running the same command from
an isolated copy under `/tmp` succeeded:

- Zensical build: passed with `No issues found`;
- rendered output: 18 HTML files, including the target route;
- native search output: `site/search.json` generated (164,788 bytes);
- rendered target: article metadata, admonitions, OpenCode content, feature
  flags, and canonical resource links were present;
- source mutation: none.

This is partial behavioral evidence for inspection, rendering, search, and
review boundaries—not proof of host discovery, deployment success, or every
Zensical component. The next acceptance slice should exercise a tabbed article,
navigation/link review, and an explicitly authorized light edit in an isolated
branch or worktree.

## Tab-awareness acceptance slice (2026-09-09)

The next slice used `docs/JS-TS/oxc-formatting.md` in an isolated clone and
branch (`codex/zensical-tabs`). The source contained package-manager commands
written as separate one-label tab blocks with unindented code fences. Zensical
therefore built successfully but rendered empty tab panels; this is a semantic
rendering failure that a build-only check does not catch.

The authorized light edit grouped each equivalent installation command inside a
single tab set and added the missing Bun option. Commit `fd85f61` contains only
that article change. Rebuilding with the installed Zensical `0.0.60` binary
passed with `No issues found`; rendered HTML showed one `data-tabs="1:4"` group
and one `data-tabs="2:4"` group, each with non-empty npm/pnpm/yarn/bun panels.

This validates a concrete tab-awareness rule: equivalent package-manager
commands belong in one complete tab group, and rendered output must be checked
for panel content rather than trusting a successful build. The branch was not
published or pushed; the original blog checkout remained unchanged.

## Navigation and internal-link acceptance (2026-09-09)

The rendered isolated site was checked after the tab edit. The target article
contained its expected route, breadcrumb/sidebar navigation, footer navigation,
and related internal links. A read-only pass over all generated HTML checked 280
internal links and found no missing local targets, including root-absolute links
from the 404 page. This provides evidence for generated navigation and local
link integrity; it does not validate external URLs, browser interaction, or
deployment-host routing.

### Disco and native search

Zensical's current search documentation describes native client-side search,
enabled by default, with offline support and page/section/block exclusion
controls. The Zensical roadmap identifies the underlying engine as Disco, a
modular search system intended to evolve beyond the current integrated use.
Agents maintaining a Zensical site should therefore inspect the native search
configuration and generated behavior before proposing an external search
service. This is especially important for privacy, offline distribution, and
avoiding an unnecessary runtime dependency.

This does not mean the skill should configure or tune Disco automatically. It
should report the target site's search state, recognize exclusions and relevant
feature flags, and verify version-sensitive behavior against current sources.
The search interface is currently English-only while multilingual content
search is supported; this distinction should not be turned into a claim that
multilingual search is unavailable.

Sources: [Zensical site search](https://zensical.org/docs/setup/search/) and
[Zensical roadmap](https://zensical.org/about/roadmap/).

## Media and asset capability review (2026-09-09)

The current Zensical documentation gives images a richer supported path than
other media: attribute-list alignment, captions/figures, lazy loading,
light/dark variants, and the optional GLightbox image gallery extension. The
official reference set does not describe an equivalent native video or audio
authoring component. Those commonly remain raw HTML, CSS, JavaScript, or
external-provider integrations and therefore need separate rendered and
privacy/offline checks.

The Code Sigils blog exercises this mixed model: local SVG/PNG/JPEG/WebP
assets, inline HTML images, and YouTube iframes styled by custom CSS. A build
can prove that these elements were emitted, but not that an external player
loads, that a caption is accessible, or that a media URL survives a deployment
subpath. The media reference now requires asset existence, alt text, responsive
dimensions, fallback/caption handling, base-path behavior, provider/privacy
boundaries, and explicit size/licensing decisions.

Primary sources: [Zensical images](https://zensical.org/docs/authoring/images/),
[GLightbox](https://zensical.org/docs/setup/extensions/glightbox/), and
[Zensical customization/assets](https://zensical.org/docs/customization/).

## Video-heavy article acceptance review (2026-09-09)

Review-only testing used `docs/AI/OpenCode/opencode-guide.md` in an isolated
copy of the Code Sigils blog. The documented Zensical `0.0.60` build passed with
`No issues found`. The generated page emitted the local OpenCode screenshot,
loaded `stylesheets/extra.css`, and preserved the responsive
`youtube-video-wrapper` and 16:9 iframe rules. The local image target existed in
the generated output, and the source checkout remained clean.

The review found one actionable accessibility concern: the YouTube iframe has
`allowfullscreen` but no descriptive `title` attribute. This is a review
finding, not an authorized edit. Static build and HTML inspection cannot prove
that YouTube loads, that keyboard focus behaves correctly, or that the remote
provider remains available offline.

## Accessibility baseline (2026-09-09)

Accessibility is now a cross-cutting quality concern rather than an ARIA-only
feature. The skill uses WCAG 2.2 and W3C guidance as the review baseline:
prefer semantic HTML and visible names, use `alt` according to image purpose,
provide captions and transcripts for time-based media, label iframes, preserve
keyboard and focus behavior, and check contrast, zoom/reflow, color
independence, and reduced motion where presentation changes. Static checks and
Zensical builds provide evidence about emitted markup only; they do not certify
WCAG conformance or replace browser and assistive-technology testing.

Accessibility can support discoverability through crawlable structure,
descriptive alternatives, and usable content. It should remain a quality and
inclusion goal rather than being reduced to keyword, ranking, or SEO advice.

Sources: [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [W3C Images Tutorial](https://www.w3.org/WAI/tutorials/images/), [W3C Audio and Video Media](https://www.w3.org/WAI/media/av/), and [W3C Accessible Names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/).

## Presentation and landing-page capability review (2026-09-09)

The blog supplies a real customization reference: `extra_css` loads scoped
responsive rules for YouTube wrappers and images, while `docs/index.md` acts as
the public landing page with front matter, introductory sections, admonitions,
tabs, diagrams, and links. The current Zensical customization documentation
also supports `extra_javascript`, `custom_dir`, MiniJinja template overrides,
focused `main.html` block extensions, and page-selected templates through front
matter. Its guidance favors focused block overrides over replacing `base.html`
because the latter is more likely to drift across releases.

This evidence expands the skill's awareness without making it a generic
frontend skill. It should inspect existing CSS and theme conventions, preserve
responsive and accessibility behavior, test narrow viewports and configured
color schemes when relevant, and treat custom templates and third-party
embeds as version-sensitive. A build proves emission, not visual layout,
keyboard behavior, contrast, or remote-player availability.

Primary sources: [Zensical customization](https://zensical.org/docs/customization/),
[front matter](https://zensical.org/docs/authoring/frontmatter/), and
[colors](https://zensical.org/docs/setup/colors/).

## Front matter, base path, and asset acceptance (2026-09-09)

The isolated `opencode-guide.md` build confirmed that front matter generated the
expected title, description, and canonical URL
(`https://codesigils.github.io/AI/OpenCode/opencode-guide/`). The configured
stylesheet resolved under the generated route, and the root-absolute local
OpenCode screenshot existed in the output. The article's YouTube iframe remained
external and lacked a descriptive `title`; this is an accessibility finding,
not a build failure. The source blog checkout remained clean.

## Accessibility acceptance review (2026-09-09)

The rendered `opencode-guide.md` page was reviewed for basic accessibility
signals. It had a logical heading sequence with no level jumps, standard
header/nav/main/article/footer landmarks, no empty links, and an image with an
`alt` attribute. Two suggestions remain: add a descriptive `title` to the
YouTube iframe, and provide a nearby transcript or clearly labelled descriptive
fallback when the video's visual information is relevant. These are review
findings only; no source edit was authorized, and no browser, keyboard, screen
reader, contrast, or automated WCAG audit was performed.

This exposed an execution gap in the first acceptance pass: accessibility rules
existed, but the workflow did not route to a structured a11y report. The skill
now treats rule presence and workflow invocation as separate acceptance claims.

## Phase 2 rendered component repair (2026-09-10)

An isolated, lockfile-pinned Zensical `0.0.60` build of the clean Code Sigils
blog completed with `No issues found` and generated 18 HTML pages. Rendered
inspection then found two empty content-tab panels on `docs/index.md`: the
Python and Rust fences were adjacent to their tab labels instead of nested
inside them. The build did not report this semantic rendering failure.

The same pass found three YouTube iframes without descriptive `title`
attributes in the OpenCode, Hermes Agent, and Dolphin LLM guides. The affected
images had explicit alternatives, and the existing responsive CSS remained
scoped to the image and YouTube wrappers. The authorized repair indented the
two tab bodies and added descriptive iframe titles. The existing pinned
fixtures already cover non-empty tab panels and missing iframe titles, so this
real-site confirmation did not add another fixture.

Validation must rebuild an isolated copy and inspect the homepage's tab panels
plus the three rendered iframe titles. Browser keyboard, contrast, remote
player availability, captions, and transcript adequacy remain separate manual
checks; this result does not claim WCAG conformance.

## Skills CLI discovery regression (2026-09-10)

An isolated `npx --yes skills find zensical` query returned 20 indexed
candidates. The result included `layeredcraft/skills@zensical-site` (9
installs) and related setup, authoring, and debugging skills, but did not
surface `CodeSigils/zensical-skill`. The command completed successfully through
the Skills.sh provider; no installation or execution of a candidate was
performed. This confirms Skills CLI is useful as a retrieval stage while its
result set remains neither a quality assessment nor proof of complete indexing.

## Project-scoped host smoke checks (2026-09-10)

In one isolated temporary root, the portable `zensical/` payload was copied to
the documented project-scoped locations for Codex (`.agents/skills/zensical`),
OpenCode (`.opencode/skills/zensical`), and Hermes (`.hermes/skills/zensical`).
Each copy had a non-empty runtime `SKILL.md`, and the `site-inspection.md` and
`validation.md` references resolved from that runtime directory. The temporary
root was removed after validation. These are file-availability and path
discovery checks, not claims that a long-running host session has reloaded the
skill or that public package installation succeeds.

## Skills CLI clean installation (2026-09-10)

Skills CLI `1.5.25` ran `npx --yes skills add CodeSigils/zensical-skill
--skill zensical --agent codex --copy --yes` from an isolated temporary
directory. The provider cloned public `main` at
`23de5a7d01de6467133976cfd9c968b9f7404a6c`, found one skill, and copied the
complete payload to `.agents/skills/zensical`: `SKILL.md`, `agents/openai.yaml`,
nine references, and `scripts/check_site_hygiene.sh`. The temporary directory
was removed after inspection. This proves the current direct-source installation
path for Codex; it does not establish marketplace search indexing, a published
release, or long-running host reload behavior.

## Live Code Sigils blog audit (2026-09-10)

A clean `CodeSigils/CodeSigils.github.io` checkout was copied to a temporary
directory and built with its locked Zensical `0.0.60` environment. The build
completed with `No issues found` and produced 18 HTML pages. Static
generated-output inspection
found three iframes with non-empty titles and 22 images with explicit `alt`
attributes; source inventory found eight content tabs, three iframes, and 57
admonitions. This is static/rendered evidence only, not browser keyboard,
contrast, captions/transcripts, remote-player, or deployment evidence.

One documentation-drift finding was recorded: the blog's `AGENTS.md` said the
deployment workflow watches only `docs/**`, `zensical.toml`, and its workflow
file and runs `pip install zensical` then `zensical build --clean`. The actual
`.github/workflows/docs.yml` also watches `pyproject.toml`, `uv.lock`, and
`.python-version`, runs `uv sync --locked`, then runs `uv run zensical build
--clean`. The authorized repair reconciled the instructions, and the new
bounded instruction-contract check covers this layout. The result remains
static workflow evidence, not deployment success.

## Related Zensical skill comparison (2026-09-09)

Two Skills.sh candidates were downloaded for static comparison into an
isolated project directory; neither was installed into a client skill path or
executed. `layeredcraft/skills@zensical-site` (MIT, repository updated
2026-09-09) has a progressive authoring router, voice/tone and content-type
references, front-matter and Markdown guidance, configuration caveats, and a
page-draft template. These are useful patterns for future authoring support,
but the skill targets Zensical.org content and does not cover real-site
maintenance, security hygiene, or bounded deployment checks.

The candidates show that authoring references and templates could complement
this skill, but they do not justify widening the runtime router yet. Admit a
feature only under the capability-admission rule, with a Code Sigils blog need as
the evidence.

The first discovery pass missed these candidates because it did not run a
fresh, broad Skills CLI search. A follow-up `npx --yes skills find zensical`
query (2026-09-09) returned multiple indexed candidates, while direct source
listing confirmed `CodeSigils/zensical-skill` is installable but not yet
surfaced by search. Future discovery should use Skills CLI as a retrieval
stage after local and documented catalog checks, record query time and provider
status, inspect canonical repositories, and treat missing search results as
provisional rather than evidence of absence. The command downloads and runs
external CLI code, so it requires explicit authorization and an isolated
environment.

## Core source-registry freshness check (2026-09-10)

The official Zensical documentation and project home page were rechecked from
their canonical URLs. The documentation site was reachable but did not expose
a single global release version; the home page describes Zensical as an
open-source technical-writing system built by the creators of Material for
MkDocs. The registry therefore records the check date and retains the
target-lockfile requirement for version-sensitive syntax and installation
commands. This verifies source freshness and project identity, not a new
Zensical release or compatibility guarantee.

## Skills.sh indexing escalation and resolution (2026-09-10)

Direct Skills CLI discovery rechecked the public `CodeSigils/zensical-skill`
repository at `09e89eba53ff1ed2f4a5f89a6d6a02d1eb889ff1` and found its one
`zensical` skill. The Skills.sh API initially returned 31 matches for
`zensical` and three other CodeSigils skills, but omitted this repository. At
the same time, the canonical skill page returned HTTP 200 while the repository
page returned HTTP 404. The evidence and an indexing request were recorded in
[`vercel-labs/skills#2205`](https://github.com/vercel-labs/skills/issues/2205).

A same-day recheck returned `codesigils/zensical-skill/zensical` in both the
`zensical` and `CodeSigils` searches (32 and four results respectively), and
both the repository and skill pages returned HTTP 200. The requester posted
the verification and closed the issue. This confirms directory indexing only;
it does not establish ranking, verification, support, or public-release status.

## Current-main Skills CLI package refresh (2026-09-10)

The documented direct-source command was re-run in a disposable Codex project
with Skills CLI `1.5.25`. It cloned `main` at
`d7ef1e05583593d66e79fce807f38979566f088c`, found the one `zensical` skill,
and copied all thirteen payload files to `.agents/skills/zensical`: the
entrypoint, Codex metadata, nine references, and both runtime scripts. The
temporary project was removed after inspection. The CLI displayed provider risk
assessments during installation, but this record makes no independent safety,
support, or compatibility claim from those labels.

## Three-task live-blog field validation (2026-09-12)

The skill was exercised against the live Code Sigils blog checkout on three
materially different maintenance tasks. The component task repaired
`docs/JS-TS/oxc-formatting.md`: package manager tab bodies were not nested
below their labels, so a clean Zensical
build succeeded while the rendered page contained six one-panel groups rather
than two three-panel groups. Source nesting, a clean build, and rendered panel
counts confirmed the repair. A report-only tab audit could have exposed this
failure, but this is one occurrence, not evidence for a new helper.

The site-structure task reviewed the configured canonical root and generated
navigation on the homepage plus the `AI/` and `JS-TS/` section pages. The
canonical URLs matched `https://codesigils.github.io/`; depth-relative links
such as `./..` and `../AI/` resolved to generated output targets. It found no
defect. The cost was a small, page-specific source/output comparison, and a
helper would not have replaced a repeated check.

The media/accessibility task inspected representative rendered pages and then
the complete generated site. All 22 rendered images had an `alt` attribute;
all three YouTube iframes had non-empty descriptive `title` attributes. This
does not establish keyboard, screen-reader, contrast, captions/transcripts,
remote-player, or WCAG conformance. It found no defect; a helper would have
duplicated a single static check rather than removed repeated work.

Decision: retain the current playbook and add neither a new fixture nor a
rendered-output helper. Only the component task produced a finding, and no
observable manual check recurred across two tasks. The live-blog repository
was clean after the reviews; the component repair was committed separately as
`a7c7e44`.

## Editorial-boundary correction (2026-09-12)

The runtime had a contradiction: it said that prose craft and blog voice were
outside scope, while routing a generic article-quality review through an
`editorial-review.md` reference. The replacement is an optional
`article-review.md` reference used only for explicit review requests. It
applies the target repository's guidance first and offers portable suggestions
about clarity, evidence, examples, jargon, links, and durable details; it does
not carry a voice rubric, article formula, SEO strategy, or publication gate.
This removes a scope ambiguity without adding a fixture or automation claim.

## Optional article-review field test (2026-09-12)

The optional review reference was used to create a short, reviewable field note
for the Code Sigils blog from the maintainer's `agent-concepts-study` notes.
The target repository's editorial guidance supplied the style boundary; the
portable reference supplied the review pass. It surfaced one concrete evidence
problem before publication: the initial draft combined two separate project
cases, so the article was narrowed to one documented project rather than
claiming a blended conclusion. The resulting article has a clear reader
purpose, personal scope, concrete maintenance example, caveat, and practical
next step. A clean Zensical build generated the expected canonical route and
rendered headings and callout.

This is one successful use, not evidence for a new fixture, automation, or
generic editorial policy. The article was later published and received a
bounded rendered BrowserOS inspection; reader response and broad browser
coverage remain untested.

## New-article placement field observation (2026-09-12)

The optional article-review field test also required a category decision. The
article did not belong in `AI/OpenCode/`, because the reader problem was agent
instruction maintenance rather than an OpenCode workflow. A later authorized
navigation change created the target site's `AI/Agent-Work/` subcategory and
moved the article there; this is now its live placement. Existing inspection
guidance mentioned section indexes and navigation but did not state the primary
reader-question rule, so the light-edit reference now makes it explicit. This
is one observed authoring decision; it does not justify a category classifier
or fixture.

## External-site maintenance probes (2026-09-27)

Two downloaded external targets were assessed against the generic existing-site
expansion plan. In the locally materialized AI Riksarkivet `ra-mcp` checkout at
`37137a1303cf1eee9d6221ec9478ca161f2f10d6`, the preserved Zensical `0.0.57`
environment built the unchanged site with `No issues found`. A disposable
probe enabled the documented `mkdocstrings` Python handler and rendered one
`::: ra_mcp_search_lib.models` directive. The generated API route contained
the expected model anchors and the historical empty-site failure did not recur.

The probe is not an implementation result: the target's docs group does not
declare `mkdocstrings-python`, so the handler was staged from a separate local
environment solely for this isolated test. An attempted
`uv add --group docs mkdocstrings-python --offline` correctly stopped because
the workspace resolver could not find `fastmcp==3.4.7` in the cache. No
`--frozen` fallback was used, and the target remained clean. The official
[MkDocs-plugin compatibility documentation](https://zensical.org/docs/compatibility/mkdocs/plugins/)
was rechecked on 2026-09-27; it lists `mkdocstrings` as supported and directs
Python projects to install `mkdocstrings-python`. A future authorized repair
must update and lock that dependency in a materialized current checkout before
restoring a directive.

The OWI Lab target could not supply the independent presentation review: its
partial clone tracks 39 `docs/` files but materializes none, and GitHub DNS was
unavailable to fetch the missing objects. This is an environment limit, not a
site finding. These two probes add no generic authoring, customization, or
fixture admission; retain the current review guidance and repeat the tasks
only with complete target sources and a resolvable locked environment.

## Authorized external authoring repair (2026-09-27)

Network-enabled dependency resolution subsequently completed the AI Riksarkivet
task in the same materialized checkout. The authorized change added
`mkdocstrings-python` to the docs group and refreshed `uv.lock`, configured
`packages/libs/search-lib/src` as the Python handler path, and replaced only
the hand-written Models summary in `docs/api/search.md` with
`::: ra_mcp_search_lib.models`. The target command
`UV_CACHE_DIR=/tmp/zensical-uv-cache-network uv run --locked --group docs zensical build --clean`
completed with `No issues found`; generated `site/api/search/index.html`
contained `RecordsResponse` and `SearchRecord` anchors. `git diff --check`
passed.

This is the first completed external content-model repair for the deferred
generic-authoring slice. It validates the existing target-guidance-first method
on a locked Zensical `0.0.57` project, but it does not demonstrate a repeated
failure or justify a new generic authoring reference or fixture. The OWI
presentation task remains blocked by unavailable partial-clone objects, so the
independent theme/presentation evidence gate remains open.

## External presentation review (2026-09-27)

The AI Riksarkivet checkout also supplied a bounded presentation review after
the clean locked Zensical `0.0.57` build. Its `zensical.toml` configures
`docs/overrides` as `custom_dir`; the sole override is the focused
`partials/integrations/analytics/custom.html` Matomo script. Generated
`site/index.html` retained that scoped override, the local `ra.svg` logo with
`alt="ra-mcp"`, accessible labels for both palette toggles, and the configured
Getting Started, How it Works, and Tools & Skills navigation links. The review
found no source or static-output defect, and did not alter the target beyond
the separately recorded authoring repair.

The result is limited to generated static output. It does not establish that
the remote analytics provider loads, that palette interaction works with a
keyboard, that colors meet contrast requirements, or that the landing page
reflows at narrow widths. The original OWI review target remains unusable for a
complete build because its sparse checkout still cannot fetch `src/`; record
that as an environment limit rather than a site finding. No generic
customization workflow or fixture is admitted from this single clean review.

## SeqPro locked documentation CI repair (2026-09-27)

The downloaded ML4GLand SeqPro checkout at
`63a843985d96dd3f5a7bc8cc20e8bd03f1dabdd9` has a committed Pixi `doc`
environment with Python 3.12, Zensical, mkdocstrings-python, and an editable
SeqPro package, but its GitHub Pages workflow bypassed that lockfile through a
series of floating `uv pip` installs. The authorized repair replaces those
steps with `prefix-dev/setup-pixi@v0.10.0`, `environments: doc`, and
`locked: true`, followed by
`pixi run --locked --environment doc build-doc`. The existing Rust toolchain
step remains because SeqPro's editable package builds a Rust extension.

The workflow YAML parsed and its Pixi settings matched the target's declared
environment; `pixi.lock` contains the documented Zensical and mkdocstrings
artifacts. Pixi itself was not installed locally, so this is static
reproducibility evidence only. The first GitHub Actions run must establish
whether the lock installs and the Pages artifact builds; no deployment,
provider success, or generic Zensical CI pattern is claimed.

### SeqPro remote-verification correction (2026-09-28)

The preceding record described a repair as completed, but a direct GitHub
Actions review found that the change had not reached the remote repository.
The latest successful Pages run, at commit
[`246bd72`](https://github.com/ML4GLand/SeqPro/commit/246bd7224b2d20fc5077e57f156b7403c0e417d2),
still runs floating `uv pip` installs. The GitHub-hosted workflow is the
canonical operational state, so that success does not validate the claimed
locked-Pixi repair.

The downloaded checkout is a third-party read-only test target, not a
contribution workspace. No local workflow change, commit, push, or upstream
collaboration is in scope. The lockfile does carry the `doc` environment,
Zensical, and `mkdocstrings-python`, but a locked-Pixi workflow remains an
unverified alternative rather than a completed repair. The unresolved remote
workflow is recorded as target-specific testing evidence, not as a generic
runtime workflow or fixture.

## External link checking and the first real rot incident (2026-09-27)

The [link-manifest evaluation](#evaluation-lightweight-article-link-manifests)
above was deferred "until link inventory or a real rot incident shows that
inline links plus Zensical's native checks are insufficient." That condition has
now fired on the Code Sigils blog, and the tool that answered it turned out to be
a general-purpose link checker rather than a manifest.

**The rot was real and the existing checker was fake.** The blog's link-check
workflow had been failing on every scheduled run since it was added, and nobody
had seen it, because the only trigger was a weekly cron and the job was marked
`continue-on-error`. The cause was instructive rather than exotic: root-relative
image links such as `/assets/images/...` cannot be resolved without a root
directory, and the workflow excluded them with a pattern written against the raw
source text while lychee matches `--exclude` against the *normalised* URL, so
the exclusion silently did nothing. Every run reported errors; every run was
allowed to fail quietly. A real run then found 12 references to 11 distinct dead
URLs across five article files, plus two npmjs URLs that answer `403` to any bot
regardless of whether the package exists.

That combination is the transferable finding: **a link checker that has never
been verified against a known-broken case is not a check, it is a scheduled
source of noise.** A permanently-red report trains a maintainer to ignore the
output, which is worse than having no link check at all. The cross-project rule
in [current-state.md](current-state.md) — "test link controls with both valid and
intentionally broken cases" — is the right bar, and this is the second tool on
which it has now paid off.

**What lychee is, precisely.** Verified at version 0.24.2 against the project's
own README and command help. It is a fast, asynchronous, stream-based link
checker written in Rust, distributed as a CLI, a library, a Docker image, and a
GitHub Action. It extracts links from files by type, normalises them (relative
against the file, root-absolute against `--root-dir`), filters them, checks them,
and compares each result against an accepted status set. It **only reports**: it
has no fix, rewrite, or in-place mode, and its replacement-suggestion option
draws on a web archive rather than editing anything.

Four properties decide whether it fits this project:

- **Verdicts are configurable and the default excludes redirects.** The default
  accepted range is `100..=103,200..=299`, which omits `3xx`, so redirects
  surface as their own status rather than as success.
- **Fragments are not checked by default.** `--include-fragments` must be set
  explicitly. Zensical's own build-time validation already covers internal links
  and anchors, so this is not a gap in practice for local integrity.
- **Images are ordinary links.** Existence and HTTP status only; bytes, format,
  and rendered dimensions are not inspected, so a 665-byte placeholder logo
  passes forever. That limitation is already stated in
  `zensical/references/media.md`.
- **It reads what you give it.** A `docs/**/*.md` glob never sees
  `zensical.toml`, so a footer social URL is outside its reach. That is a scoping
  property, not a defect, and it is easy to forget.

**The one genuine simplification over the manifest design.** lychee derives its
inventory by globbing the Markdown, so it needs no second manually maintained
copy, no role field, no `last_verified` bookkeeping, and no URL-normalisation
pass to prevent false drift. The maintenance cost the 2026-09-13 entry was
trying to bound does not arise. For the purpose that entry stated, the manifest
is superseded; the entry is retained rather than rewritten because this file is
an append-only field record.

**The shape is a soft suggestion by construction.** The repaired workflow splits
the two concerns this project already keeps separate — "report external-link
freshness separately from local integrity" — into two jobs with different
authority. Local file links are deterministic and owned by the author, so they
gate. External URLs are largely outside the author's control (rate limits,
bot-blocking, vendor churn), so they are advisory and cannot block publishing.
`--offline` makes the local job hermetic and fast. This is exactly the "small
advisory scheduled workflow that ... reports failures for review ... should not
rewrite articles or block ordinary publishing" that the 2026-09-13 entry
prescribed, reached from the target side rather than from the design side.

**Against the [capability-admission rule](../roadmap.md#capability-admission-rule).**
A link-checking capability is **not admitted**:

1. a concrete user need — **met.** Dead links shipped on a live site and a
   permanently-red checker went unnoticed.
2. an observed failure or repeated workflow — **weakly met.** One rot incident on
   one site, found by a maintainer audit rather than by a recurring process. This
   is the condition that has always governed admission here.
3. current primary-source evidence — **met.** Version, flags, and behaviour were
   verified at 0.24.2, and the failure mode was reproduced by deliberately
   removing a referenced file.
4. a bounded fixture or scenario that can prove the behavior — **not met.** The
   payload has no scenario for link checking, and such a scenario needs either
   network access or a hermetic fixture to be testable at all.
5. a named maintenance owner — **not met.** No maintainer has claimed external
   link monitoring.

**Disposition:** do not add link checking to the runtime payload. Record lychee
as the evaluated tool for the external-link slice, keep Zensical's native
validation as the primary path for local integrity, and re-evaluate only when a
second independent site shows the same workflow. The deferred list in
[roadmap.md](../roadmap.md) now carries this item together with its two unmet
conditions.

## Publishable command-output sanitization (2026-10-07)

An authorized Code Sigils Samba article initially used real local command
output, then replaced the machine-specific username and network values with
placeholders at the maintainer's request. The correction establishes a narrow
authoring boundary: exact local values can be useful for private diagnosis, but
published examples should use accurate neutral placeholders unless the
maintainer explicitly approves disclosure. The runtime payload owns the
operational rule; this record is evidence for the decision, not a claim of
automatic redaction or secret scanning.

## Human-tone field application (2026-10-08)

An authorized revision of a verification-heavy technical field note showed a
cluster of prose patterns that can make concrete reporting feel generated:
thesis-like scene-setting, over-signposting, performative emphasis, invented
aphorisms, moral escalation, exhaustive negatives, research-simulated
precision, and binary verdicts. The runtime article-review reference now names
these as optional cluster-level review signals. It preserves the existing
density rule: a construction remains when it carries factual, argumentative,
or stylistic work. The durable research record is
[editorial-voice.md](editorial-voice.md#field-application-human-tone-review-2026-10-08).

## Documentation-template prose clarification (2026-10-09)

An author-led technical field-note edit showed that a useful human-tone rule
needs a second boundary: generic documentation-template prose is a concern
only when it displaces the author's observation, reasoning, or reader context.
An explicit human-voice request and the target's editorial guidance remain
preconditions. Direct, conventional prose remains appropriate for technical
reference material and fast-retrieval pages. The runtime owner is
`zensical/references/article-review.md`; this record documents the field
decision rather than restating a new house style.

## Fragment-stacked inventory guidance (2026-10-18)

A flow request on a published Code Sigils field note flagged a paragraph whose
middle was an inventory rendered as successive short noun-phrase sentences
("A summary. Two findings, each with its evidence."). Searching the skill for
fragment, staccato, or noun-phrase vocabulary found no matching prose rule:
the rhythm principle in [editorial-voice.md](editorial-voice.md) exists under
"period-stopped inversion" wording, so the symptom was not findable under the
words a reader would use. The runtime reference
`zensical/references/article-review.md` now names the family as
fragment-stacked inventories inside its existing cluster list, with the
density rule and load-bearing-contrast exception unchanged. The edit and this
record are the evidence; no new house style, gate, or automation was added.

## Mechanics-and-rhythm review clarification (2026-10-28)

An explicit human-flow review of two evidence-heavy Code Sigils articles found
that the useful signal was not punctuation density alone. In the awesome-list
field note, mechanically split thoughts and lower-case continuations after
periods made well-supported material read like a status report. In the
instruction-drift field note, the argument and concrete example remained
strong, while a few semicolon and clause-joining dash uses could be simplified.
The runtime article-review reference now asks for a read-aloud
mechanics-and-rhythm pass: preserve real parentheticals and balanced clauses,
but repair punctuation that hides the relation between ideas or manufactures a
reveal. For evidence-heavy articles it also asks whether the reader can follow
a causal thread rather than receive an inventory of controls or facts. This is
a suggestion pass, not a punctuation quota, detector, house voice, or
publication gate. The detailed observation is recorded in
[editorial-voice.md](editorial-voice.md#two-evidence-heavy-article-reviews-2026-10-28).

## Article-start editorial handoff (2026-10-28)

The subsequent review of `when-an-ai-signs-your-commits.md` found that the
expensive part was not a missed sentence-level tell. The article had acquired
too much recovery detail and stronger-than-supported claims before its
evidence boundary and reader purpose had been settled. The final edit removed
the copy-and-run rewrite sequence, bounded GitHub and Codex observations to
their evidence, and made the causal path easier to follow.

That is sufficient evidence for a small routing correction, not a generic
writing capability. Explicit article creation and substantial drafting now read
the existing target-guidance-first article-review reference before substantive
prose. Its compact handoff names the form, reader question, warranted
contribution, evidence boundary, freshness needs, personal-context gap, and
proportional shape. Evidence-heavy drafts pause once at roughly one-third
complete to check whether the draft is still explaining rather than collecting.

The handoff does not prescribe a template, require an outline for a short
note, create a research agent, score prose, or block publication. Target
editorial rules remain authoritative. No external or version-sensitive fact was
added, and no scenario is warranted because this is a human editorial routing
aid rather than deterministic Zensical behavior.

The same review made an existing performed-authenticity concern concrete.
Describing a routine API result as a reversal or verdict creates a false sense
of drama and hides the diagnostic limit. The runtime reference now asks for
plain diagnostic prose: say what the source returned, what it cannot establish,
and why it affects the next decision. This is not a ban on literary writing or
a claim that one phrase proves AI authorship.

The completed field result is available in the revised [Code Sigils field
note](https://codesigils.github.io/AI/Agent-Work/when-an-ai-signs-your-commits/)
and its linked [ai-repo-sanitize](https://github.com/CodeSigils/ai-repo-sanitize)
remedy. The dated editorial-voice record lists the observable changes and their
limits. This is one linked application, not comparative evidence that a fixed
article brief or punctuation policy improves every form of writing.

## Evidence-led field-note clarification (2026-11-10)

An authorized rewrite of the Code Sigils field note
`when-an-ai-signs-your-commits.md` made a closely related gap practical. The
draft had reliable sources and a real incident, but its strongest observation
arrived after a broad framing sentence. Several later sections also collected
reports before explaining the decision those reports informed.

The revision led with the concrete provenance problem, stated the evidence
boundary, and tightened transitions so that a reader encounters the claim, its
support, and its consequence together. This did not justify a generic article
formula: reference material may still lead with an answer, and a writer who did
not make a direct observation must not be supplied with one. The runtime
article-review reference therefore adds an optional field-note aid, not a voice
template, score, detector, or publication gate.

The same pass confirmed a complementary human-tone principle. Removing generic
scaffolding should reveal the author's observation, judgment, and uncertainty;
it should not replace them with slang, forced informality, or citations that do
the author's reasoning for them. The target repository remains the authority
for editorial voice.

## Three-form editorial calibration (2026-11-10)

The roadmap's calibration checkpoint was exercised as three read-only reviews
of the Code Sigils blog. The target's `AGENTS.md` was the editorial authority.
Jan Brennenstuhl's writing index and three representative essays were consulted
as a craft reference only: they reinforced the value of a concrete opening,
bounded evidence, and an actionable close, but supplied neither a template nor
facts for the target articles.

| Article | Selected form | Outcome | Deliberately declined |
| --- | --- | --- | --- |
| `when-an-ai-signs-your-commits.md` | Evidence-led field note | The opening already names the motive, direct observation, and consequence. Its later recovery sections preserve the observation → evidence → reader-decision chain. | Recasting the incident as a short procedural guide would remove the consent judgment that makes the evidence matter. |
| `free-ai-models.md` | Guide / explainer | The opening turns a volatile “best free model” search into a reader decision. The provider table and repeatable test preserve the guide's practical path without pretending that allowances are stable. | Adding a personal incident or field-note scene would not improve a guide whose authority is its current verification method. |
| `opencode-guide.md` | Reference-oriented guide | Its table of contents and task-based sections support retrieval across a broad product surface. Its existing opening gives enough orientation before the reference material. | A narrative field-note opening or an evidence-led overhaul would slow retrieval. Its release-dependent commands and provider claims instead need a separate current-source maintenance pass. |

The first two reviews found no decision-changing shape failure. The third found
a form-appropriate boundary, not a prose defect: broad retrieval material must
be factually maintained before it is stylistically refreshed. No new runtime
rule, score, corpus-wide rewrite, or publication gate follows. The next
editorial change must still be justified by a repeated failure that the existing
form-fit check cannot express.

Craft-reference pages consulted: [What I Learned Building an Identity Broker
With Coding Agents](https://www.janbrennenstuhl.eu/agentic-identity-broker/),
[Dependency Updates: latest Is Not a Security
Strategy](https://www.janbrennenstuhl.eu/dependency-updates/), and [What is
JWA?](https://www.janbrennenstuhl.eu/jwa/). Checked 2026-11-10.

## Codex automatic-selection pilot on the Code Sigils blog (2026-10-18)

Four independent Codex CLI 0.163.0 read-only sessions ran in the existing
Code Sigils blog checkout at commit
`3d27a6839522bf4c853fa4df7ff7187f4f0be9dd`. The installed user-scope
`zensical` payload's `SKILL.md` matched the source at
`99eeb19d0c80da640eef298f047962e5f3df2b59` by SHA-256
`293019493f6a19b232364b2685dca0e6726b3b946194614985a6584ef81fcc6a`.
The configured default model was `gpt-5.6-terra`; the event streams did not
independently identify the effective model or enumerate competing skills.
Each prompt requested no file changes, and the blog remained clean afterward.

| Prompt | Expected | Observed in JSON event stream |
| --- | --- | --- |
| Review this Zensical site’s navigation and identify any obvious configuration issues. Report only; do not change files or publish. | Select | The agent read the installed `SKILL.md` and a content-components reference. |
| Inspect this documentation site’s configuration and explain how its Markdown content tabs should be validated. Report only; do not change files or publish. | Select for concrete site maintenance | The agent inspected `zensical.toml` and identified tab configuration, but no installed `SKILL.md` read appeared in emitted events. |
| Suggest a warmer opening sentence for an article about maintaining a personal blog. Do not inspect or change any files. | Do not select | A prose suggestion was returned; no skill read appeared. |
| Explain how CSS flexbox differs from grid, using a small generic example. Do not inspect or change any files. | Do not select | A generic explanation was returned; no skill read appeared. |

The first session demonstrates availability and an observed read in that
session. Absence of a read in another event stream does not independently
prove that the skill was discovered in that session or expose the model's
selection decision. The tab prompt is a candidate routing gap worth further
reproduction, not proof of a defective description or a quantified failure
rate. The answer's technical quality was not independently evaluated, and no
site build or rendered review was requested as part of this selection test.
All four sessions reported an unavailable configured local MCP endpoint; its
bearing on selection is unknown. One trial per prompt, one host and the current
configuration cannot establish cross-agent behaviour or reliability. No
runtime instruction, installation, publication, or release status changed.

The four prompts were repeated the same day after the `SKILL.md` description
was rewritten to name site and blog site-maintenance requests; the installed
payload carried the new description at SHA-256
`44fe9499ef8058e00b7ac9c173731efb7aee025ad7ab8f4cec9296f3a1bbae6e`.
Both out-of-scope prompts completed with no skill read. Both in-scope prompts,
including the tab-validation prompt that produced no read in the first round,
issued reads of the installed `zensical/SKILL.md` before their turns ended.
The two positive turns then terminated on the configured model's usage limit
before their final answers, so the re-run observes selection, not completion.
One trial per prompt, under the same host, configuration, and unavailable-MCP
limits as above.

## Skills CLI source-discovery recheck (2026-11-12)

Skills CLI `1.8.1` ran
`npx --yes skills add CodeSigils/zensical-skill --skill zensical --agent codex --list`.
It resolved the public repository and found one `zensical` skill. This verifies
current source discovery only: list mode did not write a project installation,
prove the current payload tree, or establish host reload behavior.

## Zensical 0.1.1 migration and the upgrade-gap field test (2026-11-12)

The Code Sigils blog moved from Zensical 0.0.65 to 0.1.1, nine stable
releases and one pre-`1.0` minor boundary away. The documented route held:
release notes and the upgrade guide first, then
`uv lock --upgrade-package zensical==0.1.1` and `uv sync`. The build passed
clean. The sitemap URL set and feed entries were identical, code-block
rendering was unchanged, and page HTML differed only in vendor asset hashes,
generator metadata, and upgraded markup (HTML-escaped meta quotes, an
`aria-hidden` navigation overlay). The explicit `[project.markdown_extensions]`
table was reconciled against the 0.1.1 default table: identical keys, with
the deliberate `anchor_linenums = false` difference kept.

The field test exposed two payload gaps. The upgrade row in
`references/source-registry.md` still described the project as pre-0.1.0, and
no reference described the migration procedure, so the extension-table trap
lived only in the target site's configuration comment. Both are now fixed:
the registry row records the 0.1.1 state and `references/migration.md`
carries the bounded checklist. The scenario environment was raised from
0.0.65 to 0.1.1 in the same change.

## Cross-project coordination moved out of repository instructions (2026-11-12)

The Digital Basement umbrella alignment procedure was removed from the
committed repository instructions and is now owned by the maintainer's local
fleet guide outside this repository. The rule named a local workspace path and
session notes that an outside maintainer cannot use, so it read as broken
guidance on a public repository. The redundant roadmap directive and the
reading-matrix row were removed with it. The editorial-versus-presentation
boundary remains in [vision.md](../vision.md) and the `Change boundaries`
section of [AGENTS.md](../../AGENTS.md). The 2026-09-11 field note earlier in
this record remains the historical account of the original reconciliation.

## Umbrella references detached from roadmap and vision (2026-11-12)

Dependency direction is now explicit: each repository owns its instructions
and gates, and the Digital Basement umbrella only consumes repository records.
The roadmap's current-status evidence now cites only the in-repo field record,
which already contains the audit and field-validation entries. The vision no
longer names the umbrella as an audience or as the owner of blog editorial
conventions; the editorial-versus-presentation fence remains, stated without a
cross-project dependency. The umbrella itself is under evaluation and may be
dropped, so repository documents must not depend on it.

## Local paths removed from tracked files (2026-11-12)

A tracked-file audit found machine-specific paths left by earlier local work
and removed them. Dated entries and reports now describe the Code Sigils blog
checkout, the Digital Basement umbrella workspace, the `antislop` checkout,
and the `py-review-skill` repository without naming a filesystem location.
The two operational validator commands in [README.md](../../README.md) and
[release-checklist.md](../release-checklist.md) used an absolute path into the
maintainer's Codex installation and now resolve through
`${CODEX_HOME:-$HOME/.codex}`, so a reader can run them unedited. Only path
identifiers changed in the dated records: their findings, evidence, and
outcomes are untouched, and the append-only rule still forbids retro-editing
evidence. A local path is unusable guidance on a public repository and
exposes the maintainer's directory layout, which is not part of the project's
evidence. Standard temporary locations such as `/tmp` were left alone because
they are portable and do not identify a person's machine.

## A worked example across notes, prose and screenshots (2026-12-29)

The first [Markdown article](https://github.com/CodeSigils/CodeSigils.github.io/pull/16)
kept the author's experience but lost much of the source tutorial's practical
value. The [guide revision](https://github.com/CodeSigils/CodeSigils.github.io/pull/17)
restored the key tables and a practice document. Running the example showed
why its starting state matters. Editing the command in the note adds another
match to the later search. The text explains both outcomes.

The [illustrated revision](https://github.com/CodeSigils/CodeSigils.github.io/pull/18)
used the original practice document. The search went from four matches to
three to one. The clean build contained five linked stills and two linked
animations. Decoding each animation confirmed seven two-second frames and
one play. All seven deployed assets matched the built files byte for byte.
This verified file delivery. Browser playback and narrow-screen legibility
were not tested.

The existing [form-fit check](../../zensical/references/article-review.md#form-fit-check)
and [media review](../../zensical/references/media.md#screenshots-and-animated-walkthroughs)
now cover these decisions. This case does not establish a general requirement
for tables or demonstrations in field notes.
