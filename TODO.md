# TODO — Orbit

## Career discovery — “Where should I start?”

- [x] Provide a Discover view that helps a student explore possible career paths and identify a starting point.
- [x] Show the demo student's interests and strengths as editable-looking but clearly illustrative profile signals; changing the student's in-app direction updates the central route and Career Agent context.

## Adaptive roadmap — “What's next?”

- [x] Provide an adaptive Roadmap view that turns a career goal into prioritized next steps and tracks progress.
- [x] Show the eight connected career waypoints, a specific next action, a visible progress indicator, and completion updates that persist in the browser for the demo.

## Learning and upskilling — “What should I learn?”

- [x] Provide a Learn & Upskill view that recommends skills and learning actions relevant to the student's direction.
- [x] Visibly connect at least one suggested skill to a roadmap step and a project proof point.

## Build and showcase — “What can I create?”

- [x] Provide a Build & Showcase view that helps students create and present projects demonstrating their skills.
- [x] Show an illustrative project gallery and support adding a project card in the demo.

## Opportunities — “Where can I participate?”

- [x] Provide an Opportunities view that surfaces relevant activities students can participate in.
- [x] Provide at least one usable category filter and a saved/unsaved interaction; label the opportunity records as illustrative sample content, not verified live listings.

## Professional identity — “How do I present myself?”

- [x] Provide a Professional Identity view that helps students shape how they present themselves.
- [x] Show a coherent demo profile preview with a short headline, about copy, skill signals, and portfolio links that connect to the selected career direction.

## Internships and jobs — “How do I get selected?”

- [x] Provide an Internships & Jobs view that helps students work toward applications and selection.
- [x] Show illustrative role-readiness and application-preparation actions without claiming to fetch live jobs or guarantee selection.

## AI Career Agent — “Make everything connected.”

- [x] Provide an AI Career Agent that uses the student's career context across the ecosystem and suggests personalized actions.
- [x] Make a server-side AI request only after the student submits a prompt; show the prompt, a pending state, the response, and a recoverable error if the service is unavailable.
- [x] Never expose project AI credentials in the browser and avoid sending sensitive personal information in the seeded demo context.

## Distinctive, usable application experience

- [x] Make all eight blocks reachable through a clear, responsive in-app navigation and preserve the selected section.
- [x] Deliver the selected Field Notes art direction: warm paper, graphite type, evergreen direction cues, restrained persimmon signal color, editorial typography, waypoint/orbit motif, and an asymmetric workspace instead of generic gradient dashboard tiles.
- [x] Use the selected editorial student-work image only on the featured opportunity story card; provide descriptive alt text and keep the rest of the UI image-light.
- [x] Support desktop and narrow mobile layouts, keyboard-operable controls, visible focus, and reduced-motion preferences.
- [x] Serve a source-aligned `/manus-routes.json` manifest before the dev server starts; with one in-app view route, list `/` only.
- [x] Keep sample career data explicitly illustrative, implement browser-local demo persistence, and avoid representing the prototype as production-ready or connected to verified external listings.

## Initial demo implementation evidence (historical)

TypeScript checks and production builds pass. HTTP requests confirm the application health endpoint, source module, image/logo assets, and JSON route manifest are served. One small live `/api/career/coach` request returned HTTP 200 with a relevant, practical response. Subsequent tests mock upstream AI calls. A read-only source review found no blocking issues; its confirmed gaps were addressed: richer interests/saved-opportunity/project evidence is included in the bounded agent context; project creation advances a dedicated build milestone, separately from story practice; mobile navigation moves focus into the drawer, traps Tab while open, exposes expanded state, supports Escape, and makes hidden navigation inert; secondary text colors were corrected using measured contrast ratios. The AI chat is lazy-loaded so the heavier markdown renderer is not part of the initial workspace bundle. No browser/screenshot testing was performed. The app remains a browser-local hackathon demo, not a verified live career or job service.

## Professional hackathon-ready redesign

