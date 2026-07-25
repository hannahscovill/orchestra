## Context

`orchestra` is the orchestration hub for 4 component repos (`scorekeeper`, `wordles-with-friends-client-web`, `-android`, `-ios`). It currently publishes a bare Jekyll site from `/docs` on `main` (zero build step). We're replacing it with Astro + Starlight so we can (a) render a repo table driven by the live GitHub Stars list instead of a hardcoded markdown table, and (b) pull each component repo's own docs into sections of this central site automatically. Both require a build step that talks to the GitHub API, so Jekyll's zero-config model no longer fits.

## Goals / Non-Goals

**Goals:**
- Central site auto-reflects the current Stars-list membership with no manual edits here.
- Each component repo controls what it publishes via a folder convention, without needing to touch its own build/deploy pipeline.
- Central site can host generated API reference docs (OpenAPI for the backend, TypeDoc for TS clients).
- Keep authoring low-friction: adding a doc page in a component repo is "write a markdown file in the right folder," not "update two repos."

**Non-Goals:**
- Versioned/multi-version docs (v1 always builds from each repo's default branch).
- Regenerating Android (Dokka) or iOS (DocC) API docs inside Starlight — those toolchains produce their own static output; v1 only links out to wherever that's hosted (or leaves this as a per-repo follow-up).
- Real-time sync — updates land on the next orchestra site build (see Decisions: build triggers), not instantly on every commit to a component repo.

## Decisions

### 1. Folder convention: `docs/public/` vs everything else (most important decision)

Each component repo (and this repo) uses:
- `docs/public/**` — anything here is fair game for the aggregator to mirror into the central site. Every file needs Starlight-style frontmatter (`title:` required; `sidebar: { label, order }` optional).
- `docs/public/index.md` — becomes that repo's landing page in its central-site section.
- Anything else under `docs/` (e.g. `docs/internal/`, `docs/adr/`, or just files outside `public/`) — never touched by the aggregator. This is where engineering notes, ADRs, runbooks, and WIP docs live.
- A repo with no `docs/public/` folder is simply skipped (not an error) — new repos don't need day-one setup.

**Why folder-based instead of frontmatter opt-in (e.g. `publish: true`):** it's self-documenting when browsing the repo on GitHub (you can see at a glance what's public), it lets the aggregator do a single directory-tree fetch instead of downloading and parsing every file under `docs/` to decide what to skip, and it matches conventions already used by Starlight/Astro (folder = content collection). The cost is one extra layer of nesting (`docs/public/x.md` instead of `docs/x.md`), which is a fine trade for a clear boundary.

**Alternative considered — everything in `docs/` is public, private notes live elsewhere entirely:** rejected because it forces private engineering docs out of their natural home next to the public ones, and doesn't give a convention for "ignored by the site" within `docs/` itself, which is what was actually asked for.

### 2. Central manifest, not repo scanning

`orchestra` keeps a small manifest (e.g. `site/src/data/repos.yaml`) listing each component repo, its default branch, and nav label. The aggregation loader reads this manifest and fetches `docs/public/**` only for listed repos — it does not scan the user's GitHub account for repos. This keeps publishing explicit (adding a repo to the site is a one-line manifest edit) and doubles as the data source for the Stars-list table's metadata (label/description overrides), even though the table's *membership* still comes live from the Stars list API.

### 3. Fetch via GitHub API/raw content at build time, not git submodules

Content Collections use a custom loader that calls the GitHub Contents API (or raw.githubusercontent.com) for each manifest entry's `docs/public/` tree. Rejected git submodules/full clones — slower in CI, and submodules pin a commit instead of always tracking the default branch, which fights the "always latest" goal.

### 4. Build triggers: scheduled rebuild + optional push-based nudge

Because doc changes happen in the *component* repos, not in `orchestra`, a plain "build on push to this repo" GitHub Actions trigger would leave the site stale until something else touches `orchestra`. v1 uses a `schedule` trigger (e.g. every 6 hours) plus `workflow_dispatch` for manual rebuilds. A follow-up (noted in Open Questions) can have each component repo fire a `repository_dispatch` event to `orchestra` on merges that touch `docs/public/`, for near-immediate updates without waiting on the schedule.

### 5. API reference docs

- **scorekeeper (backend):** generate reference pages from its OpenAPI spec using the `starlight-openapi` plugin — needs the spec to be fetchable (checked into the repo or exposed at a stable URL).
- **TS clients (web):** use `starlight-typedoc` (+ `typedoc-plugin-markdown`) to generate API reference pages from exported types/JSDoc at build time.
- **Android/iOS:** Dokka and DocC remain each repo's own tool for now; the central site links to wherever their generated output is hosted rather than re-generating it. Bringing these fully in-site is a candidate follow-up change, not part of this one.

## Risks / Trade-offs

- **GitHub API rate limits** (60/hr unauthenticated) → build workflow uses `GITHUB_TOKEN`/a PAT for all Stars-list and cross-repo fetches; loader caches responses within a single build.
- **Stale content between builds** → mitigated by the scheduled rebuild (Decision 4); acceptable since this is docs, not user-facing app data.
- **Private component repos** (if any) need a token with `repo` scope rather than just `public_repo` → flagged in Open Questions, needs confirming per repo.
- **Broken cross-repo links** if a component repo renames/removes a `docs/public` file → Starlight's build-time link checking should be enabled so broken links fail the build loudly instead of silently 404ing in production.
- **GitHub Pages source change** (branch → GitHub Actions) is a manual repo-settings change, not something committed in git — must be called out explicitly during rollout so the switch isn't missed.

## Migration Plan

1. Scaffold Astro + Starlight (new capability `docs-site-scaffold`) alongside the existing `/docs` Jekyll files; don't delete Jekyll files until the Actions-based build is verified working.
2. Add the GitHub Actions build/deploy workflow; verify a manual `workflow_dispatch` run succeeds and publishes to a preview before touching the Pages source setting.
3. Switch the repo's GitHub Pages source from "Deploy from a branch (`/docs`)" to "GitHub Actions" (manual step in repo Settings → Pages), then remove the old Jekyll `docs/_config.yml`/`docs/index.md`.
4. Ship the Stars-list repo table (capability `stars-list-repo-table`) — self-contained, no dependency on component-repo changes.
5. Document and roll out the `docs/public/` convention (capability `cross-repo-docs-convention`) to each component repo, one at a time, starting with just an `index.md` so it appears in the aggregated nav.
6. Turn on the aggregation loader (capability `cross-repo-docs-aggregation`) once at least one component repo has a `docs/public/` folder to pull from.
7. Add API reference generation (capability `api-reference-docs`) for scorekeeper and the web client.

## Open Questions

- Are any of the 4 component repos private? Determines whether the build token needs `repo` scope vs `public_repo`.
- Do we want `repository_dispatch`-based near-immediate rebuilds from day one, or is the scheduled rebuild good enough initially?
- Where (if anywhere) do Android/iOS API docs already get published, so the central site has something concrete to link to?
