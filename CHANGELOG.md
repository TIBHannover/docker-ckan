# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/) and
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Entries before this file was introduced are not reconstructed here; see the
[GitHub releases](https://github.com/TIBHannover/docker-ckan/releases) and
git tags for the earlier history.

## [Unreleased]

## [3.6.8]

### Changed
- `ckanext-dataset-transfer`: 1.1.2 → 1.1.3
  - Added CKAN API support for publishing datasets directly to RADAR4Ing and the LUH Research Data Repository. 
  - Added external LUH API-token management with masked credential display.

## [3.6.7]

### Changed
-  `ckanext-dataset-transfer`: 1.1.1 → 1.1.2
  - Fixing consent validation and Continue navigation for RADAR and LUH publishing.

## [3.6.6]

### Changed

- `ckanext-dataset-transfer`: 1.0.5 → 1.1.1
  - Added a RADAR4Ing publication workflow alongside the existing LUH
    destination, including metadata review, consent and confirmation steps,
    RADAR DataCite XML generation, local schema validation, resource upload,
    remote validation, reconciliation, and duplicate-publication protection.
  - Added structured creator, contributor, affiliation, funding, licence, and
    related-identifier mapping, with ROR and ORCID validation.
  - Added destination-aware publication results so LUH and RADAR transfers can
    be distinguished without a database migration.
  - Added secure server-side RADAR authentication, sanitized API logging, and corrected RADAR dataset URLs.

- `ckanext-crc1153`: 1.0.16 → 1.0.17
  - Empty special-search requests are ignored instead of being submitted as
    searches.
- `ckanext-resource-custom-metadata`: 1.0.5 → 1.0.6
  - Unsupported Excel metadata headers are skipped safely instead of causing
    metadata processing to fail.

## [3.6.5]

### Changed

- `ckanext-dataset-transfer`: 1.0.4 → 1.0.5
  - Restored backward-compatible destination organisation detection for SFB1153 and SFB1368, supporting both production root paths (`/sfb1153/{{LANG}}`, `/sfb1368/{{LANG}}`) and legacy paths.
  - Explicit `ckanext.dataset_transfer.target_organization` configuration takes precedence over automatic detection.
  - Automatic detection is restricted to the original LUH repository. Custom destinations and TRR375 require an explicitly configured destination organisation.
  - Added regression tests for legacy and production root paths to prevent future compatibility regressions.

## [3.6.4]

### Changed

- `ckanext-dataset-transfer`: 1.0.2 → 1.0.4
  - Added CKAN 2.10/2.11 CSRF compatibility, configurable LUH targets, and safer duplicate and incomplete-transfer handling.
  - Fixed destination publication by omitting the source dataset ID, allowing the destination CKAN to generate its own ID.
  - **Configuration change:** Introduced `ckanext.dataset_transfer.target_organization` to explicitly select the destination organisation. In v1.0.4, this setting is mandatory and replaces the previous `ckan.root_path`-based detection.
  - Deployment configuration examples:
    - SFB1153: `CKANEXT__DATASET_TRANSFER__TARGET_ORGANIZATION=sfb_1153`
    - SFB1368: `CKANEXT__DATASET_TRANSFER__TARGET_ORGANIZATION=sfb_1368`
  - The destination API and public URLs remain configurable and default to the LUH repository.

## [3.6.3]

- `ckanext-crc1153`: 1.0.15 → 1.0.16
  - Fixed CKAN 2.11 `package_show` compatibility across the metadata, search,
    and DCAT workflows, preventing `Missing id` errors.
  - Added regression coverage for the Extra Metadata page and dataset update
    workflow.
- `ckanext-dcatapcrc`: 1.0.6 → 1.0.7
  - Fixed CKAN 2.11 `package_show` compatibility for dataset and resource
    synchronization while preserving the CKAN authorization context.
  - Fuseki update failures now identify whether DELETE or INSERT failed and
    how many requests completed, without logging credentials or RDF metadata.
- `ckanext-Semantic-Media-Wiki`: 3.3.3 → 3.3.4
  - Fixed CKAN 2.11 `package_show` compatibility in the Equipment, Sample,
    and Protocol workflows.
- `ckanext-Dataset-Reference`: 3.0.3 → 3.0.4
  - Fixed `Missing id` errors when viewing, adding, editing, or deleting
    dataset references on CKAN 2.11.
- `ckanext-sfb-search`: 1.0.1 → 1.0.2
  - Fixed CKAN 2.11 dataset lookups and authorization checks used by column,
    publication, sample, and resource-metadata search.
- `ckanext-data-comparison`: 1.1.0 → 1.1.1
  - Fixed CKAN 2.11 dataset lookups in comparison pages, generated resource
    links, and table titles.

## [3.6.2]

Security update of the CKAN base image and fixes for several extensions.
Please read the notes on `ckan-base` 2.11.7 before rolling out: HTML in
descriptions is now cleaned differently.

### Changed

- `ckan-base`: 2.11.6 → 2.11.7
  - Security update: closes several vulnerabilities in CKAN itself, among them
    SQL injection in the datastore, cross-site scripting in resource views,
    forgeable logins, and exposure of private dataset identifiers.
  - HTML in descriptions and Markdown is now cleaned with a stricter library.
    Unknown tags are removed instead of being shown as text, and the content
    of script and style tags is dropped.
  - Resource views that bring their own iframe can no longer be previewed in
    the resource view form.
  - Purging a dataset that has collaborators no longer fails.
- `ckanext-close-for-guests`: 1.1.8 → 1.1.9
  - Login is now enforced consistently on all pages, API calls, previews, and
    resource downloads.
- `ckanext-crc1153`: 1.0.14 → 1.0.15
  - The Material and Demonstrator dropdowns in the metadata form load again.
  - The Equipment step is shown before Samples again.
- `ckanext-multiuploader`: 2.2.0 → 2.2.1
  - Uploading resources works again for authorized dataset editors on CKAN
    2.11; unauthorized uploads are still rejected.
- `ckanext-Semantic-Media-Wiki`: 3.3.1 → 3.3.3
  - The equipment and metadata workflows for SFB1368 work again.
  - Equipment images for SFB1153 and SFB1368 are shown again. Protected wiki
    images are only delivered to authorized dataset editors.
- `ckanext_sfb_layout`: 1.1.1 → 1.1.5
  - The logout link is visible again on CKAN 2.11.
  - The page layout still loads correctly when guest login is enforced.
- `ckanext-sparql_interface`: 3.0.6 → 3.0.8
  - The SPARQL page loads its styles and scripts on CKAN 2.11 and shows the
    header layout correctly again.
- `nginx`: 1.31.7 → 1.31.8
  - Updated web server base image.

### Fixed

- Image build: extension requirements are now installed from the already
  cloned extension sources instead of being downloaded a second time from
  `raw.githubusercontent.com`. This avoids sporadic build failures with
  `501 Server Error: First fragment: Transfer-Encoding not supported`.

## [3.6.1]

New datasets are now public by default. Make sure this matches your
expectations before rolling out.

### Changed

- `ckanext-crc1153`: 1.0.13 → 1.0.14
  - New datasets are created as public by default instead of private.
  - Settings written with the old mixed-case key names keep working.
- `ckanext-multiuploader`: 2.1.0 → 2.2.0
  - Each uploaded resource or link can now have its own description. This
    is off by default; set `CKANEXT__MULTIUPLOADER__INDIVIDUAL_DESCRIPTIONS=true`
    to enable it. When enabled, a description is required for every
    resource and link.
- `ckanext-Semantic-Media-Wiki`: 3.2.2 → 3.3.1
  - Links to SMW pages use the correct MediaWiki address for SFB1368.
  - Pages that do not exist in the wiki are shown as plain text instead of
    broken links.
  - If the MediaWiki server is unavailable, CKAN pages still load.
  - Redirects in the wiki are followed, and linked pages are checked faster.
- `ckanext_sfb_layout`: 1.1.0 → 1.1.1
  - Group pages display correctly when a group has no image.
- `nginx`: 1.31.0 → 1.31.7
  - Updated web server base image.

## [3.6.0]

### Changed

- **Breaking:** two settings introduced in 3.5.0 are renamed, because every
  config key may be provided by one extension only. Update your `.env` (and
  any deployment that sets these variables) before rolling out this version:
  - `CKANEXT__MEDIAWIKI_CREDENTIALS_PATH` →
    `CKANEXT__SMW__MEDIAWIKI_CREDENTIALS_PATH` and
    `CKANEXT__CRC1153__MEDIAWIKI_CREDENTIALS_PATH` (both point to the same
    file)
  - `CKANEXT__APACHEJENA__ENDPOINT` → `CKANEXT__CRC1153__APACHEJENA__ENDPOINT`
    and `CKANEXT__DCATAPCRC__APACHEJENA__ENDPOINT`

  The old names are no longer read; the container only logs a warning for
  them.
- `ckanext-crc1153`: 1.0.10 → 1.0.13
  - The resource modal and the extra-metadata workflow work again on CKAN 2.11.
  - The MediaWiki credentials path and the Jena endpoint use settings named
    after the extension; the old mixed-case names still work and log a
    deprecation warning.
- `ckanext-dcatapcrc`: 1.0.3 → 1.0.6
  - Creating a dataset with resources no longer fails.
  - The resource modal and the extra-metadata workflow work again on CKAN 2.11.
  - The Jena endpoint has its own setting for this extension.
- `ckanext-Semantic-Media-Wiki`: 3.2.1 → 3.2.2
  - The MediaWiki credentials path has its own setting for this extension.
- `ckanext-organization-group`: 1.0.3 → 1.0.4
  - Fixed a CSRF token error.
- `ckanext-resource-custom-metadata`: 1.0.3 → 1.0.5
  - Fixed a CSRF token error.
  - Selecting a resource from the extra-metadata page works again on CKAN 2.11.
- `ckanext-downloadall`: 2.0.3 → 2.0.4
  - Datasets open again instead of failing on an invalid resource route.

## [3.5.0]

### Added

- CI check `ci-config-keys` that fails if an installed extension reads or
  declares a config key with upper-case characters, which cannot be set via
  `CKANEXT__*` variables. Known exceptions go into
  `ckan/tools/config-key-exceptions.txt`.
- CI check `ci-extension-config` that verifies every non-empty `CKANEXT__*`
  variable arrives in CKAN as a declared config key with the given value, so
  typos in variable names fail the build.
- Startup warning for `CKANEXT__*` variables that do not match a config key
  declared by an installed extension (usually a typo in the variable name,
  the variable then has no effect). It only warns and never blocks the start.
- `CKANEXT__SMW__MEDIAWIKI__API__PATH` and `CKANEXT__SMW__MEDIAWIKI__API__SCHEME`
  can now be set; before, they could not be set at all.

### Changed

- **Breaking:** the extension settings are now plain `CKANEXT__*` variables
  handled by `ckanext-envvars`; `04_configure_sfb1153.sh` no longer writes
  config keys. Rename the variables in your `.env`:
  - `CKAN_SMW_BASE_URL` → `CKANEXT__SMW__BASEURL`
  - `CKAN_SMW_API_ENDPOINT` → `CKANEXT__SMW__MEDIAWIKI__API__ENDPOINT`
  - `CKAN_SMW_CREDENTIALS_PATH` → `CKANEXT__MEDIAWIKI_CREDENTIALS_PATH`
  - `CKAN_APACHE_JENA_ENDPOINT` → `CKANEXT__APACHEJENA__ENDPOINT`

  `CKAN_SMW_USERNAME` and `CKAN_SMW_PASSWORD` are unchanged. The Jena endpoint
  is now applied whenever it is set, not only with `crc1153_dcat_profile`.
- `ckanext-Semantic-Media-Wiki`: 3.1.1 → 3.2.1
  - All settings can now be set through environment variables. Existing
    configuration files with the old names keep working and log a
    deprecation warning.
  - The misspelled setting name `ckanext.smw.mediaWiki.api.endpont` is
    corrected to `ckanext.smw.mediawiki.api.endpoint`; the old spelling still
    works.
- `ckanext-crc1153`: 1.0.6 → 1.0.10
  - Fixed a CSRF token error.
  - The resource modal and the extra-metadata workflow work again on CKAN 2.11.
  - The Apache Jena endpoint and the MediaWiki credentials path can now be set
    through environment variables.
- `ckanext-dcatapcrc`: 1.0.0 → 1.0.3
  - The plugin works when `ckan.plugins` is configured as a list.
  - The Apache Jena endpoint can now be set through an environment variable.

## [3.4.0]

### Added

- `ckanext-dcatapcrc` 1.0.0
  - New DCAT-AP profile for SFB1368 catalogue metadata, for CKAN 2.10 and
    2.11. It is registered as `crc_dcat_ap`, but has to be selected in
    `ckanext.dcat.rdf.profiles`.
- `ckanext-sparql_interface` 3.0.6
  - SPARQL interface for querying the catalogue data, linked from the
    header navigation.
- `ckanext-downloadall` 2.0.3
  - Datasets can be downloaded in one go; compatible with CKAN 2.10 and
    2.11.

### Changed

- `ckanext-crc1153`: 1.0.5 → 1.0.6
  - The masthead and account header now use the full page width again on
    CKAN 2.11.
- `ckanext_sfb_layout`: 1.0.5 → 1.1.0
  - Header navigation entry for the SPARQL interface.
  - System statistics are now part of the layout extension (plugin
    `system_stats`); `crc1153_system_stats` is still needed alongside it.
- `ckanext-user-manual`: 1.0.2 → 1.0.3
  - Header navigation entry for the SPARQL interface.
- `ckanext-Semantic-Media-Wiki`: 3.1.0 → 3.1.1
  - The MediaWiki API address (host, path, scheme) is now configurable,
    with the correct defaults for SFB1153 and SFB1368.
- `ckanext-data-comparison`: 1.0.2 → 1.1.0
- `ckanext-dataset-transfer`: 1.0.1 → 1.0.2
- `ckanext-resource-custom-metadata`: 1.0.2 → 1.0.3
  - These three extensions work on CKAN 2.11 again: their pages no longer
    fail to load scripts that were removed from CKAN.

### Upgrade notes

- `.env.example` now enables `dcat_crc`, `sparql_interface`, `downloadall`,
  `sfb_layout` and `system_stats`, plus `dataset_transfer`,
  `data_comparision` and `resource_custom_metadata`. Deployments with their
  own `CKAN__PLUGINS` value must add the plugins they want explicitly.
- Deployments that use the DCAT-AP CRC profile must add `crc_dcat_ap` to
  `ckanext.dcat.rdf.profiles`.
- The data-comparison plugin is registered as `data_comparision` (sic).

## [3.3.0]

### Added

- `ckanext_sfb_layout` 1.0.5
  - Added the SFB1368-specific site layout. Version 1.0.5 fixes the page
    assets that failed to load in 1.0.4.

### Changed

- `ckanext-crc1153`: 1.0.3 → 1.0.5
  - Includes the latest SFB1153 CSS and page layout fixes.
- `ckanext-Semantic-Media-Wiki`: 3.0.2 → 3.1.0
  - Fixed the Equipment, Sample and Protocol dialogs: they now open and
    submit correctly on CKAN 2.11.
  - Fixed database setup for the machine link feature, so it now installs
    and upgrades cleanly, including on existing installations.
  - Configuration options are now declared properly, so CKAN no longer
    warns about unknown settings.

### Tested

- Successfully tested the updated CKAN image and plugin configuration with
  the SFB1368 deployment. The integration, including the SFB1368 layout,
  worked as expected.

## [3.2.0]

### Added

- New `ckan/docker-entrypoint.d/04_configure_sfb1153.sh` writes the
  mixed-case legacy settings of the SFB1153 extensions into the CKAN
  config, since `ckanext-envvars` would lowercase them. It only acts when
  the corresponding plugin is enabled in `CKAN__PLUGINS`, so other flavours
  are unaffected:
  - With `machine_link`, `sample_link` or `protocol_link` enabled it sets
    `ckanext.smw.baseUrl` and `ckanext.smw.mediaWiki.api.endpont` from
    `CKAN_SMW_BASE_URL` and `CKAN_SMW_API_ENDPOINT`, and aborts the start
    if either is empty. There are no site-specific defaults in the image.
  - If `CKAN_SMW_USERNAME` and `CKAN_SMW_PASSWORD` are set, it writes them
    to the file at `CKAN_SMW_CREDENTIALS_PATH` (mode `0600`) and sets
    `ckanext.mediaWiki_credentials_path`; without credentials, only
    authenticated SMW actions are disabled.
  - With `crc1153_dcat_profile` enabled and `CKAN_APACHE_JENA_ENDPOINT`
    set, it sets `ckanext.apacheJena.endpoint`.
- `.env.example` documents the `CKAN_SMW_*` and `CKAN_APACHE_JENA_ENDPOINT`
  variables and contains an example `CKAN__PLUGINS` line for the SFB1153
  plugins (#15).

### Changed

- Bumped the SFB1153 extensions (#15):
  - `ckanext-crc1153` (1.0.0 → 1.0.3)
    - Fixed a page template error under CKAN 2.11 and an error in the page
      header.
    - Fixed the error page (HTTP 500) when opening a resource, including in
      the SFB layout.
  - `ckanext-Dataset-Reference` (3.0.2 → 3.0.3)
    - The button and dialog for linking a publication work again under
      CKAN 2.11 (opening and closing the dialog).
    - Submitting and validating a reference is no longer rejected for a
      missing CSRF token.
  - `ckanext-Semantic-Media-Wiki` (3.0.0 → 3.0.2)
    - Fixed a configuration-related error under CKAN 2.11.
    - Fixed an error on the machine link and sample link resource pages
      caused by an undefined helper.
  - `ckanext-organization-group` (1.0.2 → 1.0.3)
    - Fixed a configuration-related error under CKAN 2.11.
  - `ckanext-user-manual` (1.0.1 → 1.0.2)
    - Fixed a configuration-related error under CKAN 2.11.
  - `ckanext-data-comparison` (1.0.1 → 1.0.2)
    - Fixed a configuration-related error under CKAN 2.11.
  - `ckanext-dataset-transfer` (1.0.0 → 1.0.1)
    - Fixed the display of dataset entries in the transfer list under
      CKAN 2.11.
- Deployments that already enable `machine_link`, `sample_link` or
  `protocol_link` must now set `CKAN_SMW_BASE_URL` and
  `CKAN_SMW_API_ENDPOINT` in their `.env`, otherwise the `ckan` container
  fails to start (#15).

## [3.1.0]

### Added

- `ckanext-crc1153` 1.0.0 (CKAN extension for the CRC/SFB 1153 project).

### Fixed

- `ckanext-install.sh` now fails the build on a broken extension install
  (bad tag, wrong repo, mismatched package name) instead of silently
  continuing.
- Added a `start_period` to the `ckan` service healthcheck so the extra
  boot time from additional installed extensions (DB migrations, asset
  rebuild) no longer risks the container flipping to `unhealthy` before
  it has finished starting.
- `.env.example`'s default `CKAN__PLUGINS` now enables `harvest` and
  `dcat`, which were installed but not activated, so harvesting and DCAT
  endpoints work out of the box.

## [3.0.0]

### Breaking

- Bumped `ckan/ckan-base` from `2.10.11-py3.10` to `2.11.6-py3.10`. CKAN
  2.11 replaces Beaker sessions with Flask sessions: `beaker.session.key`
  no longer has any effect and is replaced by `SESSION_COOKIE_NAME`.
  Existing sessions stored in Redis cannot be deserialized with the new
  session backend and will be dropped, logging out all currently logged-in
  users on first restart after the upgrade.
- `SECRET_KEY` is now mandatory. `.env.example`'s
  `CKAN___BEAKER__SESSION__SECRET` had no effect under CKAN 2.11 (it mapped
  to the now-unused `beaker.session.secret` setting) and is replaced by
  `CKAN___SECRET_KEY`; `CKAN___WTF_CSRF_SECRET_KEY` is now also set
  explicitly instead of relying on the `SECRET_KEY` fallback. Anyone
  maintaining their own `.env` must add these two variables themselves
  before upgrading, or CKAN will generate a new, unstable `SECRET_KEY` on
  every container restart, invalidating all sessions each time.
- The `ckan` service's `site_packages` volume mount moved from
  `/usr/lib/python3.10/site-packages` to
  `/usr/local/lib/python3.10/site-packages` — `ckan-base` 2.11 switched
  its underlying OS from Alpine to Debian, which installs pip packages
  under a different path. Anyone overriding this mount in their own
  compose file must update the path.
- Bumped `ckan/ckan-solr` from `2.10-solr9` to `2.11-solr9` to match the
  CKAN 2.11 Solr schema. This is now fully automated: the `solr` service
  is built from a new local `solr/Dockerfile` wrapping `ckan/ckan-solr`,
  which detects a schema mismatch on an existing `solr_data` volume and
  recreates the Solr core from the image's configset; the `ckan` service
  then detects the new schema and triggers a full `search-index rebuild`
  via a new `ckan/docker-entrypoint.d/02_reindex_on_schema_change.sh`
  script. Both steps are idempotent (tracked via the schema name reported
  by Solr and a marker file on the `ckan_storage` volume) and require no
  manual action — expect a longer first startup after this upgrade while
  the index rebuilds, not a manual `ckan search-index rebuild` step.
- Bumped the `db` service's base image from `postgres:12.22-alpine` to
  `pgautoupgrade/pgautoupgrade:16.15-alpine`. On an existing `pg_data`
  volume this automatically runs `pg_upgrade` on first start (a one-time
  longer startup while all databases are upgraded and reindexed), rather
  than requiring a manual dump/restore. A fresh volume is initialized
  directly on Postgres 16 as before; a second restart after the upgrade
  is a no-op. The `docker-entrypoint-initdb.d` scripts under
  `postgresql/` are unaffected — `pgautoupgrade` supports the same
  contract as the official `postgres` image.

### Added

- `make ci-upgrade` verifies the in-place upgrade path against real,
  already-populated volumes rather than a fresh stack: build and start
  the images, capture the Postgres/Solr/CKAN upgrade log markers, then
  restart without rebuilding to confirm all three upgrade steps are
  no-ops the second time around.
- `make ci-integration` (now part of `make ci` and `make ci-upgrade`)
  exercises the resource upload -> DataPusher -> DataStore pipeline
  end to end via `ckan/tools/check-datastore-pipeline.py`: uploads a
  real CSV through the live HTTP API, waits for CKAN's automatic
  DataPusher submission to complete, and checks the data lands in the
  DataStore. This is infrastructure shared by every extension that
  ships resources but exercised by none of them individually, so it
  belongs here rather than in any single extension's own tests.

### Fixed

- Bumped `ckanext-feature-image` from `1.0.2` to `1.0.3`. The `1.0.2`
  release tag was cut just before its CKAN 2.11 compatibility fix was
  merged, so it was missing from that release despite being on `main`;
  `1.0.3` includes it.

## [2.0.0]

### Breaking

- `ckan/ckan-base` 2.10.11 introduced a reference to `EXTRA_UWSGI_OPTS` in
  `start_ckan.sh` without a default, which crashes the `ckan` container at
  startup (`unbound variable`) under `set -u` unless that variable is
  defined. `.env.example` now defines `EXTRA_UWSGI_OPTS=` to keep the
  container starting. Anyone maintaining their own `.env` (not regenerated
  from `.env.example`) must add `EXTRA_UWSGI_OPTS=` themselves before
  upgrading to this version.

### Added

- `make ci` now verifies via the CKAN API that every plugin listed in
  `CKAN__PLUGINS` was actually loaded, catching silently misconfigured or
  broken extensions (`ci-plugins` target).
- `make ci` now also verifies that every webassets bundle registered by
  CKAN core and the installed extensions actually resolves, catching
  extensions that preload a vendor asset bundle no longer shipped by the
  pinned `ckan-base` version (`ci-webassets` target). This is exactly the
  class of bug behind the `vendor/jquery.ui.core` breakage below.

### Fixed

- Extensions preloading the `vendor/jquery.ui.core` webassets bundle
  (removed from `ckan-base` 2.10.11, superseded by `vendor/reorder`) were
  logging `Trying to include unknown asset` and silently dropping their
  JS. Fixed by bumping `ckanext-cancel-dataset-creation` (1.0.0 → 1.0.2),
  `ckanext-close-for-guests` (1.1.7 → 1.1.8),
  `ckanext-dataset-metadata-automation` (1.0.0 → 1.0.1),
  `ckanext-Dataset-Reference` (3.0.0 → 3.0.1),
  `ckanext-email-notification` (1.1.0 → 1.1.1),
  `ckanext-feature-image` (1.0.1 → 1.0.2),
  `ckanext-multiuploader` (2.0.15-test → 2.1.0),
  `ckanext-organization-group` (1.0.0 → 1.0.1),
  `ckanext-tif-imageview` (1.1.0 → 1.1.1) and
  `ckanext-user-manual` (1.0.0 → 1.0.1) (#2). A related, still-open issue
  with the `vendor/select2` bundle is tracked separately.
- Extensions preloading the `vendor/select2` webassets bundle (no longer
  exposed as a standalone JS bundle in `ckan-base` 2.10.11 — the JS is
  bundled inside `vendor/vendor` instead) were logging the same
  `Trying to include unknown asset` error. Fixed by bumping
  `ckanext-cancel-dataset-creation` (1.0.2 → 1.0.3),
  `ckanext-Dataset-Reference` (3.0.1 → 3.0.2) and
  `ckanext-organization-group` (1.0.1 → 1.0.2) (#12).
- `ckanext-cancel-dataset-creation`'s `IResourceController` implementation
  only defined `before_create`, causing `package_show` to crash with
  `AttributeError: ... has no attribute 'before_resource_show'` on any
  dataset with at least one resource. Fixed by bumping
  `ckanext-cancel-dataset-creation` (1.0.3 → 1.0.4), which implements the
  full CKAN 2.10/2.11 resource callback interface.

### Changed

- `.env.example`: added `organization_group` and `scheming_organizations` to
  the active `CKAN__PLUGINS` list — both extensions are baked into the image
  but were not enabled.
- Dependabot now only proposes patch-level updates for `ckan/ckan-base`,
  keeping this branch on its current CKAN minor version until a maintainer
  deliberately upgrades it.
- Dependabot no longer proposes major-version updates for `postgres` —
  a Postgres major upgrade requires a manual `pg_upgrade`/dump-restore
  migration of the data volume, never just a tag bump.
