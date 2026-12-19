# BTFS v4.1.1 — Draft Release Notes

> **Status: NOT RELEASED.** This document is a release-candidate draft, not a stable-release announcement. The repository's application version remains 4.1.0 until code-level changes and release checks are validated.

## Proposed scope

The current maintenance work focuses on:
- Modernizing GitHub Actions workflows and reducing workflow token permissions.
- Validating Go module integrity, tests, static analysis, and package builds.
- Validating Docker image builds and publication behavior.
- Improving installation, operations, security, and candidate-testing documentation.
- Preparing a visual project banner for the repository README.

## Validation required before publication

- [ ] Required GitHub Actions jobs run on hosted runners and pass.
- [ ] `go mod verify`, `go test ./...`, `go vet ./...`, and `go build ./...` pass.
- [ ] Docker image builds successfully.
- [ ] Fresh install and daemon lifecycle checks pass.
- [ ] Add/retrieve integrity, pinning, gateway/API, and persistence checks pass.
- [ ] Upgrade from a backed-up BTFS 4.1.0 test repository and rollback are verified.
- [ ] Security findings are reviewed and critical/high issues are resolved or explicitly mitigated.
- [ ] Release artifacts, checksums, and provenance are produced and verified.
- [ ] The application version is intentionally updated to 4.1.1 and the final tag/release is created.

## Known blocker

The latest CI attempts failed before any job step ran: GitHub reported empty step lists and `runner_id: 0` for the Go, unit-test, Docker, and CodeQL jobs. This points to runner provisioning or repository Actions configuration, not a demonstrated Go source/test failure. Resolve this infrastructure issue and rerun the workflows before treating this candidate as releasable.

## Upgrade safety

Do not upgrade a production node based on this draft. Back up the BTFS repository and test upgrade/rollback with a disposable copy first. Never share node seed phrases, private keys, keystore files, or credentials in issue reports.
