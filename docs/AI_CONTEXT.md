# AI project context and handoff

## Purpose
Build a maintainable cross-platform application for Nalanda Matching Centre, using the existing website as the product reference while keeping production stable.

## Existing product
- Production website: https://nalandamatchingcentre.vercel.app/
- GitHub repository supplied for this project: https://github.com/shaquib01/pos
- The production website must remain untouched during initial investigation and parallel app development.

## Required product constraints
- Targets: web/PWA, Android, iOS, Windows, macOS, and Linux.
- Keep the current login gate.
- No public sign-up.
- Preserve the hostel-discount section, including visual styling and existing functionality.
- Business context includes clothing and school-uniform manufacturing/retail, but do not assume this project is a POS system until the source has been inspected.

## Architecture status
No framework or architecture has been selected. Capacitor, Tauri, or another approach may be evaluated only after auditing the actual source, dependencies, backend, authentication, and deployment setup. Do not present a provisional option as a decision.

## Engineering considerations
- PWA service-worker caching must not expose or serve one user's authenticated data to another.
- Native mobile releases require platform-specific builds, signing, and store/distribution workflows; do not promise silent updates.
- Desktop distribution should use signed artifacts and secure update metadata if an updater is implemented.
- Keep API secrets on trusted server infrastructure, never in shipped client bundles.
- Preserve accessibility, responsive behavior, and existing authentication boundaries.

## Start-of-session checklist
1. Read README.md, AGENTS.md, VERSION, CHANGELOG.md, docs/PROJECT_STATUS.md, docs/ROADMAP.md, and docs/DEPLOYMENT.md.
2. Inspect the actual repository tree and recent history.
3. Identify the source of truth for the currently deployed website.
4. Map existing routes, components, data flows, authentication, and discount behavior.
5. Create a baseline build/test report before changing code.
6. Propose a migration plan that keeps production isolated.
7. Update this file and the status/changelog as decisions are made.

## Current known blocker
The repository was previously found empty. A README has now been committed; confirm repository contents and source availability before implementation.