- [x] Improve the theme into a professional next-level visual system while preserving a distinctive identity rather than a generic AI theme.
- [x] Explain each of the eight student options with a short plain-language label, an understandable purpose, and a clear next action; retain every original building block.
- [x] Add Proof Passport that links claimed skills to actual project evidence and makes unproven skills clearly distinguishable from evidence-linked skills. Do not imply external certification.
- [x] Add understandable opportunity-fit explanations without claiming verified live opportunities or guaranteed results.

## Real login, student privacy, and cloud-backed data

- [x] Add a branded login page using real account authentication and keep the logged-out state until sign-in succeeds; do not use fake login or a development bypass.
- [x] Store each authenticated student's career profile, direction, interests, projects, completions, and saved opportunities privately in the managed database, with server-side ownership checks derived from the session.
- [x] Load cloud data before automatic saving; debounce and serialize writes, handle stale-version conflicts without silently overwriting another device, and visibly show pending/saving/saved/error states and retry.
- [x] Provide a downloadable JSON account-data copy; distinguish cloud saving from independent archival backup.
- [x] Keep public demo data separate from private account data, start new accounts without invented projects, and avoid persisting signed-in private career data in browser localStorage.
- [x] Allow the student to edit their actual displayed name, professional headline, about text, and weekly study hours; derive the initial name from their authenticated identity.
- [x] Clear private client cache/state when signing out and protect private APIs independently of public project visibility.

## Voice assistant for student help

- [x] Add user-initiated push-to-talk voice capture with an explicit microphone permission request, a 45-second duration limit, a bounded upload size, and track cleanup on stop, cancellation, and unmount.
- [x] Use authenticated server-side speech transcription; state that audio is sent to the speech service and raw audio is not retained by the application.
- [x] Show an editable transcript for review before executing a local action or sending an AI question; require a separate click to confirm progress changes.
- [x] Help across the career journey with supported local navigation/project/progress intents or an explicit context-aware Career Agent question; never apply to jobs or contact employers.
- [x] Offer optional browser-read-aloud responses with readable text preserved, and handle unsupported browser, denied microphone, pending, timeout and service-error states with recovery.

## Upgrade delivery evidence

- [x] Use additive migrations, mocked auth/ownership/conflict/transcription tests, TypeScript/build checks and source/HTTP validation; avoid destructive database tests or live AI/speech batches.
- [x] Keep the source-aligned route manifest updated for `/`, `/login`, and `/demo`, preserve secure Preview-compatible sessions, and save the delivered upgrade as a checkpoint without claiming publication.

## Upgrade implementation evidence and boundaries

The professional upgrade retains all eight student blocks, adds nine clear workspace navigation choices including overview, and keeps the Field Notes editorial identity with an evergreen navigation rail and question-first screens. Student profiles are editable; five actual milestone flags replace the earlier decorative readiness percentage. Proof Passport links self-reported skill tags to submitted projects; opportunity-fit copy explains skill overlap and learning gaps. These are not externally verified credentials or live job listings.

The additive `0001_colossal_mysterio.sql` migration was applied to create the account-owned snapshot table. Tests use mocked repositories/providers and do not seed or inspect real student records. TypeScript and production build checks pass; all 45 mocked tests pass, covering existing platform/session behavior, per-user career ownership, initial/stale/concurrent revision conflicts, bounded state/exports, voice intents, student-only auth, multipart transcription, rate limiting and provider-body errors. HTTP confirms health, all three page paths, public assets and the actual JSON route manifest; private career reads, coaching and transcription return 401 without a session.

One small real `scribe_v2` provider call using a disposable synthetic WebM fixture returned HTTP 200 and the exact words “Open my roadmap.” It verified provider transport and supported audio format, not an authenticated browser microphone session. The earlier live coaching check is retained; subsequent checks mock AI/speech. No browser/screenshot testing, fake login, owner session fabrication, or private database validation writes were performed.

