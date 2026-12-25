# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- CI: the nightly security scan reads the published `arangodb/<image>:latest` images straight from Docker Hub with the `trivy-scan` orb and no longer rebuilds the base images first. A rebuild picks up Ubuntu fixes the published images do not have, so the scan could pass while the images services build on were vulnerable.
- Removed `baseimages/scan_security.sh`. Its scan of the copied `the_venv` and `node_modules` trees found no packages to check. The image scan covers those packages.
- Base-image entrypoint: the `ARCHIVE_FILE` download sends the pod's ArangoPermissionToken (the file named by `ARANGO_TOKEN`, mounted by the operator) as a Bearer token, because the File Manager checks `ai:filemanager.package.read` on `ai:service:arango-user-defined` for package downloads (AIS-1472). Without a token the download stays unauthenticated as before. The download now fails the start with a clear message on an HTTP error instead of extracting the error page as the archive.
- The `trivy-scan` orb floats on `@1` instead of the exact `1.6.0` pin, so each validated 1.x release applies on the next pipeline without a bump PR.

### Security

- Upgrade `body-parser` to 1.20.9 (CVE-2026-111181) and `undici` to 6.29.1 (CVE-2026-109869) in the Node.js base image and test service.
- Upgrade `joi` to 18.3.1 (CVE-2026-118772) in the Node.js base image and test service.
## [1.2.0] - 2026-10-12

### Changed

- Base images (`py12base`, `py12torch`, `py12cugraph`, `node22base`) and the test-service images are built for `linux/amd64` and `linux/arm64` and published as multi-arch `latest` manifests (per-arch `latest-<arch>` tags merged with `regctl`)
- CircleCI jobs run on self-hosted `arangodb/*` runners with their own Docker daemon (Docker Hub pulls via `mirror.gcr.io`); the framework runner image is pinned by tag and index digest (`v0.2.45@sha256:6f4f59e4…a21`) and the Docker packages are pinned to exact versions
- Added the push-free `verify-images` workflow that builds and smoke-tests every image on both architectures on every push; the nightly security scan runs per image and per architecture
- `baseimages/build.sh`, `push.sh`, the base-image `Makefile` and the `test-service` targets take an optional `ARCH`; the `test-service` targets take `PUSH=0` to build without pushing
- Upgraded `bcrypt` to 6.0.0 in the Node.js base image: 5.1.1 shipped without its native binding (`bcrypt_lib.node` missing on amd64 and arm64); 6.0.0 bundles prebuilt bindings for both

### Security

- Upgraded `axios` to 1.20.0, `brace-expansion` to 5.0.11, `joi` to fixed releases, and `undici` to fixed releases in Node.js images and examples
- Added a per-build security-refresh argument so cached base-image builds still install current Ubuntu security updates
- Bumped `tar` override to 7.5.21 (CVE-2026-73566)
- Bumped `ip-address` override to 10.3.1 (CVE-2026-69192)
- Bumped `brace-expansion` override to 5.0.9 (CVE-2026-69152)
- Patched npm's bundled `sigstore` to 4.1.1 in the Node.js 22 base image (CVE-2026-48815)
- Added `sigstore` override to the Node.js test service `package.json`
- Upgraded `axios` to 1.18.0 in the Node.js base image (GHSA-gcfj-64vw-6mp9)
- Bumped `tar` override to 7.5.19 (CVE-2026-59873, CVE-2026-59874)
- Upgraded npm to 12.0.1 in the Node.js base image so bundled deps use `brace-expansion@5.0.8` (CVE-2026-13149, CVE-2026-14257)
- Pinned `brace-expansion@5.0.8` and `minimatch@10.2.5` overrides (minimatch 3.x is incompatible with brace-expansion 5.x)
- Patched npm's bundled `tar`, `brace-expansion`, and `picomatch` in the Node.js 22 base image
- Added security overrides (`tar`, `brace-expansion`, `minimatch`, `path-to-regexp`, `body-parser`, `sigstore`) to the Node.js test service `package.json`

## [1.1.0] - 2026-06-24

### Added

- Node.js 22 project support with automatic detection from `package.json`
- Node.js base image (`arangodb/node22base:latest`) with pre-installed common packages
- Smart Node.js dependency resolution that installs only packages missing from or incompatible with the base image
- Automatic Node.js entrypoint detection from `package.json`
- Environment variable injection from `.env.example` files
- Python 3.12 base images (`py12base`, `py12cugraph`, `py12torch`)
- Node.js reference test service (`arango-test-service-nodejs`)
- Runtime project archive download for BYOC deployments via `ARCHIVE_FILE` or `projectURL`
- NVIDIA GPU library path setup for cuGraph and PyTorch services
- Nightly Trivy security scan with parallel jobs for all base and test-service images
- Manual base image rebuild workflow in CircleCI

### Changed

- Default Python base image changed from 3.13 to 3.12
- Base images migrated to `ubuntu:24.04` with layered builds
- Helm charts updated for Node.js services and auth labels
- Security scanning migrated from Grype to Trivy
- Entrypoint script supports both Python and Node.js services
- Archive creation (`--make-tar-gz`) supports Node.js projects

### Removed

- Python 3.13 base images (`py13base`, `py13cugraph`, `py13torch`)

### Fixed

- Integration test failures for base images
- CI `security-scan-notify` and `rebuild-base-images-manual` workflows
- In-container Trivy scan path visibility issues
- Integration test preparation script issues

### Security

- Run `apt-get upgrade` during base image builds to patch OS-level vulnerabilities
- Upgraded `axios` to 1.16.0 in the Node.js base image
- Patched vulnerabilities in test service dependencies and base images

## [1.0.0] - 2025-11-27

### Added

- Python reference test service (`arango-test-service`)
- CircleCI workflow for building and pushing Docker images to Docker Hub
- Makefile release targets and Docker Hub setup documentation

### Changed

- Security scan configuration updated for the test-service image

## [0.9.3] - 2025-11-27

### Added

- Automatic entrypoint detection when a project contains a single Python file
- Integration tests now pull base images explicitly and clean up old test directories

### Changed

- Helm route configuration prepends `/_services` to the Envoy mount path
- Upgraded Rust crate dependencies

## [0.9.1] - 2025-11-24

### Changed

- Entrypoint script no longer needs to be marked executable
- Updated Dockerfile template and entrypoint startup command handling

## [0.9.0] - 2025-11-21

### Added

- Python project support with Docker image building and optional registry push
- Python 3.13 base images with `uv` virtual environment management
- Helm chart generation for Kubernetes deployment
- Project archive creation with `--make-tar-gz`
- Nightly Grype security scan workflow with Slack notifications
- Integration test suite with Helm deployment validation
- CircleCI pipeline for building, testing, and scanning

[unreleased]: https://github.com/arangodb/servicemaker/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/arangodb/servicemaker/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/arangodb/servicemaker/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/arangodb/servicemaker/compare/v0.9.3...v1.0.0
[0.9.3]: https://github.com/arangodb/servicemaker/compare/v0.9.1...v0.9.3
[0.9.1]: https://github.com/arangodb/servicemaker/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/arangodb/servicemaker/releases/tag/v0.9.0
