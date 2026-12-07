# Changelog

All notable changes to `terraform-provider-sigma` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added

- `sigma_connection`: new optional `schedule_pool_size`, `catalog_pool_size`, `result_pool_size`, `timeout_secs` and `use_friendly_names`, with drift detection. Leaving one unset keeps Sigma's current value, and removing one later does not reset it.

### Changed

- `sigma_connection`: updates use `PUT /v2/connections/{id}`, because Sigma deprecated the `PATCH` endpoint. Every update now re-sends `name` and the full `details_json`. While `details_json` is in `lifecycle { ignore_changes }`, updates fail with an error instead of re-sending stale details; remove it and apply once.
- `sigma_connection`: the docs cover `clickHouse` connections and the `sshTunnel`, `tlsServerName` and `jwkSetId` options inside `details_json`.
- Docs: rewrote the README for end users, added a registry provider page with authentication, base URL, and rate limit sections, and corrected the `client_secret` state wording in the getting-started guide.
- The provider description now covers the full set of managed areas.

### Fixed

- `sigma_connection`: changes to `details_json` (for example a rotated password or a new warehouse) were silently ignored, because Sigma's deprecated `PATCH` endpoint drops `details`. Updates now use `PUT`, which applies them.

## v0.16.2

### Fixed

- Docs: examples pin `~> 0.16`, the getting-started guide has current resource counts, an accurate list of what's stored in state, and links that work on the registry.

## v0.16.1

### Fixed

- Registry docs: resource and data source pages showed their page metadata as text at the top, and weren't grouped into sections in the sidebar.

## v0.16.0

First public release, licensed under the Apache License 2.0.

- 35 resources and 27 data sources covering identity and access, connections and integrations, workspaces and content, organization settings, and tenants and deployment. See the [registry docs](https://registry.terraform.io/providers/sigmacomputing/sigma/latest/docs).
- Every resource supports `terraform import`.
- Releases are built and signed in CI, with a build provenance attestation per artifact. Release archives include `LICENSE` and `NOTICE`.
