# Orbit — The Student Atlas

Orbit is a student career workspace connecting Discover, Roadmap, Learn & Upskill, Build & Showcase, Opportunities, Professional Identity, Internships & Jobs, and an AI Career Agent. The Student Atlas design uses warm paper, mineral ink, chartreuse route markers, editorial headings and a shared route-compass identity.

This source package includes the complete React/TypeScript client, Express/tRPC server, shared validation and planning logic, database schema and migrations, assets, tests and project configuration. It does **not** include live credentials, private student records, a database backup, installed dependencies or generated build files.

## What's included

Separate **Sign in** and **Create account** screens continue through the existing real Manus OAuth flow. On the secure provider page, new students choose Sign up. New accounts complete the personal intake before their career route opens; existing accounts retain their private, versioned records. The public demo stays separate from account data.

Students can explore six starter career directions, build a skills roadmap, track project evidence, plan an opportunity-to-proof sprint and draft an interview story. Protected job search uses sourced Himalayas remote listings with location and freshness limits. Campus opportunities are clearly marked illustrative examples. AI coaching and optional voice transcription require the configured managed services and real authentication.

**Phone-number login is intentionally omitted, as requested.** There is no active Firebase dependency, OTP form or SMS sender.

## Requirements

Use Node.js 22 or newer and **pnpm 10.18.0**. This version was checked with Node.js 22.23.4. Internet access is needed to install dependencies and load external fonts or services; fallback fonts are provided.

After extracting the ZIP, open a terminal in the `orbit-final` folder containing `package.json` and run:

```sh
pnpm install --frozen-lockfile
pnpm dev
```

On Windows PowerShell, the development script's POSIX environment assignment is not supported. Use this equivalent startup instead:

```powershell
pnpm install --frozen-lockfile
$env:NODE_ENV = "development"
pnpm exec tsx watch server/_core/index.ts
```

The default port is 3000. For the public sample workspace, open **http://localhost:3000/demo** on the computer where you started the app. Do not open `client/index.html` directly: this application requires its development or production server.

## Local demo versus connected accounts

The public demo can be explored without live account credentials. Private account creation, cloud saving, protected job requests, AI coaching and speech transcription are not standalone offline services included in a ZIP.

In the original Manus-managed project, runtime settings are supplied by the platform. To run connected features elsewhere, provide your own authorized runtime settings and MySQL-compatible database, and ensure the authentication provider accepts your actual callback domain. Merely filling in invented values does not enable real authentication. Never commit live credentials or copy another project's signing secret.

The supplied `.env.example` lists expected variable names without any credentials. Copy it to `.env` only for your local server and populate values you are authorized to use. The Express entry point loads `.env`; the public configuration endpoint exposes only a fixed whitelist of browser-safe settings. Server keys and the database URL must remain private.

For a separately provisioned database, export its `DATABASE_URL` in your terminal before running:

```sh
pnpm db:migrate
```

This applies the checked-in schema migrations. Review the target first: migrations change that database. Do not point local experiments at a live student database. This design/signup update creates no additional migration and does not include or modify any student's data.

## Validation and production build

```sh
pnpm check
pnpm test
pnpm build
pnpm start
```

`pnpm check` runs strict TypeScript validation. `pnpm test` uses mocked providers and repositories. The final full suite passed **154 tests across 24 files**, and the production build succeeded. The existing Vite large-entry-chunk, platform-config script and third-party Zod annotation warnings remain non-blocking. These checks are not a rendered visual or complete accessibility audit; real sign-in, mobile rendering, assistive technology and microphone permissions still need an interactive trial in the intended environment.

The supplied `pnpm start` script uses POSIX syntax. On Windows PowerShell, after building, use:

```powershell
$env:NODE_ENV = "production"
node dist/index.js
```

`pnpm build` creates `dist/public/` and `dist/index.js`. `pnpm start` serves them using the configured runtime environment. A source ZIP or successful local build does not publish the website.

## Project layout

- `client/src/pages/`: account entry, workspace and student intake.
- `client/src/components/`: the connected career views, jobs, text/voice assistant and proof tools.
- `client/src/theme.css`: shared Student Atlas palette, typography, states and portal styling.
- `client/src/lib/` and `shared/`: planning, evidence, voice-intent and bounded state logic.
- `server/`: authenticated APIs, account-owned storage, sourced jobs, coaching and transcription.
- `drizzle/`: schema and additive migration history; no student-data export.
- `docs/`: authentication boundaries and job-source documentation.
- `TODO.md` and `plan.md`: implementation scope and recorded validation evidence.

Career guidance is a starting point to test, not an aptitude certification, hiring prediction or job guarantee. Downloadable account JSON is a separate user-initiated data copy; cloud saving is not independent archival backup.