The read-only upgrade reviewer found two concrete issues, both addressed: initial cloud-load failures now keep editing, voice and data downloads unavailable until the real record loads; transcription rejects cron/non-student identities. Further integration hardening retains conflict locks, waits for an authoritative first fetch, clears the account query cache on unmount, ignores stale voice permission/transcription replies, cancels discarded requests, and includes the editable profile in voice coaching. Real interactive sign-in and device microphone permission/read-aloud still need the student's Preview trial before the hackathon. Autosaving is not independent archival recovery; downloadable JSON copies have no built-in import UI. Opportunity records remain examples. The build's markdown-renderer chunk warning is non-blocking and chat/voice remain lazy-loaded. Publication is not requested; auto-publish remains off.

## Premium theme and faculty-evaluation pass

- [x] Improve the theme with premium midnight teal, warm porcelain, patinated brass and restrained copper, using reusable semantic palette tokens rather than a generic AI gradient.
- [x] Improve code quality and problem alignment by sharing real next-waypoint logic across the roadmap and journey, preserving all eight student career blocks and distinguishing actual progress from illustrative content.
- [x] Strengthen privacy and security: reduce general request parsing to 1 MiB, authenticate voice before its route-local 6 MiB parser, retain the 4 MiB decoded-audio cap, exclude account name and introduction from AI profile context, and disclose selected context sharing.
- [x] Improve accessibility through current-step semantics, distinct light/dark focus colors, reduced-motion and forced-color support, and measured contrast coverage for key palette pairings. This is not a claim of a full accessibility audit.
- [x] Strengthen testing with mounted cloud-hook scenarios for failed hydration, versioned debounce, serialized saves, conflicts/reload and private-cache cleanup, plus palette, shared-waypoint and voice parser/auth regression coverage.
- [x] Improve efficiency with a shared lightweight, safe Markdown renderer that removes unnecessary diagram and syntax-highlighting assets while retaining readable AI advice and lazy-loaded chat/voice.
- [x] Record final TypeScript, complete test-suite, formatting, production-build and source/HTTP evidence; keep publication disabled for checkpoint delivery.

## Premium-theme and evaluation-pass evidence

The final `pnpm check` passes with test files included in strict TypeScript checking. `pnpm test` passes all 78 tests across 12 files; `pnpm build` succeeds and formatting/whitespace checks pass. Coverage includes 19 key palette contrast pairings plus a regression contract for dark overview-card labels, five mounted cloud-hook lifecycle scenarios, five safe-Markdown rendering cases, full-progress waypoint selection, strict AI profile minimization, and authenticated-first bounded voice parsing. Palette tests and source review are not a complete rendered accessibility audit.

The read-only reviewer identified inherited low-contrast labels on the new dark overview card, a completed Jobs block still being recommended at full progress, and incomplete AI context notices. These were corrected with light-token descendant overrides and inverse focus, Career Agent handoff after all five milestones, and explicit disclosure of professional headline and saved sample opportunities. Name and free-form introduction are excluded from automatic profile context; user-written questions, headline or evidence can still contain identifying details, so the interface warns against sensitive content rather than promising anonymity.

Replacing Streamdown's unused diagram and syntax-highlighting machinery with shared `SafeMarkdown` reduced emitted JavaScript from 14,091,890 bytes across 350 assets to 828,248 bytes across four assets: a 94.12% reduction in total generated JS, not a measured 94% improvement in initial page loading. Chat and voice remain lazy-loaded. Markdown preserves semantic headings/lists/tables and safe HTTP(S) references while omitting raw HTML and remote images. Tables remain keyboard-scrollable. The approximately 628 kB initial entry still produces a non-blocking Vite chunk-size warning; third-party Zod annotation warnings and the existing Vite plugin peer warning remain.

`pnpm audit --prod --json` reported zero known runtime dependency advisories at this check; this does not establish that the app is free of vulnerabilities. HTTP checks confirm health, `/`, `/login`, `/demo`, the actual JSON route manifest and the served premium theme. Private career reads, coaching and the actual `/api/career/transcribe` path return 401 without a session; even malformed transcription JSON is rejected by authentication before parsing. No real student records were read or written, no live AI/speech batches were run, and no browser or screenshot inspection was performed during this pass. Real sign-in, cross-browser microphone permission/read-aloud, mobile rendering and assistive-technology behavior still need a Preview trial. Auto-publish remains off; this delivery is a source checkpoint, not publication.

