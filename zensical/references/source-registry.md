# Source registry

This is a compact runtime reference for current primary sources. Each row must
provide a source, review date or version, and a caveat that changes an agent's
decision. Keep it target-generic: do not add repository names, local paths,
commits, digests, page counts, or test results here. Put target-specific
observations and historical evidence in `docs/research/index.md` and the roadmap.

Consult this registry only at point of use, when a task depends on version-
sensitive Zensical behavior, a current primary source, or a generic external
claim. Recheck any row whose checked date/version, caveat, or upstream release
channel may affect the recommendation; treat external URLs as time-sensitive
evidence and do not cache snippets as current fact.

Update this registry when a primary-source route, version-sensitive fact, or
generic validation caveat changes—not merely because another site was tested.

| Topic | Primary source | Verified version/date | What to verify and caveat |
| --- | --- | --- | --- |
| Zensical documentation | [zensical.org/docs](https://zensical.org/docs/) | Checked 2026-10-07; the documentation site does not state one global release version | Configuration, Markdown extensions, navigation, and release behavior; use the target lockfile or installed version for version-sensitive syntax, then recheck the current docs. |
| Admonitions | [authoring/admonitions](https://zensical.org/docs/authoring/admonitions/) | Checked 2026-09-26 | Supported callout types, nesting, collapsible details, and configuration. GitHub-style `> [!NOTE]` callouts are also accepted since 0.0.62. Confirm against the target version. |
| Content tabs | [authoring/content-tabs](https://zensical.org/docs/authoring/content-tabs/) | Checked 2026-09-26 | Tab syntax, nested content, anchors, and linked tabs; labels link by title rather than position, and matching labels link across the whole site rather than one page. |
| Code-block line anchors | [authoring/code-blocks](https://zensical.org/docs/authoring/code-blocks/) | Checked 2026-09-11; version-sensitive | The upstream example enables `pymdownx.highlight.anchor_linenums`. Inspect rendered target output before keeping or disabling it; replacing the extension table requires preserving all required defaults. |
| Images, captions, formats, and performance | [authoring/images](https://zensical.org/docs/authoring/images/), [MDN `<img>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img), [MDN responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images), and [MDN image formats](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types) | Checked 2026-09-12 | Alignment, captions, lazy loading, intrinsic dimensions, fetch priority, responsive variants, SVG/WebP/AVIF/PNG/JPEG decisions, and image-path behavior; verify enabled extensions, target browser support, the target's optimization pipeline, and rendered output. |
| Image lightbox | [setup/extensions/glightbox](https://zensical.org/docs/setup/extensions/glightbox/) | Checked 2026-09-09 | Optional GLightbox extension, galleries, captions, exclusions, and themed images; do not infer gallery behavior from a build alone. |
| Customization and templates | [customization](https://zensical.org/docs/customization/) | Checked 2026-09-09; version-sensitive | Additional CSS/JavaScript, `custom_dir`, MiniJinja templates, focused block overrides, and custom page templates; compare against the installed release before editing. |
| Front matter and landing pages | [authoring/frontmatter](https://zensical.org/docs/authoring/frontmatter/) | Checked 2026-09-09; version-sensitive | Page-selected templates, metadata, hidden elements, and homepage conventions; inspect the site's actual landing-page source. |
| Colors and responsive palette | [setup/colors](https://zensical.org/docs/setup/colors/) | Checked 2026-09-09 | Palette variables and light/dark schemes; rendered contrast and narrow viewport behavior still require inspection. |
| Accessibility baseline | [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [W3C Images](https://www.w3.org/WAI/tutorials/images/), and [W3C Audio/Video](https://www.w3.org/WAI/media/av/) | Checked 2026-09-09 | Text alternatives, accessible names, captions, transcripts, keyboard and visual checks; this is a review baseline, not a Zensical compliance guarantee. |
| New-tab link security and privacy | [MDN `noopener`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/noopener) and [MDN `rel`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel) | Checked 2026-09-11 | Modern `target="_blank"` has implicit `noopener` behavior. Explicit `noopener` can remain a project convention; `noreferrer` also removes the HTTP referrer, so use it only for an intentional privacy/attribution policy. |
| Sensitive-material response | [GitHub secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) and [sensitive-data removal](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) | Checked 2026-09-09 | A bounded tracked-file preflight can flag candidates but cannot prove absence. For a real exposure, rotate or revoke first; history rewriting requires explicit authorization and coordination. |
| Markdown compatibility | [authoring/markdown](https://zensical.org/docs/authoring/markdown/) | Checked 2026-09-09 | Python-Markdown compatibility and four-space indentation requirements; do not assume another Markdown renderer behaves the same way. |
| Navigation | [setup/navigation](https://zensical.org/docs/setup/navigation/) | Checked 2026-09-09 | Implicit folder navigation versus explicit configuration and navigation features. |
| Language selection | [setup/language](https://zensical.org/docs/setup/language/) | Checked 2026-09-13 | A generated project has one canonical document language. Alternate-language links may point at other paths, domains, or subdomains and carry `hreflang`; verify each deployment's base path and build arrangement. This is not Zola-style translated-content routing. |
| Sitemaps and canonical URLs | [setup/navigation](https://zensical.org/docs/setup/navigation/) and [create-your-site](https://zensical.org/docs/create-your-site/) | Checked 2026-09-13 | Navigation features such as instant navigation rely on a configured `site_url` and generated `sitemap.xml`. Inspect generated URLs and sitemap entries during an explicit release review; neither proves hosting, DNS, indexing, nor deployment. |
| Feeds / RSS | [MkDocs plugin compatibility](https://zensical.org/docs/compatibility/mkdocs/plugins/) | Checked 2026-10-07 | Supported natively since 0.0.65 as the `rss` plugin, producing RSS 2.0 and JSON Feed. It is opt-in, so a site with no plugin table generates no feed, and no discovery link is emitted, so a theme override is required for readers to find it. Zensical ignores `cache_dir` and `use_material_social_cards`. There is no dedicated upstream feeds guide; verify accepted settings against the installed version, because unknown settings are rejected. |
| Zensical project | [zensical.org](https://zensical.org/) | Checked 2026-09-10; describes an open-source technical-writing system built by the creators of Material for MkDocs | Current project identity and supported installation paths; obtain commands and versions from current documentation and the target lockfile rather than cached examples. |
| Release channel and upgrade boundary | [upgrade guide](https://zensical.org/docs/upgrade/), [upcoming changes](https://zensical.org/upcoming-changes/), [GitHub releases](https://github.com/zensical/zensical/releases), and [PyPI package metadata](https://pypi.org/pypi/zensical/json) | Checked 2026-12-14; latest stable PyPI/GitHub release observed: `0.1.6` (2026-12-08). `0.1.0` shipped 2026-11-05 and the project remains on the pre-`1.0` line. | Confirm the target/latest stable version from primary package/release sources before bumping: PyPI metadata JSON (`https://pypi.org/pypi/zensical/json`) or `uv pip index versions zensical`, plus GitHub releases/changelog and the upgrade guide. The pre-`1.0` channel means syntax and defaults may change without a deprecation cycle. Recheck these sources before recommending an upgrade, and treat behavior verified on an earlier release as needing revalidation rather than as current. Use [the migration checklist](migration.md) for the procedure. |
| Project configuration | Repository's declared config and lockfile | Per target repository | Installed version, commands, output path, and local conventions; local evidence wins over generic examples. |
| Deployment | Repository workflow and hosting documentation | Per target repository | Trigger paths, build command, artifact, and deployment boundary; a local build does not prove deployment. |
| Site search / Disco | [setup/search](https://zensical.org/docs/setup/search/) and [Zensical roadmap](https://zensical.org/about/roadmap/) | Checked 2026-09-26 | Native client-side search is enabled by default and supports offline use; inspect `search.exclude` and search features before recommending a third-party service. The engine is evolving and its interface is currently English-only even though multilingual search is supported. |
| Analytics and privacy | [site analytics](https://zensical.org/docs/setup/analytics/) and [data privacy](https://zensical.org/docs/setup/data-privacy/) | Checked 2026-09-11 | Zensical supports GA4 and consent controls, but describes analytics as under overhaul. Do not add tracking without a stated measurement need, authorization, and an appropriate privacy review. |
| Search discoverability | [Google developer SEO guide](https://developers.google.com/search/docs/fundamentals/get-started-developers) and [sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) | Checked 2026-09-11 | Descriptive HTML, titles, metadata, links, canonical URLs, and sitemaps support discovery. A sitemap helps crawling but does not guarantee indexing or ranking; this is opt-in advice, not an SEO workflow. |

When network access is unavailable, distinguish repository evidence from memory
and do not present an unverified command as current. Record the review date in a
project's release or verification notes when the detail is volatile.

## Research order

For a live task, inspect the target repository first. For Zensical syntax,
configuration, theme, navigation, Markdown, or CLI behavior, check the current
official Zensical documentation and source registry before broad web search.
Use standards bodies and primary provider documentation for accessibility,
media, privacy, or embed claims, and use community material only for clearly
labelled observations or alternatives. Cached posts and search snippets are
leads, not evidence.
