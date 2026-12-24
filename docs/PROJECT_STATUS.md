# Project status

Last updated: 2026-12-24

## Current state
- Repository: https://github.com/shaquib01/pos
- Eight handoff/documentation files were committed and verified.
- Production website: https://nalandamatchingcentre.vercel.app/
- Vercel deployment source is reported as `drop`; no connected Git source was identified.
- The latest deployment artifact exposes a source-file tree (412 entries reported; listing returned 344 and was truncated).
- Artifact inspection identifies a .NET 8 GarmentPOS app, not a conventional React/Vue project.
- No production deployment, Vercel setting, or live file has been changed.

## Initial technical findings
- .NET 8 ASP.NET Core Web SDK project.
- Photino.NET dependency suggests desktop-host integration.
- EF Core SQLite and EPPlus dependencies.
- Vanilla JavaScript frontend.
- Deployed UI title: “GarmentPOS – Retail Billing & Inventory”.
- Domain models include inventory, sales, creditors, customers, expenses, purchases, and ledger records.
- Program.cs prefix registers SQLite, Excel sync services, Swagger, and a permissive CORS policy. Full security/auth review is still pending.
- Deployment artifact tree includes database and spreadsheet export artifacts. Their contents were not opened. Treat as a potential data exposure until checked.

## Requirements still to verify
- Whether this GarmentPOS deployment is the exact product intended for the cross-platform project.
- Where the original complete source repository is.
- Whether and where the hostel-discount section exists in this product.
- Login gate, authentication provider, authorization, and API security.
- Database use across multiple devices/users and backup strategy.
- Excel sync behavior and external integrations.
- Build/test commands and CI baseline.

## Completed
- Project handoff documentation uploaded to GitHub and verified.
- Vercel project/deployment metadata inspected read-only.
- Deployment file tree inspected read-only.
- Selected source/project files inspected without opening database or spreadsheet contents.
- Additional source inventory recovered from the deployment tree: Program.cs, project file, EF model files, Excel sync services, and vanilla JS frontend assets.
- Project file confirms .NET 8, WinExe, BarcodeLib 3.1.5, EF Core 8.0.4, EPPlus 7.0.9, Photino.NET 4.0.16, and Swashbuckle 6.6.2.
- Program.cs prefix shows SQLite fallback `Data Source=billing.db`, Excel background sync registration, Swagger service registration, and permissive CORS. Full route/auth review is not possible from truncated source.
- Initial architecture and potential artifact-exposure risks documented.
- Follow-up firewall lookup confirmed no custom Vercel firewall configuration (default firewall applies).
- Metadata-only HTTP checks could not complete from this execution environment; public accessibility of candidate artifact paths remains unverified.
- Project-scoped Vercel Security Review lookup returned 404; findings status remains unknown.

## Next steps
1. Confirm whether the GarmentPOS app is the intended Nalanda Matching Centre application.
2. Locate/recover its original source repository or original project folder.
3. Run authorized HEAD-only checks for database/export/config/log paths from an environment with network access; do not download or expose their contents.
4. Audit authentication, API endpoints, CORS, SQLite and Excel sync.
5. Establish a local build/test baseline from the complete source.
6. Select platform packaging and backend architecture.
7. Work on an isolated branch and preview environment; production remains untouched.

- GitHub repository check (2026-12-25): `main` is the only branch; the repository tree contains documentation only, with no application source tree or CI workflow. A GitHub repository search for `GarmentPOS` under `shaquib01` returned no match.

## Blockers
- Original source repository/project folder has not been identified; deployment fragments are incomplete and are not a substitute for the source project.
- The artifact response truncated several large source files, so this is not a complete code audit.
- Product-scope mismatch remains unresolved: deployed UI is GarmentPOS, while the handoff requirements also mention a hostel-discount section.
