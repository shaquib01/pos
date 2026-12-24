# Nalanda Matching Centre

Cross-platform application project associated with Nalanda Matching Centre.

## Project status
The production deployment at https://nalandamatchingcentre.vercel.app/ has been inspected at the Vercel deployment-metadata and artifact-tree level. It is a direct-upload deployment, not currently connected to a Git repository. The deployment contains a .NET 8 GarmentPOS application. The original source repository has not yet been located or recovered.

The production website and Vercel settings remain untouched.

## Goals and constraints
- Target web/PWA, Android, iOS, Windows, macOS, and Linux.
- Preserve the existing login gate; do not add public sign-up.
- Preserve the hostel-discount section and its styling/functionality if it is part of the intended product; its presence in the inspected GarmentPOS artifact is not yet verified.
- Keep authenticated data out of unsafe shared caches.
- Develop separately and require explicit approval before production changes.

## Initial technical observations
- .NET 8 ASP.NET Core Web SDK project.
- Photino.NET desktop integration is referenced.
- Entity Framework Core with SQLite is referenced.
- EPPlus is referenced for Excel export/synchronization.
- The deployed UI includes a vanilla JavaScript frontend and identifies itself as GarmentPOS – Retail Billing & Inventory.
- The Vercel deployment artifact tree includes database and spreadsheet export artifacts. Their contents were deliberately not opened. Treat this as a potential sensitive-data exposure until access is checked and the build artifact is cleaned.

See [initial audit](docs/INITIAL_AUDIT.md) before implementation.

## Documentation
- [AI context](docs/AI_CONTEXT.md)
- [Current status](docs/PROJECT_STATUS.md)
- [Initial audit](docs/INITIAL_AUDIT.md)
- [Roadmap](docs/ROADMAP.md)
- [Deployment safeguards](docs/DEPLOYMENT.md)
- [Changelog](CHANGELOG.md)
- [Agent instructions](AGENTS.md)