## Competition differentiator — evidence-driven student journey

- [x] Launch an Opportunity-to-Proof Sprint from an opportunity detail or the Opportunities view; connect Discover, Roadmap, Learn & Upskill, Build & Showcase, Opportunities, Professional Identity, Internships & Jobs and the AI Career Agent with actionable links.
- [x] Derive the sprint from the current student state. Distinguish career-path overlap from self-reported project skill evidence, exclude the seeded sample project from personal evidence, and disclose that a completed general practice exercise does not identify the exact opportunity skill practiced.
- [x] Label the target as illustrative, not a verified live opportunity. Keep its planning target session-only; saving an example is a separate explicit action and is not registration or application. Do not infer eligibility, credentials or hiring probability.
- [x] Add a Proof-to-Interview Studio in Jobs using the student's selected project and required student-written need/problem, contribution, decision and evidence. Structure facts locally without inventing metrics or assuming why a project began; provide copy and text download.
- [x] Keep story text out of the account record; generating a draft marks only the existing story-drafting progress flag, not interview practice. Optional AI critique prefills the Agent; the draft is sent only after the student reviews and submits the prompt. Warn students to remove sensitive details.
- [x] Record final TypeScript, full-suite, production-build, formatting, whitespace and HTTP route/private-API evidence for this checkpoint; keep auto-publication disabled.

The read-only implementation review found the original story template implied why a project was chosen, the learning status could sound target-skill-specific, and the AI notice did not distinguish prefilling from submission. Neutral “Need or problem:” wording and explicit learning/AI disclosures address those findings; regressions cover the stated boundaries. The sprint adds no persistence schema, migration or new backend integration.

## Competition-feature validation evidence

`pnpm check` passes, `pnpm test` passes all 96 tests across 16 files, and `pnpm build` succeeds. The changed source, tests and documents pass Prettier checks and `git diff --check`. New coverage includes all eight sprint blocks, alternate career paths, separation of path overlap from project tags, seeded-evidence exclusion, general learning-flag semantics, explicit save/Agent callbacks, required story facts, no invented metrics or causal rationale, demo warnings, and the two-step AI critique disclosure. Source tracing confirms `onAskAgent` only prefills and navigates; the existing chat sends to the coaching endpoint on form submission. The story studio is lazy-loaded into an approximately 12 kB minified JavaScript chunk; the approximately 640 kB main entry retains the non-blocking Vite large-chunk warning. Existing platform-script and third-party Zod annotation warnings also remain.

Read-only HTTP checks pass for `/api/health`, `/`, `/login`, `/demo`, the actual JSON `/manus-routes.json` manifest and the served sprint/studio source modules. Private career reads, coaching and `/api/career/transcribe` return 401 without a session; malformed transcription JSON is also rejected by authentication first. A feature-module marker initially used incorrect capitalization; checking the actual heading corrected the smoke assertion without changing the app. No real student records were read or written, no migrations were applied, and no live AI/speech calls or browser/screenshot inspection were used during this feature pass. Real sign-in, mobile rendering, assistive-technology behavior and device microphone permission/read-aloud still require a Preview trial before the hackathon. The current project configuration confirms `publishing.auto_publish` is false; checkpointing is not publication.

## Goal-led onboarding and career map

- [x] Make the pre-login story feel personal and motivating with a temporary, interactive preview of a student's possible career direction and interests; do not save or transmit those preview choices as profile data.
- [x] After real sign-in and successful cloud hydration, show a separate first-login onboarding page to new accounts only. Existing accounts with an older career snapshot must continue directly into the workspace; failed or invalid hydration must not create an empty saved record or bypass the current private-data lock.
- [x] Let students choose a supported career goal or ask Orbit to suggest a starting direction from their selected interests. Gather a few planning details needed for useful guidance: study stage, weekly time, preferred country and near-term goal such as exploration, portfolio, internship or first job. Reuse existing direction, interests and weekly-hours fields; bound any new private onboarding state and retain validation for legacy snapshots.
- [x] Give a clear, editable path from starting point to first work: explain which chosen interests informed the suggested field, show starter skills, propose a realistic first exercise and project, and connect learning, evidence, profile preparation, internships/jobs and all eight existing career blocks. Label the mapping as guidance to test, not a personality/aptitude result, probability of selection, or guaranteed outcome.
- [x] Allow students to revise their goal and preferences later without losing their existing progress or projects.

