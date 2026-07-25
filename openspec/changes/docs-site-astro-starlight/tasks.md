## 1. Scaffold Astro + Starlight (docs-site-scaffold)

- [ ] 1.1 Scaffold a new Astro project with the Starlight integration (e.g. under `site/`), alongside the existing `docs/` Jekyll files
- [ ] 1.2 Configure Starlight (title, social links, nav base) and confirm `astro build` produces working local output
- [ ] 1.3 Add a GitHub Actions workflow that builds the Astro site and deploys via `actions/deploy-pages`, triggered by `workflow_dispatch` and `schedule`
- [ ] 1.4 Run the workflow manually and verify it publishes successfully to a preview/test before touching Pages settings
- [ ] 1.5 Switch the repo's Settings → Pages source from "Deploy from a branch (`/docs`)" to "GitHub Actions"
- [ ] 1.6 Remove the old `docs/_config.yml` and `docs/index.md` Jekyll files; update README's docs link if the URL path changes

## 2. Stars-list repo table (stars-list-repo-table)

- [ ] 2.1 Add a build-time Content Collection loader that calls the GitHub API for the `hannahscovill/lists/wordles-with-friends` Stars list
- [ ] 2.2 Build a table component that renders one row per repo returned by the loader
- [ ] 2.3 Make the build fail (not silently degrade) if the Stars-list API call errors or is rate-limited
- [ ] 2.4 Wire the repo manifest (see 3.x) as an optional label/description override source for table rows
- [ ] 2.5 Replace the hardcoded repo table in the site's home page (and optionally the root README) with this component/its generated output

## 3. Cross-repo docs convention (cross-repo-docs-convention)

- [ ] 3.1 Write up the `docs/public/` (public) vs rest-of-`docs/` (private) convention as a short doc for component-repo maintainers, including required `title` frontmatter and optional `sidebar.label`/`sidebar.order`
- [ ] 3.2 Add the per-repo manifest file (e.g. `site/src/data/repos.yaml`) with an entry per component repo (name, default branch, nav label)
- [ ] 3.3 Add a `docs/public/index.md` to at least one component repo as a reference example for the convention

## 4. Cross-repo docs aggregation (cross-repo-docs-aggregation)

- [ ] 4.1 Add a build-time loader that, for each manifest entry, fetches the `docs/public/**` tree via the GitHub API and skips repos with no such folder
- [ ] 4.2 Mount each repo's fetched docs as a distinctly-namespaced section in the Starlight sidebar (keyed by repo name) so filenames can't collide across repos
- [ ] 4.3 Fail the build if a required frontmatter field (`title`) is missing on an aggregated page
- [ ] 4.4 Enable Starlight's build-time link checking so broken internal/cross-repo links fail the build
- [ ] 4.5 Confirm end-to-end: adding `docs/public/` content in a component repo shows up in the central site after the next scheduled/triggered build

## 5. API reference docs (api-reference-docs)

- [ ] 5.1 Add `starlight-openapi` and point it at the scorekeeper OpenAPI spec; fail the build if the spec is unreachable/invalid
- [ ] 5.2 Add `starlight-typedoc` (+ `typedoc-plugin-markdown`) for the web client's public TS exports
- [ ] 5.3 Add a manifest field for an optional external "API docs" link per repo, for Android/iOS (Dokka/DocC), and render it when present, omit when absent
- [ ] 5.4 Verify generated API reference pages appear under the correct repo section alongside that repo's hand-written docs

## 6. Open questions to resolve before/while implementing

- [ ] 6.1 Confirm none of the 4 component repos are private (or determine the token scope needed if they are)
- [ ] 6.2 Decide whether to add `repository_dispatch`-based rebuild triggers from component repos, or keep the scheduled rebuild as the only trigger for v1
- [ ] 6.3 Determine whether Android/iOS API docs are published anywhere yet to link to, or leave that field empty for now
