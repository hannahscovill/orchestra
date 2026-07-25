## ADDED Requirements

### Requirement: Manifest-driven fetch of each repo's public docs
The system SHALL maintain a manifest of component repos (name, default branch, nav label) and, at build time, fetch each listed repo's `docs/public/**` tree via the GitHub API to mount as a section of the central site's navigation. The system SHALL NOT scan the account for repos outside the manifest.

#### Scenario: New repo added to the manifest
- **WHEN** a maintainer adds a new entry to the manifest for a repo that has a `docs/public/` folder
- **AND** the site is next built
- **THEN** that repo's public docs appear as a new section in the site navigation

#### Scenario: Repo in manifest has no docs/public folder
- **WHEN** a manifest entry's repo has no `docs/public/` folder
- **THEN** the build completes without error and no section is rendered for that repo

### Requirement: Aggregated content stays isolated per repo section
The system SHALL namespace each fetched repo's pages under a distinct path/section (e.g. keyed by repo name) so that identically-named files from different repos do not collide.

#### Scenario: Two repos each have docs/public/index.md
- **WHEN** both `scorekeeper` and `wordles-with-friends-client-web` have a `docs/public/index.md`
- **THEN** both render as separate landing pages under their own repo section, with no path collision

### Requirement: Build fails on broken cross-repo links
The system SHALL check internal links within aggregated content at build time and fail the build if a link target does not resolve, rather than publishing a broken link.

#### Scenario: A repo removes a file another page links to
- **WHEN** a page links to a path within an aggregated repo's docs that no longer exists at build time
- **THEN** the build fails with an error identifying the broken link