## Current field scope and job availability

- [x] Show real student-relevant job results filtered by the chosen career field, country, seniority and internship/entry-level type using a documented source; do not fabricate company names, vacancy counts, salaries or eligibility.
- [x] Fetch job data only from the protected application server. Send only bounded search parameters, not the student's name, profile, projects, account ID or free-form interests. Cache requests, bound response size/time, validate URLs and fields, and render listing descriptions as text rather than HTML.
- [x] For Himalayas listings, show source and refresh time, location restrictions, role level/type, salary only when the source supplies it, the source job link, and the exact application link returned by the provider. Hide expired listings and say that results reflect one remote-job source, not the whole local market; a zero-result search does not mean a field has no demand.
- [x] Provide the official India National Career Service portal as the local/on-site search path; do not pretend its site is an integrated live feed. Keep global employer-survey trends, Indian career-role catalogs, and today's listings clearly separate with citations, dates and scope labels.
- [x] Test explainable recommendation rules, first-login versus legacy-account routing, persistence and account isolation, mocked job filters/cache/errors/expired listings, source attribution and links, empty states, current route manifest, strict TypeScript, full tests, production build, formatting, whitespace and HTTP behavior; checkpoint without publishing.

## Goal-led student journey validation evidence

The aspiration-led sign-in preview supports six starter fields and holds choices in component memory only. A separate authenticated `/onboarding` page collects interests, study stage, near-term goal, weekly hours and country. The intake is shown automatically only after a validated new-account null snapshot loads; legacy saved snapshots do not get forced through it. One mounted Home state owner spans root and intake, local draft answers are saved only after explicit final submission, and the existing revisioned account-save path remains authoritative. Existing students can revisit the plan without losing projects or unrelated progress.

The shared six-path catalog drives Discover explanations, starter skills, exercises, projects, roadmap phases and voice skills. Interest matches are transparent curated guidance, not aptitude percentages or hiring predictions. Optional submitted planning preferences inform chat and voice only on an explicit coaching request, with updated context disclosure. All eight original blocks, Opportunity-to-Proof Sprint and Proof-to-Interview Studio remain connected.

The protected server-side Himalayas adapter accepts only allowlisted field/country/type filters, uses entry-level page-one results, bounds time and response bytes, shares identical in-flight requests, and caches for up to six hours. It preserves safe provider application links exactly, validates and removes expired listings, and excludes unknown expiry or unsafe rows. The UI additionally removes listings when their expiry passes without network polling. Page counts describe only visible unexpired source results, not a complete market count. Visible attribution, retrieval time, cache/eligibility limits and separate WEF, India Skills Report, DGE and NCS links distinguish global surveys, candidate/hiring-intent data, occupation information and local-search portals from live vacancies. A live public-source request verified transport and shape, not employer accuracy or student eligibility.

Final `pnpm check`, `pnpm test` (139 tests across 23 files), `pnpm build`, changed-file Prettier checks and `git diff --check` pass. New regression coverage includes ephemeral preview choices, intake submission/cancellation/no-match wording, heading focus, account changes and invalid hydration, exact apply links, empty/error/demo job states, local expiry removal, source filters/cache/auth/URLs and readable intake labels. The read-only review found no authentication, isolation, hydration-lock or route-lifetime blocker. Its confirmed focus indicator, no-match label and missing context-link issues were corrected and targeted tests passed.

