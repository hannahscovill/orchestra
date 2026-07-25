## ADDED Requirements

### Requirement: Repo table is sourced from the GitHub Stars list at build time
The system SHALL render the component-repo table on the site's home page from the live membership of the `hannahscovill/lists/wordles-with-friends` GitHub Stars list, fetched via the GitHub API during the site build, instead of a hardcoded markdown table.

#### Scenario: Repo added to the Stars list
- **WHEN** a repo is added to the `wordles-with-friends` Stars list
- **AND** the site is next built
- **THEN** the new repo appears as a row in the rendered table without any code or content change in this repo

#### Scenario: Repo removed from the Stars list
- **WHEN** a repo is removed from the `wordles-with-friends` Stars list
- **AND** the site is next built
- **THEN** that repo's row no longer appears in the rendered table

#### Scenario: Stars list is unreachable at build time
- **WHEN** the GitHub API request for the Stars list fails or is rate-limited during build
- **THEN** the build fails loudly (does not silently publish an empty or stale table as if it were current)

### Requirement: Table rows may be annotated via the repo manifest
The system SHALL allow the per-repo manifest (used by `cross-repo-docs-aggregation`) to supply a display label/description override for a repo's row, without controlling which repos appear — membership always comes from the Stars list.

#### Scenario: Manifest supplies a friendlier label
- **WHEN** a repo listed in the Stars list also has an entry in the manifest with a `label` or `description`
- **THEN** the rendered table row uses that label/description instead of the raw repo name
