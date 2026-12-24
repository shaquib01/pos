# Deployment and release safeguards

## Production protection
Production website: https://nalandamatchingcentre.vercel.app/

Treat the existing production site as read-only during discovery and app development. Do not modify Vercel settings, domains, environment variables, production aliases, or deployments without explicit user approval.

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
- [ ] No secrets or private data are included in artifacts.
- [ ] Platform-specific signing/package checks pass.
- [ ] Preview/staging validated.
- [ ] User explicitly approves any production deployment or cutover.
