# Initial deployment audit

Date: 2026-12-24

## Scope and method
Read-only inspection of Vercel project metadata, latest production deployment metadata, deployment file tree, and selected source/project files. No production settings, deployments, database files, spreadsheet files, or customer records were modified or opened.

## Deployment provenance
- Project: `nalandamatchingcentre`
- Production domain: https://nalandamatchingcentre.vercel.app/
- Latest inspected deployment ID: `dpl_4xaPCyMW62Ey9WXQTxxuJuPcRaPQ`
- Deployment state: READY / production
- Vercel source field: `drop`
- No Git commit or connected Git source was reported for this deployment.
- Deployment tree reports 412 files; 344 were returned and the listing was truncated. Therefore, this is not a complete inventory.

## Technology identified
- .NET 8 ASP.NET Core Web SDK project (`GarmentPOS.csproj`).
- Output type is configured as WinExe.
- Photino.NET package is referenced.
- Entity Framework Core SQLite is referenced.
- EPPlus is referenced for spreadsheet operations.
- Swagger / Swashbuckle is referenced.
- Frontend assets include HTML, CSS, and vanilla JavaScript.
- The HTML title identifies the UI as “GarmentPOS – Retail Billing & Inventory”.
- Data models include inventory, sales, sale items, creditors, purchases, ledger entries, customers, categories, expenses, and application settings.
- Program.cs prefix registers SQLite, Excel sync services, Swagger, and CORS with AllowAnyOrigin/AllowAnyMethod/AllowAnyHeader. This observation alone does not establish exploitability; inspect the full API and authentication design before drawing a conclusion.

## Potential deployment exposure
The deployment file tree includes database artifacts (including SQLite database and journal files), spreadsheet exports, logs/configuration, and compiled/debug output under the static output tree. Their contents were not fetched. Their public accessibility has not been tested, so do not claim a confirmed leak. However, they should be treated as potentially sensitive until safe access checks establish otherwise.

Required follow-up:
1. Check whether the relevant artifact paths are served over the public website using metadata-only requests.
2. Do not download, open, or publish database/export contents.
3. If accessible, ask the owner to authorize immediate containment; then remove these files from future output and assess whether credentials or personal/financial data require rotation/notification.
4. Recover the original source and add strict publish exclusions.

## Scope mismatch to resolve
The inspected deployment UI is a retail billing/inventory application named GarmentPOS. The project handoff also lists a hostel-discount section as a required feature. The available deployment inspection does not yet establish whether that section is part of the same application. Confirm product scope before architecture or feature implementation.

## What is not yet known
- Original source repository and full project source.
- Full authentication and authorization implementation.
- Complete API endpoint map.
- Whether SQLite is local-only or used as a shared production database.
- Excel sync destination, credentials, and failure/retry behavior.
- Whether deployment artifact files are publicly retrievable.
- Reproducible build and test results.

## Safety
No production change was made. No database, export workbook, log, or appsettings file contents were opened.

## Follow-up checks

Date: 2026-12-24

- Vercel project firewall lookup returned `configured: false`; no custom firewall configuration is active for this project, so Vercel's default firewall applies. This does not by itself indicate that the application is vulnerable.
- A read-only attempt to issue HTTP HEAD requests for selected database/export/log/config paths could not complete from the current execution environment because outbound network access failed. No response status, content type, or content length was obtained. **Public accessibility remains unverified**; do not interpret this as either exposed or protected.
- The Vercel Security Review findings endpoint returned HTTP 404 for this project-scoped query. This is not evidence that the project has zero findings; security-review availability/results remain unverified.

### Next safe verification
Run HEAD-only requests from an authorized environment against the candidate artifact paths, recording only status and response headers. Do not GET or download the artifacts. If HEAD is unsupported, stop and ask the owner to verify through their hosting/security tooling rather than retrieving sensitive file contents.


## Additional source inventory (read-only)

A second deployment-tree inspection confirmed that the visible source-like files are located under `src/.vercel/output/static/`, rather than in a clearly identified original repository root. The tree includes:
- `Program.cs`, `GarmentPOS.csproj`, and `Data/AppDb.cs`.
- Models: `AppSetting.cs`, `Creditor.cs`, `ExtendedModels.cs`, `InventoryItem.cs`, and `Sale.cs`.
- Excel sync services: `ExcelSyncService.cs`, `ExcelSyncQueue.cs`, and `ExcelSyncBackgroundService.cs`.
- Frontend: `index.html`, `wwwroot/index.html`, `wwwroot/index.css`, and `wwwroot/app.js`.

The project file identifies .NET 8 and package versions: BarcodeLib 3.1.5, EF Core SQLite/Tools 8.0.4, EPPlus 7.0.9, Photino.NET 4.0.16, and Swashbuckle.AspNetCore 6.6.2. The project is configured with `OutputType=WinExe`.

The beginning of `Program.cs` confirms a SQLite connection fallback of `Data Source=billing.db`, registration of the Excel sync queue/background service, Swagger services, and a CORS policy allowing any origin, method, and header. This is a review finding, not proof of an exploitable issue: endpoint authorization, environment-specific behavior, and full middleware ordering could not be verified because the large source response was truncated.

The deployment file-content API truncated large files (including `Program.cs`, `ExcelSyncService.cs`, frontend HTML/JS/CSS) before their full contents could be examined. Small model files and the project file were readable. No database, workbook, log, or appsettings contents were fetched.

### Recovery conclusion
The deployment contains useful fragments of application source, but it is not a reliable or complete source handoff: the tree is truncated, source files are nested in a static output directory, and large files are truncated by the inspection response. Recover the original project folder or a source archive from the owner/developer before attempting a faithful build or port. Do not reconstruct missing code from the compiled deployment alone.
