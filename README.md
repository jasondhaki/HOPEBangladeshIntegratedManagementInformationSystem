# HB-IMIS

An integrated management information system for HOPE Worldwide Bangladesh. It is planned to bring the organisation's education, school health and vocational training programmes, along with its HR, finance and reporting, into one system.

**Status:** in progress. The foundations are in place, and the programme modules come next.

## What works now

- App shell with navigation for every planned module
- Shared data table and form components
- Local Supabase database with migration and seed scripts
- Unit, end-to-end and database policy test setup
- Continuous integration on GitHub Actions

## How it is designed

- **One central database**, so reports can cover every project
- **One record per beneficiary**, linked to by each programme instead of copied
- **Access rules enforced in the database**, not only in the interface
- **An audit trail** for changes to important records
- **English and Bangla** interface

## Tech stack

| Part | Tool |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Interface | Tailwind CSS, shadcn/ui, TanStack Table |
| Database | PostgreSQL on Supabase, Drizzle ORM |
| Forms and validation | React Hook Form, Zod |
| Testing | Vitest, Playwright, pgTAP |

## Getting started

You need Node.js 20 to 22, pnpm and Docker.

```bash
git clone https://github.com/jasondhaki/HOPEBangladeshIntegratedManagementInformationSystem.git
cd HOPEBangladeshIntegratedManagementInformationSystem
pnpm install
pnpm supabase start
```

Copy `.env.example` to `.env.local` and fill in the keys shown by `pnpm supabase status`. Then:

```bash
pnpm db:migrate
pnpm db:seed
pnpm dev
```

## Commands

| Command | What it does |
| --- | --- |
| `pnpm typecheck` | Check types |
| `pnpm lint` | Check code style |
| `pnpm test` | Unit tests |
| `pnpm test:rls` | Database access rule tests |
| `pnpm test:e2e` | End-to-end tests |

## Documentation

- [Specification](docs/SPEC.md)
- [Build plan](docs/BUILD_PLAN.md)
- [Task list](docs/TASKS.md)
