## ADDED Requirements

### Requirement: `docs/public/` marks content as publishable to the central site
Each component repo SHALL place any documentation intended for the central Astro/Starlight site under `docs/public/`. Content outside that folder (including elsewhere under `docs/`) SHALL be treated as private to the source repo and never fetched by the central site.

#### Scenario: File under docs/public is eligible for aggregation
- **WHEN** a component repo has a file at `docs/public/setup.md`
- **THEN** that file is eligible to be mirrored into the central site by `cross-repo-docs-aggregation`

#### Scenario: File outside docs/public is never published
- **WHEN** a component repo has a file at `docs/internal/architecture-notes.md` (or any path under `docs/` not inside `public/`)
- **THEN** that file is never fetched or rendered by the central site

### Requirement: Public docs require Starlight-compatible frontmatter
Every file under `docs/public/` SHALL include a `title` frontmatter field. Files MAY include `sidebar.label` and `sidebar.order` to control navigation placement.

#### Scenario: Missing required frontmatter
- **WHEN** a file under `docs/public/` lacks a `title` field
- **THEN** the aggregation build fails for that file rather than publishing an untitled page

### Requirement: `docs/public/index.md` is the repo's section landing page
The system SHALL treat `docs/public/index.md`, if present, as the landing page for that repo's section of the central site's navigation.

#### Scenario: Repo has no docs/public folder
- **WHEN** a component repo does not have a `docs/public/` folder at all
- **THEN** that repo is skipped by the aggregator (no build error, no empty section rendered)
