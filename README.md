# PayRole

PayRole is a Philippine-first HRIS for SMEs. This repository is an active product prototype: it contains a Next.js web application, route-handler-backed demo APIs, an OpenAPI contract, an initial database schema, and synthetic seed data. It is not a production-ready HRIS; production infrastructure and several backend services described in the design documents are not implemented here.

## Get started

See the [local development guide](docs/08-guides/local-development.md) for prerequisites, setup, tests, and seed-data commands.

Quick start:

```powershell
Set-Location apps\web
npm ci
npm run dev
```

The web app is available at `http://localhost:3100`.

## Repository map

| Path | Purpose |
|---|---|
| [apps/web](apps/web/) | Next.js application, API route handlers, OpenAPI contract, and tests |
| [db/schema](db/schema/) | Initial database schema subset |
| [db/seed](db/seed/) | Synthetic data generator and verifier |
| [docs](docs/README.md) | Documentation index, reading paths, and documentation governance |

## Documentation

Start at the [documentation index](docs/README.md). It distinguishes implemented behavior from target architecture and planning material. For running code, the source and tests are authoritative; design documents describe intent and must be reconciled with implementation before being treated as as-built documentation.

> **Data safety:** seed data is synthetic and statutory values are placeholders. Do not load seed data into production or treat unverified legal values in the documentation as legal advice.
