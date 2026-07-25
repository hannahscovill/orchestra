## ADDED Requirements

### Requirement: Astro + Starlight site replaces the Jekyll `/docs` setup
The system SHALL serve the project's GitHub Pages site from an Astro + Starlight static build instead of Jekyll's zero-config `/docs`-on-`main` rendering.

#### Scenario: Site builds from Astro source
- **WHEN** the Astro project under the site's source directory is built
- **THEN** the build produces a static site whose output is what GitHub Pages serves, with no dependency on Jekyll or `docs/_config.yml`

#### Scenario: Legacy Jekyll files removed after cutover
- **WHEN** the Actions-based build has been verified to publish successfully
- **THEN** the old `docs/_config.yml` and `docs/index.md` Jekyll files are removed from the repo

### Requirement: GitHub Actions builds and deploys the site
The system SHALL build and deploy the site via a GitHub Actions workflow rather than GitHub's automatic branch-based Pages build.

#### Scenario: Manual trigger
- **WHEN** a maintainer runs the workflow via `workflow_dispatch`
- **THEN** the site builds and deploys to GitHub Pages without requiring a push

#### Scenario: Scheduled rebuild
- **WHEN** the scheduled trigger fires (e.g. every 6 hours)
- **THEN** the workflow re-runs the build, picking up any upstream changes (Stars list membership, component-repo `docs/public/` content) since the last build

### Requirement: GitHub Pages source is set to GitHub Actions
The system SHALL be configured so GitHub Pages serves the artifact published by the Actions workflow, not a branch/folder.

#### Scenario: Repo settings reflect Actions-based deploy
- **WHEN** a maintainer opens the repo's Settings → Pages
- **THEN** the configured source is "GitHub Actions", not "Deploy from a branch"
