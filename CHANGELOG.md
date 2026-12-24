# Changelog

All notable project changes are recorded here.

## [0.1.0] - 2026-12-24
- Initialized project documentation and AI handoff.
- Recorded cross-platform goals and production-site safety constraints.
- No application source or production deployment settings changed.

## Unreleased — 2026-12-24
- Inspected Vercel project and deployment metadata; deployment source is a direct upload, not a Git-linked deployment.
- Inspected deployment file tree and selected source files read-only.
- Identified .NET 8 ASP.NET Core, Photino.NET, EF Core SQLite, EPPlus, and vanilla JavaScript.
- Flagged database/export artifacts in static output for exposure verification; contents were not opened.
- Documented source-recovery and security-audit priorities.
- Checked active Vercel firewall configuration: no custom rules are configured.
- Attempted metadata-only checks for candidate static artifacts; outbound network failure prevented verification, so public exposure remains unknown.
- Vercel Security Review query returned 404; no conclusion about findings can be drawn.
