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