# Local development

This guide covers the tools and commands currently present in the repository. The web application is under `apps/web`; the seed-data utilities are independent under `db/seed`. There is no root-level workspace, migration command, backend service, or Docker Compose setup.

## Prerequisites

- Node.js compatible with the versions required by the package dependencies.
- npm (the web app has a committed `package-lock.json`).
- Microsoft Edge for the current Playwright configuration, unless `PW_CHANNEL` is set to another installed browser channel.

## Run the web app

From the repository root in PowerShell:

```powershell
Set-Location apps\web
npm ci
npm run dev
```

Open `http://localhost:3100`. The app includes Next.js route handlers used by the prototype; these are not a separately deployed production API.

## Validate the web app

Run commands from `apps/web`:

| Task | Command |
|---|---|
| Type-check | `npm run typecheck` |
| Unit tests | `npm test` |
| Production build | `npm run build` |
| Browser tests | `npm run e2e` |
| Regenerate API types from OpenAPI | `npm run api:types` |

The browser-test configuration starts the built app with `next start`. Build first with `npm run build`; the configured browser channel must be installed. Use `PW_CHANNEL` to select another installed Playwright browser channel.

## Generate and verify seed data

The seed tools have their own package and dependencies. From the repository root:

```powershell
Set-Location db\seed
npm install
npm run generate
npm run verify
```

`generate` rewrites `seed.sql` and `people.json`; make source changes in `generate.mjs`, not in generated files. `verify` loads the schema and seed into in-memory PostgreSQL and checks data invariants. See the [seed data guide](../../db/seed/README.md) for safety limits and supported use.

## Data safety

- Use synthetic data only. Never copy production or customer data into a local environment, tests, screenshots, or seed files.
- The seed contains placeholder statutory rule sets with no rates. It is not for production.
- Do not commit credentials or real environment files.

## Troubleshooting

- If the app does not start, confirm the working directory is `apps/web` and `npm ci` completed.
- If browser tests cannot launch, confirm the selected browser channel is installed or set `PW_CHANNEL` to an installed channel.
- If seed verification fails, regenerate the seed from `generate.mjs` and inspect the reported invariant; do not edit generated SQL to bypass a check.
