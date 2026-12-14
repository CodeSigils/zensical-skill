# Version migration

Use this workflow when a site or the scenario environment moves to a newer
Zensical release. A clean build is necessary and not sufficient: configuration
defaults, rendering, links, and feeds can change between releases.

Start with the [shared target-first method](../SKILL.md#shared-target-first-method).
This reference adds migration-specific observations after that method.

## Checklist

1. Confirm the target version before changing files (primary sources only; do
   not guess from memory).

   **Version check (primary sources):**
   - PyPI metadata (latest stable/version metadata): `https://pypi.org/pypi/zensical/json`
   - Local/index check (when `uv` is available): `uv pip index versions zensical`
   - Release notes/changelog: `https://github.com/zensical/zensical/releases`
   - Upgrade procedure: `https://zensical.org/docs/upgrade/`

   Use the PyPI metadata or `uv pip index versions` result to pick the latest
   stable version, then read the matching GitHub release notes and the upgrade
   guide. Do not pick a yanked or pre-release version unless the task
   explicitly calls for it. Note any Python floor change, removed or renamed
   settings, changed defaults, and new plugins.
2. Check the release channel. A pre-`1.0` step such as `0.0.x` to `0.1.x`
   crosses a minor boundary and may carry breaking changes. Treat behavior
   verified on an earlier release as needing revalidation, not as current.
3. Bump the pin and refresh the lockfile. In a uv project:
   `uv lock --upgrade-package zensical==<version>`, then `uv sync` (or
   `uv sync --locked` after the lockfile is updated), then confirm with
   `uv pip show zensical`. If CI uses `uv sync --locked`, the lockfile update
   must be part of the same change. Bump `tests/scenario-env` in the same
   change when the skill repository is in scope.
4. Reconcile an explicit `[project.markdown_extensions]` table against the new
   release's defaults. An explicit table **replaces** the upstream default
   table rather than extending it, so compare every configured key and record
   each deliberate difference. A missing extension here removes a feature
   without failing the build. Update any local "verified against ..." note next
   to the table when you recheck it. If you need a quick local comparison,
   inspect the installed package's default extension table for that exact
   version (for example `zensical.config.DEFAULT_MARKDOWN_EXTENSIONS`) and
   treat it as version-sensitive implementation detail, not a stable API.
5. Review plugins and configuration for deprecated or renamed keys, changed
   URL handling, and new plugin defaults.
6. Run `zensical build --clean`, then compare rendered output with the
   previous build: the sitemap URL set, feed entries aside from timestamps,
   code-block rendering, and one representative page per content type. Ignore
   vendor asset hashes and generator metadata. If no prior build artifact
   exists (for example `site/` is gitignored and cleaned), save or rebuild a
   before/after baseline when feasible, or at minimum compare key outputs
   (page count, sitemap/feed presence, representative rendered pages).
7. Record the result. Note the verified version and date beside the
   configuration or in the site's maintenance record, and recheck the
   release-channel row in [source-registry](source-registry.md) at point of use
   before treating pre-upgrade behavior as current. If the release-channel
   source cannot be verified, report that uncertainty explicitly.

## Notes

- Prefer the official upgrade guide and release notes over community migration
  posts, and cite the version a claim was checked against.
- Keep the pin, the lockfile, and the configuration reconciliation in one
  changeset so they cannot drift apart.
- When a release enters an announced beta period, say so when recommending it.

---

Reviewed 2026-12-14 against Zensical 0.1.6 (field upgrade of Code Sigils blog
0.1.1 to 0.1.6; release notes checked for 0.1.2-0.1.6). Re-check the matching
row in [source-registry](source-registry.md).