Read-only HTTP checks return 200 for health, all four pages, the actual four-route JSON manifest, logo and new source modules; private career reads, jobs search, coaching and transcription return 401 without a session. No private student records were read or written, no new database migration was needed, and no live AI/speech batches or browser/screenshot inspection was used. Actual sign-in, visual/mobile rendering, assistive-technology and microphone behavior still require a Preview trial. The existing platform-config/Zod and approximately 685 kB entry-chunk build warnings remain non-blocking. Publication remains disabled; this upgrade is saved as a source checkpoint, not a public release.

## Latest request — account creation, phone sign-in, and unique app identity

- [x] Add an explicit, easy-to-find **Create account / Sign up** option alongside sign-in. Keep existing secure Manus OAuth and account sessions working, and let new students create an account through the real provider flow; do not add fake login or undocumented OAuth parameters.
- [x] Follow the latest instruction, “ok then leave phone num login”: defer phone-number login entirely. Remove the unfinished Firebase UI, SDK dependency, verifier, identity table and related account-linking changes. Do not collect a phone number, send SMS, leave a nonfunctional phone login button, request further provider setup, or change existing Manus account/session behavior. No Firebase settings were provided and no migration was generated or applied. Preserve the earlier provider research in `docs/authentication.md` for a future explicitly requested integration.
- [x] Convert the total app into one unique, professional style. Apply the selected Student Atlas visual identity consistently to sign-in/sign-up, intake, navigation, all eight career blocks, overview, opportunities, internships/jobs, the AI agent and voice assistant, sprint/story tools, dialogs, and mobile layouts—not only the landing page or palette.
- [x] Keep the career journey, private account data, onboarding, sourced job listings, voice controls, accessibility, responsive layouts, and existing Manus account session behavior intact while restyling.

## Student Atlas and explicit account entry evidence

The new `/signup` screen explains the real provider signup step, shows the route from account creation to direction and first step, and links clearly back to Sign in. Both entry screens use the established `startLogin` flow; no password form, pretend account creation or undocumented OAuth parameter was added. Route tests cover an unauthenticated student, an existing account returning from signup, pending/error states and the single shared workspace lifetime. The route manifest now contains exactly `/`, `/login`, `/signup`, `/onboarding` and `/demo`.

The Student Atlas identity uses warm paper, mineral ink, chartreuse route markers, Space Grotesk/Instrument Serif/IBM Plex Mono, numbered routes and a new compass mark. Theme scope reaches the actual account-screen root, standalone intake, workspace and portalled dialogs/toasts. Lazy-loaded voice and story tools, live jobs, career planning and sprint styles use semantic tokens. Source-style regressions cover palette pairings, dark-card labels, login/portal scoping, focus and legacy-font replacement. These are source and contrast checks, not a rendered visual or complete accessibility audit.

Final `pnpm check`, the full `pnpm test` suite (**154 tests across 24 files**), `pnpm build`, changed-file Prettier checks including SVG with the HTML parser, and `git diff --check` pass. The existing platform-config script, Zod annotations and approximately 687 kB main-entry chunk warnings remain non-blocking. Read-only HTTP requests return 200 for health, all five page paths, the exact JSON route manifest and new assets/styles; private career reads, jobs, coaching and transcription return 401 without a session, including malformed transcription JSON rejected before parsing.

Phone login is omitted following the user's later instruction. The server, database schema, existing migrations, authentication headers, logout path and dependency declarations are unchanged from the previous checkpoint. No student records were read or written, no new migration was generated/applied, no Firebase settings were saved, and no live SMS/AI/speech calls or browser/screenshot testing were performed. Actual sign-in, mobile rendering, assistive technology and microphone behavior still need a trial in the intended environment.

The requested source ZIP includes an updated README and a blank `.env.example`, not live credentials, installed dependencies, generated builds or a private database copy. Full connected features outside Manus require authorized runtime services and a separately configured database. Automatic publication remains disabled; a source export/checkpoint is not publication.

The final read-only integration review found no blockers in account access, private-state ownership, hydration/intake routing, route-manifest coverage or theme/portal wiring. Its two minor findings were addressed: the latest-request statuses are now current, and a focused regression asserts the global reduced-motion safeguards for elements and pseudo-elements.
