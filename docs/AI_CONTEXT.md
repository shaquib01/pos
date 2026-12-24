# AI project context and handoff

## Purpose
Build a maintainable cross-platform application for Nalanda Matching Centre while keeping the current production website stable.

## Existing product and repository
- Production website: https://nalandamatchingcentre.vercel.app/
- Working Git repository for this project: https://github.com/shaquib01/pos
- The Git repository initially contained only the handoff documentation; it is not yet confirmed as the original website source.
- Vercel project: nalandamatchingcentre
- Latest inspected production deployment: dpl_4xaPCyMW62Ey9WXQTxxuJuPcRaPQ
- Vercel reports deployment source as `drop`, not a Git commit/repository. The original source repository is still unknown.
- Production settings and deployment have not been changed.

## Requirements to preserve
- Targets: web/PWA, Android, iOS, Windows, macOS, and Linux.
- Keep the existing login gate; no public sign-up.
- Preserve the hostel-discount section, styling, and behavior if it belongs to the intended product. Its presence in the recovered GarmentPOS artifact has not yet been verified.
- Keep development and production isolated.

## Initial deployment audit
See docs/INITIAL_AUDIT.md. The deployment artifact identifies a .NET 8 ASP.NET Core Web SDK project named GarmentPOS, with Photino.NET, EF Core SQLite, EPPlus, and a vanilla JavaScript UI. The displayed UI title is “GarmentPOS – Retail Billing & Inventory”.

The artifact tree also includes SQLite database files and spreadsheet exports. Their contents were not accessed. Treat them as potentially sensitive and do not copy them into Git or another public artifact. Verify whether these files are web-accessible and remove them from future deployment output after obtaining the actual source.

## Architecture status
No migration architecture has been selected. The existing code appears to be a .NET 8 web application with desktop support; evaluate whether to retain .NET/Photino and add platform-specific packaging, or use another approach, only after recovering and auditing the full source. Do not prematurely choose Capacitor/Tauri or rewrite the app.

## Engineering and security considerations
- Audit authentication/authorization and API endpoints before exposing the app on more platforms.
- Review CORS policy; the inspected Program.cs prefix showed a permissive AllowAnyOrigin/AllowAnyMethod/AllowAnyHeader policy. Determine whether it is appropriate and tighten it if necessary after inspecting the complete source.
- Verify SQLite database lifecycle, backups, concurrency, and whether a local DB is suitable for multi-device/multi-user use.
- Review Excel sync, file paths, and export handling.
- Do not cache authenticated API responses or private pages in a shared PWA cache.
- Keep API secrets and signing credentials out of client bundles and Git.
- Native mobile builds require platform signing and distribution workflows; do not promise silent native updates.

## Start-of-session checklist
1. Read README.md, AGENTS.md, VERSION, CHANGELOG.md, docs/PROJECT_STATUS.md, docs/ROADMAP.md, docs/DEPLOYMENT.md, and docs/INITIAL_AUDIT.md.
2. Locate/recover the complete original source, not just compiled/published artifacts. The `shaquib01/pos` GitHub repo currently has only the `main` branch and documentation files; it has no application source tree or CI workflow. A repository search for `GarmentPOS` under the owner found no matching repo. The deployment tree contains source-like files under `src/.vercel/output/static/`, but large files are truncated by the inspection API; do not reconstruct missing code from this partial snapshot.
3. Audit all routes, login/authentication, authorization, data flows, and the hostel-discount requirement. The visible Program.cs prefix registers SQLite (fallback `Data Source=billing.db`), Excel sync background services, Swagger, and CORS allowing any origin/method/header; treat this as a review lead, not a confirmed vulnerability, until the full source and middleware are inspected.
4. Verify the deployment artifact's static files do not expose databases, exports, logs, configs, or build artifacts.
5. Establish a reproducible local build and test baseline.
6. Decide the platform strategy based on the real source and backend requirements.
7. Update this file and project status after each substantial work session.
