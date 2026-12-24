# Agent instructions

Before working, read README.md, VERSION, CHANGELOG.md, docs/AI_CONTEXT.md, docs/PROJECT_STATUS.md, docs/ROADMAP.md, and docs/DEPLOYMENT.md.

## Non-negotiable safeguards
- The current production website (https://nalandamatchingcentre.vercel.app/) must remain untouched unless the user explicitly authorizes a production change.
- Do not change Vercel project settings, domains, environment variables, production aliases, or deployments as part of routine app development.
- Do not assume the existing repository's contents, framework, backend, database, or deployment architecture. Audit the actual source first.
- Preserve the existing login gate. Do not introduce public sign-up.
- Preserve the hostel-discount section, its styling, and its behavior.
- Do not claim tests, builds, uploads, or deployments succeeded unless they were actually run and verified.

## Working process
1. Inspect the repository and identify the real source of the existing website before proposing migrations.
2. Record architecture decisions and their rationale in docs/AI_CONTEXT.md.
3. Keep VERSION and CHANGELOG.md current for meaningful releases.
4. Update docs/PROJECT_STATUS.md after each substantial work session, including completed work, tests, blockers, and next steps.
5. Update docs/ROADMAP.md when priorities or milestones change.
6. Keep setup, build, test, and release instructions accurate.
7. Prefer small, reviewable changes and verify them before committing.
8. For changes affecting login, discounts, data access, or deployment, explain the risk and validation performed.

## Handoff
At the start of a new session, read the documentation listed above and continue from the recorded next steps. Never restart planning from scratch when project context is already documented.
