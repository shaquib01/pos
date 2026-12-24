# Roadmap

This roadmap is provisional and based on the initial deployment artifact inspection.

## Phase 0 — Source recovery and safety
- [ ] Confirm that the deployed GarmentPOS app is the intended product.
- [ ] Locate/recover the original complete source repository or project folder.
- [ ] Verify whether database/export/config/log artifacts in the Vercel static output are publicly accessible.
- [ ] Remove sensitive and non-runtime build artifacts from future deployment output.
- [ ] Audit authentication, authorization, API endpoints, CORS, SQLite, and Excel sync.
- [ ] Establish a reproducible local build/test baseline.

## Phase 1 — Product and architecture
- [ ] Map routes and user journeys from the complete source.
- [ ] Verify login gate and authorization behavior.
- [ ] Verify whether the hostel-discount section belongs to this product and document its behavior.
- [ ] Decide whether to retain .NET 8/Photino or adopt another platform strategy based on evidence.
- [ ] Decide how shared multi-device data and synchronization should work.

## Phase 2 — Safe application foundation
- [ ] Create isolated development/staging workflow.
- [ ] Implement cross-platform application foundation.
- [ ] Preserve authentication and required existing features.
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
