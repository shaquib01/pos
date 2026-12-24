# Deployment and release safeguards

## Production protection
Production website: https://nalandamatchingcentre.vercel.app/

Treat the existing production site as read-only during discovery and app development. Do not modify Vercel settings, domains, environment variables, production aliases, or deployments without explicit user approval.

## Known deployment artifact concern
The inspected Vercel deployment file tree includes database files, spreadsheet exports, logs/configuration, and compiled/debug artifacts under its static output tree. Their contents were deliberately not opened. Their public accessibility has not yet been established.

- Do not copy these files into the public Git repository.
- Verify access using safe metadata/HTTP checks before any data access.
- Remove database, WAL/SHM, backup, spreadsheet, log, configuration, and build-output artifacts from future static deployment output.
- If any private records or credentials are confirmed publicly accessible, treat it as an incident: restrict exposure promptly with owner approval, rotate affected secrets, and assess data-access logs. Do not download or reproduce private records during the investigation.

## Environments
Keep development, preview/staging, and production separate. Use non-production credentials and data for development wherever possible. Never copy production secrets into client code or commit them to Git.

## Web and PWA
- Verify service-worker scope and update behavior.
- Do not cache authenticated API responses or private user-specific pages in a shared cache unless a reviewed design proves it safe.
- Test login/logout, account switching, offline behavior, and stale-cache behavior.
- Deploy previews separately from production.

## Android and iOS
- Use platform-specific build and signing credentials.
- Store signing secrets securely; never commit keystores, certificates, provisioning profiles, or passwords.
- Plan store review and release processes.
- Native binary updates generally require a new signed build and appropriate distribution; do not promise silent native updates.

## Desktop
- Sign release artifacts where platform support requires it.
- If an updater is implemented, verify update metadata and artifacts securely and document rollback behavior.

## Release checklist
- [ ] Tests and production build pass.
- [ ] Authentication and authorization checks pass.
- [ ] Hostel-discount feature regression checks pass.
- [ ] No secrets, databases, private exports, or build artifacts are included in public static output.
- [ ] Platform-specific signing/package checks pass.
- [ ] Preview/staging validated.
- [ ] User explicitly approves any production deployment or cutover.
