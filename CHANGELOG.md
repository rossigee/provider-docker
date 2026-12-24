# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v0.5.7] - 2026-12-25

### Fixed
- ProviderConfigUsage tracking is idempotent: a second reconcile no longer fails with AlreadyExists.
- ProviderConfig reconciler skips status writes when nothing changed, so no-op reconciles no longer re-trigger themselves.

### Changed
- Built with Go 1.27.5 (previously 1.27.4) to clear govulncheck stdlib findings.
- Bumped Go module dependencies (OpenTelemetry and controller-runtime). Crossplane runtime remains on the rossigee fork `v2.5.0-dev-5`.

### Tests
- Added ProviderConfig controller tests and an idempotent ProviderConfigUsage tracking test.

## [v0.5.6] - 2026-11-12

### Changed
- Built with Go 1.27.4 (previously 1.27.3).

## [v0.5.4] - 2026-09-24

### Dependencies
- Retains the existing refreshed Go 1.27.1 toolchain and Crossplane runtime v2.5.0 dependency baseline; this release changes no dependency files.

### Build & Release
- Hardened tag-only, xpkg-only release publishing for exact `vMAJOR.MINOR.PATCH` tags at the current `origin/master` commit.
- Publishes `linux_amd64` and `linux_arm64` xpkg artifacts, aliases the version as `latest`, and verifies matching digests and both platform manifests before creating the GitHub Release.
