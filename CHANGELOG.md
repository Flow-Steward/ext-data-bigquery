# Changelog

## 1.1.25

- Update the Go module lock for `github.com/cenkalti/backoff/v7` v7.1.5.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.1.24

- Update the Go module lock for `cloud.google.com/go/cloudsqlconn` v1.27.4.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.1.23

- Update the Go module lock for `cloud.google.com/go/secretmanager` v1.26.0, `github.com/cenkalti/backoff/v7` v7.1.0.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.1.22

- Build from MCP Toolbox v1.21.0 and preserve the reviewed connector patches and approved profiles.
- Update the Go module lock for `github.com/gabriel-vasile/mimetype` v1.4.17, `github.com/grpc-ecosystem/grpc-gateway/v2` v2.35.0, `github.com/pierrec/lz4/v4` v4.2.0, `google.golang.org/genai` v1.85.0.

## 1.1.21

- Update the reviewed Go module lock for `cloud.google.com/go/auth` v0.24.8, `cloud.google.com/go/bigquery` v1.87.0, `cloud.google.com/go/cloudsqlconn` v1.27.3, `cloud.google.com/go/dataplex` v1.40.0, `cloud.google.com/go/iam` v1.16.0, `cloud.google.com/go/longrunning` v1.6.0, `cloud.google.com/go/monitoring` v1.33.0, `cloud.google.com/go/sql` v0.9.0, `cloud.google.com/go/trace` v1.19.0, `golang.org/x/crypto` v0.62.0, `google.golang.org/genai` v1.83.0.
- Rebuild the Linux AMD64 and ARM64 extension archives with the pinned Go toolchain.

## 1.1.20 - 2026-12-15

- Update the pinned Toolbox source to v1.20.0, Go to 1.27.5, and the reviewed Go module lock.
- Update development PyYAML to 6.0.5.

## 1.1.19 - 2026-12-05

- Update OpenTelemetry HTTP and gRPC instrumentation to v0.73.0 and refresh the OpenTelemetry propagators.
- Update golang.org/x/crypto to v0.60.0 and rebuild both Linux runtime targets.

## 1.1.18 - 2026-12-04

- Update the pinned Toolbox source to v1.19.0 and refresh the reviewed Go module lock.
- Update the requested Google Cloud and OpenTelemetry dependencies for both Linux targets.

## 1.1.17 - 2026-12-02

- Update the Google Enterprise Certificate Proxy to v0.3.26.
- Rebuild the Linux AMD64 and ARM64 native payloads.

## 1.1.16 - 2026-12-01

- Update the reviewed Toolbox Go module lock to golang-jwt/jwt v5.4.0.
- Rebuild the Linux AMD64 and ARM64 native payloads.

## 1.1.15 - 2026-11-26

- Use the upstream Gorilla WebSocket masking fix for GHSA-w67g-5rqw-f597.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.
- Update Google API to v0.317.0 and Google Cloud Auth to v0.24.5.
- Update the BigQuery client to v1.86.4 and apply its required transitive updates.

## 1.1.14 - 2026-11-24

- Update the pinned Toolbox source to v1.18.0 and refresh the reviewed Linux AMD64 and ARM64 dependency locks.
- Update Cloud SQL Connector, Spanner, LZ4 and the OpenTelemetry Auto SDK in the build graph.
- Update development PyYAML to 6.0.4.

## 1.1.13 - 2026-11-21

- Refresh the reviewed Toolbox Go dependency lock and rebuild both Linux runtime targets.

## 1.1.12

- Rebuild Linux AMD64 and ARM64 native payloads with grpc-gateway v2.34.0 and its required YAML v4 and Go tooling module updates.
- Preserve pinned Toolbox v1.17.0, verified Go 1.27.4, database safety controls and approved profiles.

## 1.1.11

### Added

- Added a Support tab with links for reporting a problem, asking a question or requesting a feature in this extension's GitHub repository, and what to include in a report.

## 1.1.10

- Rebuild Linux AMD64 and ARM64 native payloads with google.golang.org/api v0.315.0 on the pinned Toolbox v1.17.0 and verified Go 1.27.4 baseline.
- Preserve the other selected dependency versions, connector controls and approved profiles; reject the superseded Google API module during package verification.

## 1.1.9

- Rebuild both Linux architectures in CI from pinned MCP Toolbox v1.17.0 and the reviewed Go 1.27.4 dependency floor.
- Preserve connector restrictions, safety patches and native build information validation; record generated provenance per build.
- Fetch the exact upstream source automatically and reject dirty source overrides.


## 1.1.8

- Clarify workflow action names, descriptions and field help; add setup and input examples. Existing action IDs, input schemas and runtime behavior are preserved.

