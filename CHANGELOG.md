# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and follows [Semantic Versioning](https://semver.org/).

## [0.4.3] - 2026-12-22

### Build system 🛠️

- Update pin-project-lite to 0.2.19 (#49)

### CI/CD ⚙️

- Build, tag and release through the shared workflows v4.1.0 (#50)

### Fixed 🐛

- Update non-major (#44)
- Update non-major (#45)
- Update rust crate serde to 1.0.230 (#46)
- Update rust crate notify to 9.0.1 (#47)
- Update rust crate tokio to 1.55.0 (#48)

## [0.4.2] - 2026-12-07

### Build system 🛠️

- Raise the minor version for a breaking change before 1.0 (#30)
- Update notify and notify-debouncer-full together (#34)

### CI/CD ⚙️

- Open the release PR through the shared workflow (#26)
- Release through the shared workflows (#38)

### Fixed 🐛

- Update non-major (#27)
- Update non-major (#28)
- Update rust crate clap to 4.6.9 (#31)
- Update notify (#35)
- Update url to 2.5.9 (#37)
- Update rust crate anyhow to 1.0.105 (#36)
- Update rust crate clap to 4.6.10 (#39)
- Update non-major (#41)
- Update rust crate serde-saphyr to v3 (#42)

### Miscellaneous 🧹

- Update svaroglab/.github action to v3 (#29)
- Update rust crate http to 1.6.0 (#40)

## [0.4.1] - 2026-11-11

### Build system 🛠️

- Stop tracking the lockfile
- Track the lockfile and check it with cargo-deny (#19)

### CI/CD ⚙️

- Fail the image tag check when the chart renders no image
- Attach the release chart by its exact name

### Fixed 🐛

- Update rust crate google-cloud-dns-v1 to v2
- Update rust crate serde-saphyr to v2
- Update google-cloud-rust monorepo (#20)
- Update rust crate notify to 8.2.2 (#21)
- Update rust crate serde_json to 1.0.154 (#22)
- Update rust crate serde-saphyr to 2.1.1 (#23)
- Update rust crate tokio to 1.54.1 (#24)

### Miscellaneous 🧹

- Let renovate update dependencies through the shared preset
- Update actions/checkout action to v7
- Update docker/build-push-action action to v7
- Update docker/login-action action to v4
- Update docker/setup-buildx-action action to v4
- Update github artifact actions
- Update docker/setup-qemu-action action to v4

## [0.4.0] - 2026-09-28

### Added ✨

- [**breaking**] Leave resource requests and limits to the deployment

### CI/CD ⚙️

- Attach the helm chart to the github release

### Documentation 📚

- State that the published image and chart are public

## [0.3.0] - 2026-09-28

### Added ✨

- Ship the helm chart from this repository

## [0.2.1] - 2026-09-28

### Build system 🛠️

- Update dependencies to their latest compatible releases

### Fixed 🐛

- Update rustls to 0.23.45 for RUSTSEC-2026-0285
- Stop waking the loop on its own directory reads

### Miscellaneous 🧹

- Move markdownlint config to the skeleton .markdownlint-cli2.jsonc

### Tests ✅

- Drop the assertion naming the removed flag

## [0.2.0] - 2026-08-23

### Added ✨

- [**breaking**] Make zone deletion opt-in
- Add --skip-soa-bump

### CI/CD ⚙️

- Take the release notes from CHANGELOG.md

### Changed 🔧

- [**breaking**] Prefix environment variables with DNSCONTROL_

### Miscellaneous 🧹

- Drop the gitignored data directory
- Mark breaking changes in generated entries
- Bump version to 0.2.0

## [0.1.0] - 2026-08-23

### Added ✨

- Converge Google Cloud DNS from a directory of YAML

### Fixed 🐛

- Lowercase the GHCR image name
