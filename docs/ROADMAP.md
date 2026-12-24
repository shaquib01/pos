# Roadmap

This roadmap is provisional and should be revised after the source audit.

## Phase 0 — Repository and source discovery
- [ ] Verify repository structure and history.
- [ ] Identify the actual source repository for the production website.
- [ ] Audit framework, backend, authentication, database, integrations, and deployment.
- [ ] Record baseline build and test results.

## Phase 1 — Product and architecture
- [ ] Map current routes and user journeys.
- [ ] Document login gate and authorization behavior.
- [ ] Document hostel-discount section, styling, and data flow.
- [ ] Compare viable cross-platform approaches against the actual codebase.
- [ ] Agree on architecture before migration.

## Phase 2 — Safe application foundation
- [ ] Create isolated development/staging workflow.
- [ ] Implement shared responsive application foundation.
- [ ] Preserve authentication and authorization boundaries.
- [ ] Preserve discount feature behavior.
- [ ] Add automated tests and CI checks.

## Phase 3 — Platform delivery
- [ ] Web/PWA build and installability.
- [ ] Android packaging and signing.
- [ ] iOS packaging and signing.
- [ ] Windows packaging.
- [ ] macOS packaging and signing/notarization.
- [ ] Linux packaging.

## Phase 4 — Release readiness
- [ ] Security and privacy review.
- [ ] Cross-device and accessibility testing.
- [ ] Backup, recovery, monitoring, and support procedures.
- [ ] Document release and rollback steps.
- [ ] Obtain explicit user approval before any production cutover.
