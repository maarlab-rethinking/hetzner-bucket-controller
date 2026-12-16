# Changelog

All notable changes are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-12-16

### Changed
- The release image is signed with Sigstore keyless signing and carries an SBOM and SLSA
  provenance; `RELEASE.md` has the `cosign verify` command.
- Built with Go 1.27.5. controller-runtime 0.25.3, the Kubernetes client libraries 0.37.4 and the
  AWS SDK for Go v2 1.49.1.

### Security
- `golang.org/x/net` 0.65.0, for [GO-2026-7051](https://pkg.go.dev/vuln/GO-2026-7051): excessive
  CPU in IDNA processing, reachable from the controller's status updates.
- `github.com/klauspost/compress` 1.20.2, for
  [GHSA-fpmh-frq8-7rj8](https://github.com/advisories/GHSA-fpmh-frq8-7rj8): a panic decoding
  crafted zstd frames.
- `go.opentelemetry.io/otel/trace` 1.47.0, for
  [GHSA-q7gw-24fr-5p69](https://github.com/advisories/GHSA-q7gw-24fr-5p69): attribute value
  length limits bypassed.

## [0.1.0] - 2026-10-18

### Added
- `Bucket`: a Hetzner Object Storage bucket reconciled by the controller, with Object Lock chosen
  at creation and its default retention, versioning and lifecycle rules enforced. Deleting a
  `Bucket` never deletes the bucket in Hetzner.

[Unreleased]: https://github.com/maarlab-rethinking/hetzner-bucket-controller/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/maarlab-rethinking/hetzner-bucket-controller/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/maarlab-rethinking/hetzner-bucket-controller/releases/tag/v0.1.0
