## ADDED Requirements

### Requirement: Backend OpenAPI reference is rendered in the central site
The system SHALL generate API reference pages for the `scorekeeper` backend from its OpenAPI spec and render them as part of the central Starlight site.

#### Scenario: OpenAPI spec is available at build time
- **WHEN** the scorekeeper OpenAPI spec is fetched during the site build
- **THEN** the site renders reference pages (endpoints, schemas) generated from that spec

#### Scenario: OpenAPI spec is unreachable or invalid
- **WHEN** the spec cannot be fetched or fails to parse
- **THEN** the build fails rather than publishing a stale or empty API reference section

### Requirement: TypeScript client reference is rendered in the central site
The system SHALL generate API reference pages for TypeScript-based client code (e.g. the web client's public types/exports) using a TypeDoc-based pipeline and render them within the central Starlight site.

#### Scenario: TS client has documented public exports
- **WHEN** the web client repo's public exports include JSDoc/TSDoc comments
- **THEN** the generated reference pages include that documentation text, not just bare signatures

### Requirement: Native-platform API docs are linked, not regenerated
The system SHALL NOT attempt to regenerate Android (Dokka) or iOS (DocC) API documentation inside Starlight. Instead, the central site SHALL provide a link to wherever each native client's generated docs are hosted, if anywhere.

#### Scenario: Native client has published API docs elsewhere
- **WHEN** the Android or iOS client publishes its own Dokka/DocC output to some hosted location
- **THEN** the central site links to that location from the repo's section rather than embedding or re-rendering it

#### Scenario: Native client has no published API docs yet
- **WHEN** a native client repo has no hosted API docs
- **THEN** the central site's section for that repo simply omits the API reference link, without erroring
