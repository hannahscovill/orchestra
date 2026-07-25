## Why

The current GitHub Pages setup (`docs/index.md` + Jekyll `minima` theme) is static markdown with a hand-maintained repo table. We want the repo table to grow/shrink automatically with the [wordles-with-friends GitHub Stars list](https://github.com/stars/hannahscovill/lists/wordles-with-friends), and we want each component repo (`scorekeeper`, `wordles-with-friends-client-web`, `-android`, `-ios`) to publish its own `docs/` content into sections of this central site automatically, without hand-copying files. Plain Jekyll can't do either of these — we need a build step that can fetch from the GitHub API and mix React/interactive components into markdown.

## What Changes

- Replace the Jekyll zero-config `/docs` GitHub Pages setup with an **Astro + Starlight** static site, built and deployed via a GitHub Actions workflow (**BREAKING**: GitHub Pages source changes from "Deploy from a branch (`/docs`)" to "GitHub Actions").
- Add a build-time data loader that queries the GitHub API for the `wordles-with-friends` starred-repos list and renders it as a repo table component — no manual editing when repos are added/removed from the list.
- Define and document a `docs/public/` vs `docs/internal/` folder convention that every component repo adopts, so each repo controls what's publishable without extra config.
- Add a build-time loader that fetches `docs/public/**` from each component repo (via the GitHub API/raw content) and mounts it as a section of the central Starlight site, keyed off a small per-repo manifest.
- Add API reference generation: OpenAPI-driven reference pages for `scorekeeper` (backend), and TypeDoc-driven reference pages for TypeScript-based clients, both rendered inside Starlight. Native-platform API docs (Android/Dokka, iOS/DocC) are linked out to rather than re-hosted, since Starlight can't regenerate those toolchains' output.

## Capabilities

### New Capabilities
- `docs-site-scaffold`: Astro + Starlight project structure, config, and GitHub Actions build/deploy workflow replacing the Jekyll `/docs` setup.
- `stars-list-repo-table`: build-time GitHub API loader + component that renders the component-repo table from the Stars list, replacing the hardcoded README/docs table.
- `cross-repo-docs-convention`: the `docs/public/` vs `docs/internal/` (or absent) folder convention, frontmatter requirements, and per-repo manifest that component repos must follow for their docs to be picked up.
- `cross-repo-docs-aggregation`: build-time loader that discovers and fetches `docs/public/**` from each component repo listed in the manifest and mounts it into the Starlight sidebar under a per-repo section.
- `api-reference-docs`: OpenAPI reference generation for scorekeeper and TypeDoc reference generation for TS clients, surfaced as Starlight pages; documented linking pattern for Dokka/DocC output from the native clients.

### Modified Capabilities
(none — no existing specs in this repo yet)

## Impact

- Affected: this repo's `docs/` (replaced with an Astro project), GitHub Pages source setting, README repo table (becomes generated or removed in favor of the site).
- New dependency: GitHub Actions workflow with a `GITHUB_TOKEN`/PAT for Stars-list + cross-repo API calls at build time.
- Affects the 4 component repos: each needs a `docs/public/` (and optionally `docs/internal/`) folder and a manifest entry in this repo, but no changes to their own build/deploy process.
