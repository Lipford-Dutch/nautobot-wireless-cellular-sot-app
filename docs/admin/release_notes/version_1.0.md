
## [v1.0.1 (2026-12-30)](https://github.com/Lipford-Dutch/nautobot-wireless-cellular-sot-app/releases/tag/v1.0.1)

### Security

- [#dependency_refresh](https://github.com/Lipford-Dutch/nautobot-wireless-cellular-sot-app/issues/dependency_refresh) - Regenerated `poetry.lock` against current upstream indices, picking up Nautobot 3.2.8 (fixes GHSA-gpjq-54xp-rrj5 stored XSS and GHSA-hjmc-4p4r-6fhx Import Objects permission bypass) and Django 5.2.20 (fixes GHSA-c7wh-8726-4mmj, a critical SQL injection in range and percent-sign lookups). Also refreshes multidict, aiohttp, oauthlib, graphql-core, certifi, pillow, gitpython, urllib3, pyjwt, djangorestframework, mkdocs-material, and other transitive runtime/dev dependencies to their latest compatible releases, consolidating the open Dependabot queue.

### Added

- [#cellular_sot](https://github.com/Lipford-Dutch/nautobot-wireless-cellular-sot-app/issues/cellular_sot) - Added the initial Cellular SoT app package with models, dashboard, API endpoints, GraphQL types, Device detail integration, SSoT scaffolding, tests, documentation, and a standalone marketing page.

### Changed

- [#alpha_marketing](https://github.com/Lipford-Dutch/nautobot-wireless-cellular-sot-app/issues/alpha_marketing) - Updated the README, handoff notes, documentation overview, and standalone product page with current repository positioning, discussion links, screenshot previews, and corrected plugin configuration examples.

# Production v1.0 Release Notes

## [v1.0.0] - 2026-08-29

Production v1.0.0 promotes the Cellular source of truth to stable operation on
Nautobot 3.

### Added

- Added complete UI coverage for operational snapshots and global search for
  all four Cellular models.
- Added database-backed runtime configuration, snapshot hash validation,
  Cellular home-page content, contextual banners, reusable Jinja filters, and
  bounded-cardinality Prometheus app metrics.
- Added a registered reconciliation Job and core Device filter and table
  extensions.
- Added release checksums, wheel import validation, and GitHub artifact
  provenance attestations.

### Changed

- Renamed the primary navigation from **Wireless Infrastructure** to
  **Cellular**.
- Updated GraphQL types and Nautobot integration paths for Nautobot 3.2.
- Refreshed the production dependency lock to Nautobot 3.2.3 and current
  security-fixed runtime packages.
- Promoted the package version and documentation from `v0.1.0` to stable
  `v1.0.0`.

### Validation

- Passed 61 combined application tests from the exact production wheels.
- Passed Nautobot system, migration, dependency, service, HTTPS, UI, API,
  Celery, rollback, and backup checks on the production Hostinger deployment.
