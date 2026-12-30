# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.2.0` to `1.3.0`.

### Fixed

## [1.2.0] - 2026-12-25

### Changed

- [DEVSECOPS-246](https://raulstechtips.atlassian.net/browse/DEVSECOPS-246)
  - Make the internal CA valid for 1 year instead of 90 days, and renew it 120 days before it expires. Set `rotationPolicy: Never`, because cert-manager 1.18 and later make a new private key at each renewal by default.

## [1.1.0] - 2026-12-25

### Added

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Add an optional `reflector` list to each entry in `wildcardCertificates`. It limits the namespaces that get a copy of the certificate Secret.

### Changed

- [DEVSECOPS-250](https://raulstechtips.atlassian.net/browse/DEVSECOPS-250)
  - Upgrade `jenkins-shared-library` from `1.1.0` to `1.2.0`.

- Hotfix: Upgrade `jenkins-shared-library` from `1.0.0` to `1.1.0`.

### Removed

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Remove the push of the internal CA Secret to Infisical, because it exported the CA private key. The values `internalCA.pushToInfisical`, `internalCA.secretPath` and `infisical` are removed. Remove them from the environment values before you install this version, then delete the `InfisicalPushSecret` by hand.

### Fixed

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Stop the reflection of the internal CA Secret, because it copied the CA private key to every namespace. trust-manager now shares only `ca.crt`, with the same Secret name. Install trust-manager and its `Bundle` before this version.

## [1.0.0] - 2026-12-12

### Changed

- [DEVSECOPS-245](https://raulstechtips.atlassian.net/browse/DEVSECOPS-245)
    - Fix CHANGELOG formatting
    - Update Jenkins Shared Library to 1.0.0

- [DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)
    - Set `argo-deploy-targets` and `argo-release-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a `main` build updates `argo/dev/global-certs.yaml` in `cluster-config`; a release opens a `cluster-config` pull request for `argo/prod/global-certs.yaml`. The library no longer uses `project-name` as a default target.

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/global-certs/compare/1.2.0...HEAD
[1.2.0]: https://github.com/raulstechtips/global-certs/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/raulstechtips/global-certs/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/raulstechtips/global-certs/compare/0.1.0...1.0.0
[0.1.0]: https://github.com/raulstechtips/global-certs/releases/tag/0.1.0
