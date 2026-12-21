> **Current database status — 21 December 2026:** Production has been migrated from Aiven MySQL to TiDB Cloud Serverless. The active database is `schoolglass_migration` on port `4000`, with verified TLS and a restricted TiDB runtime account ending in `.sg_runtime`. Aiven-specific steps in older dated entries below describe the previous hosting arrangement and are historical; do not reuse their credentials, CA files or connection settings.

# Work log

## Render Linux build fix (2026-10-12)

User's first Render build failed on missing @rollup/rollup-linux-x64-gnu. The Windows-generated lockfile omitted Linux Rollup/esbuild optional package records. Added exact matching native packages as root optional dependencies, preserving the locked tool versions and npm ci workflow. Verified native/tool version alignment, local production build and an isolated Linux Node 24 container running the exact npm ci --include=dev && npm run build command; zero dependency audit vulnerabilities. No application data, cloud credentials or provider settings changed. Manual deployment of the latest commit is required in Render.

## Verified Aiven/R2 migration (2026-10-12)

With user-provided protected configuration and confirmation that local writers were stopped, created and verified an encrypted 57-table/five-file backup. Confirmed Aiven verified TLS and an empty target. Corrected cloud import to compare migration versions rather than installation timestamps and omit only virtual/stored generated columns during inserts. Added two regression tests. Imported and checksum-verified 486 rows, revoked remote sessions, and retained all local data. Five private R2 files verified twice by SHA-256. Created a dedicated randomly named runtime account without database DDL and saved its credentials only in ignored apps/api/data/render-runtime.env. Production preflight and real restricted-account/R2 checks passed; three schools and 34 users present. R2 budget records 915556 reserved bytes, five writes and 15 reads. No Render service or DNS changes made; user must replace runtime credentials in Render before deployment. Email remains disabled and hosted uploads explicitly unscanned.

## Authorized hosted unscanned uploads (2026-10-12)

Validation: all 71 API tests and production build passed after the policy/metadata changes. Existing local records and live provider configuration were not changed.

Checked free ClamAV resource requirements against Render Free; standard signatures are not a practical fit within 512 MB. Implemented explicitly authorized production `UPLOAD_SCAN_MODE=unscanned` without weakening default required/disabled policies or local-only mode protection. New upload metadata records unscanned status; resource branding, homework attachments, logo/gallery and family document paths accept authorized unscanned files with existing permission checks. Updated Render environment example and user notices. No live service settings or stored data changed. Added production-mode policy checks; documented how to disable uploads or enable real ClamAV later.

## Hosted storage implementation (2026-10-12)

Implemented explicit Render production profile, one trusted ingress hop, verified Aiven CA/hostname TLS and private R2 S3 adapter across resources, submissions, logos, gallery and document branding. Added independent MySQL budget transaction pool, durable byte/A/B reservations, no automatic resets/refunds, one SDK attempt, conditional UUID writes, bounded reads/timeouts and global pause. Runtime fails closed without initialized budget state. Added separate empty-target encrypted database import and checksum-verified file migration tools that retain local originals, plus exact render.env.example and RENDER-SETUP.md. No live cloud credentials used or local records changed. Hosted uploads remain disabled pending scanning; full cloud backup automation and real provider/header/grant acceptance remain outstanding.

Validation: full API suite 71/71, final targeted cloud/deployment tests 7/7, production build and isolated MySQL concurrency/restart/read-budget fixture passed. npm dependency audit reported zero vulnerabilities after installing the open-source AWS S3 client. File and cloud adapter tests use mocked providers; actual R2/Aiven/Render acceptance is not claimed.

## Cloud pilot deployment planning (2026-10-12)

Documented Render Free, Aiven Free MySQL and private R2 Standard setup, proposed global byte/operation caps, safe pause/resume and data-preserving migration. Distinguished planned cloud enforcement from existing per-school quotas. Verified official provider documentation, including Aiven power-off data-loss risk and Cloudflare free certificate depth limits. Added crawler opt-out via robots.txt, HTML meta and X-Robots-Tag, with deployment regression checks. Bot filtering reduces traffic but cannot guarantee zero scans or charges. No cloud resources provisioned, credentials changed or existing data deleted.

## Staff profiles and leave milestone (2026-10-09)

- Added Staff navigation for school leaders, teachers and supporting staff. Leadership manages school-scoped employment profiles; employees see only their own profile and leave history. Students have no access, and support sessions are read-only.
- Added reasoned leave requests, independent approval/rejection, own pending cancellation and leadership cancellation of another employee's approved leave. Request retries are idempotent; school transactions prevent overlapping requests and competing decisions. Decisions and profile edits retain transactional audit history.
- Added contained, padded cards with responsive profile fields, status/search filters and 15-request pagination. Leave does not change attendance, timetable assignments or payroll automatically.
- Added MySQL migration 7 with typed employment/leave fields, references, uniqueness and date/status/type constraints. Disposable database fixtures passed; existing records remain preserved.
- Validation: all 40 API tests and the production build passed. Browser automation still fails during initialization (missing kernel-assets path); interactive UI acceptance is explicitly unverified.
- Updated PLAN, README and STAFF-LEAVE.md. No paid services or new dependencies. Library catalog/lending is the next planned Phase 3 milestone.

## 2026-10-09 — fees and manual receipts

- Added the Fees tab for management and students, immutable class/year schedules, reviewed student assignment, fixed concessions and outstanding balances grouped by currency.
- Added ledger search and 20-row display pages with consistently padded forms and wrapping controls.
- Implemented integer minor-unit accounting, school-locked consistent reads/writes, request-key retry protection, duplicate assignment guards and concurrent overpayment prevention.
- Added manually recorded cash/bank/cheque payments, snapshot-based printable HTML receipts, escaped text and reasoned void corrections that retain original entries. No funds are transferred and no external payment service is connected.
- Added MySQL migration version 6 with typed tables, scoped financial references, student/schedule and request/receipt uniqueness, and amount constraints. Disposable MySQL verification passed.
- Validation: 39 API tests and production build passed; focused checks passed after final consistent-read and receipt-escaping changes. Browser automation still fails to initialize, so interactive visual/print verification remains unverified.
- Updated PLAN and added FEES.md. SMTP/scanning safe disabled states remain unchanged. Staff profiles and leave workflow are the next planned milestone.

## 2026-10-09 — student-record spacing correction

- Added a padded body with consistent vertical gaps to Admissions and student records. Aligned student labels/profile details, spaced wrapping action buttons, and corrected nested form/fieldset and checkbox layouts.
- Added narrow-screen stacked profile details and smaller card insets. Styles are scoped to the student-record card, preserving other layouts.
- Production build verified. Browser automation remains unavailable due to initialization failure, so interactive visual verification could not be performed.

## 2026-10-09 — admissions and student records

- Implemented submitted/reviewing/admitted/rejected/withdrawn admission workflow with reasoned audit history, school/class scope checks, duplicate email protection and terminal decision guards.
- Admission atomically creates the student account, profile, guardian links and enrollment history; undisclosed random credentials require activation through existing recovery. Concurrent admits create only one user; profile conflicts roll back every write.
- Added management-editable profiles and up to three authorized guardian contacts, student own-record visibility, historical guardian link retention and support-session write restrictions. Teachers/staff cannot read these private records. Parent login remains a later milestone.
- Added People student-record/admission controls, enrollment history, multiple guardian editing and consistent panel spacing. SMTP/scanner remain safely unconfigured.
- MySQL version 5 migration and disposable relational checks passed after restarting the existing localhost Docker MySQL container without replacing its volume. API suite and web build passed; browser automation failed to initialize, so interactive UI acceptance remains unverified.
- Added ADMISSIONS.md and updated Phase 3 plan. Development preview uses synthetic demo data; the ignored environment file was not changed.

## 2026-10-08 — initial web foundation

- Reviewed product scope; recorded roles, missing academic/operations modules, security requirements and web-first/mobile-later sequence.
- Created React/Vite and Express/MySQL npm workspace, local database Compose setup and optional ephemeral demo mode.
- Built Orbit visual design: responsive light workspace, orbital hero animation, role navigation, school switcher, forms and tables.
- Implemented organization/school onboarding, user/class creation, attendance, marks, printable results, resource links, notices and basic KPIs.
- Added server-side school/class scope enforcement and authorization regression tests.
- Documented unfinished production requirements including email reset delivery, real uploads, normalized schema and persistent sessions.
- GitHub remote was not present in the selected empty folder at inspection; do not claim changes have been pushed.

### Verification and additions

- Production React build passed.
- Eleven HTTP integration tests passed: tenancy, class access, mutations, notices, sessions, single-use reset, recovery hierarchy, file validation, authorized downloads and complete organization/school/principal/student onboarding.
- MySQL 8.4 initialized successfully; verified an audit record persisted across independent connections.
- Dependency audit reports zero known vulnerabilities after overriding shell-quote to patched 1.12.0.
- Browser verified director school switching, individual attendance/marks, teacher editable registers, calculated results, responsive layout and mobile navigation.
- Added local PDF/image uploads and protected downloads, administrator-assisted recovery, provisional result summaries, serving the React build through Node, and GitHub CI.
- Corrected focus styling and accessible form labels during browser verification; hidden mobile navigation is inert.
- Connected origin to `https://github.com/jatinsinghrautela/School-Management.git`; initial commit `bd4ec16` successfully pushed to main.
- Local secrets, uploaded files, node_modules and generated builds are ignored and excluded from Git.
- Added readable code formatting, an npm format command, and a saved dashboard screenshot. Final local test suite: 11 passed; production build passed; no known npm advisories.

## 2026-10-08 — Academic setup and published results

- Added academic years/current-year selection, grade/section classes, subjects and editable teacher assignments.
- Added exam schedules with editable maximum marks, weights, pass thresholds and grade bands.
- Attendance and exam registers now save atomically, with school transaction locks, stable IDs and transactional audit entries.
- Added complete-roster publication, immutable report versions, reasoned reopening and management-only archive history. Student access is restricted to own published results.
- Added responsive report cards and browser print layout; historical unconfigured marks remain available to staff.
- All 16 HTTP integration tests passed. MySQL rollback and three concurrent school transactions passed using disposable fixtures that were removed afterward.
- Browser verified setup dates, publication, correction and archive history. A 3:1 weighting produced 62.5%; correction produced a new 92.5% version while preserving the earlier result.
- Student visibility and 390px mobile report layout were checked; no page overflow. Saved `screenshots/report-card.png`.
- No paid integration or new dependency introduced. Dedicated PDF export, normalized migrations, terms/year rollover and persistent sessions remain open.

## 2026-10-08 — Glass design, independent schools and support mode

- Replaced displayed branding with the AI-coined working name NuvyraSchola, original SVG glyphs/favicon and original CSS decoration; removed external fonts and Lucide. Documented asset provenance and the limits of name-clearance claims.
- Added a seafoam/deep-green glass palette, translucent cards, limited navigation blur, subtle transform/opacity transitions and reduced-motion/mobile fallbacks.
- Organization assignment is optional. Independent accounts are constrained to one school and authorization still requires explicit membership.
- Added owner support sessions for existing school accounts, a required issue reason/live-data acknowledgment, 30-minute expiry, parent-session revocation, visible return control and owner-attributed audit events. Support mode blocks account-security mutations.
- All 17 integration tests passed, including independent-school isolation, support role restrictions, mutation attribution and parent logout revocation. Production build passed; no known dependency advisories after removing Lucide.
- Browser confirmed entry into the teacher workspace via support mode and its visible support banner. Further visual verification screenshots accompany this milestone.
- Final browser checks confirmed independent-school creation, support entry and return to the owner. The 390px overview had no horizontal page overflow. Saved glass-dashboard and support-session screenshots. JavaScript build output is 283.55 kB (85.26 kB gzip); this is a bundle check, not a low-end-device performance benchmark.

## 2026-10-08 — English title, transparent glass and account status

- Replaced the working title with Schoolglass Desk, configurable in `apps/web/src/brand.js`, and updated the original mark to a window motif. Naming remains a working choice rather than a claim of legal exclusivity.
- Reduced card opacity to visibly reveal background colors. Added modern styled native picker menus where supported, with keyboard/form-validation behavior retained and a rounded fallback elsewhere.
- Implemented audited account suspension/reactivation. Suspension revokes account sessions and reset tokens and blocks login/recovery/support entry. Management permissions retain school and leadership boundaries; owner/self suspension is blocked.
- All 17 integration tests passed with expanded account-status checks. Browser verified the styled dropdown, suspension/reactivation and 390px page width without overflow. Saved `screenshots/schoolglass-dashboard.png`.
- No paid services or dependencies added. Remaining account profile editing, invitation flows, durable sessions and other modules are still tracked separately.

## 2026-10-08 — Readability, reliable dialogs and profile editing

- Corrected overly transparent text surfaces and darkened secondary text. Kept decorative glass in navigation and background treatment; forms/report dialogs use stable opaque surfaces.
- Removed the content entrance transform that affected fixed-position academic popups. Added a shared dialog scroll lock, focus trap, focus restoration and Escape handling. Backdrops are consistently dimmed without blur; only dialog content scrolls.
- Added slow transform/opacity motion to decorative rings, stars, brand mark and small indicators. Reduced-motion preferences disable these; no text, table or popup moves continuously.
- Added management-authorized name/contact profile editing, transactional audit entries and field whitelisting. Login email, roles and memberships cannot be injected; school/leadership boundaries and support restrictions remain enforced.
- All 17 integration tests passed, including expanded profile validation and cross-school/privilege checks. Production build passed.
- Browser verified profile save, Tab cycling to the close control, background overflow hidden while open and restored afterward, an unblurred overlay, opaque form background and viewport-wide academic backdrop. A 390px academic dialog stayed within viewport bounds with internal scrolling; Escape restored the workspace.
- Saved `screenshots/readable-dialog.png` and refreshed the dashboard preview. Profile permissions/invitation flows and durable sessions remain tracked separately; no paid service added.

## 2026-10-08 — Weekly timetable

- Added year-linked recurring weekly periods and responsive daily schedule cards. Management can add, edit and cancel periods; readers remain class-scoped.
- Added school-transaction checks for class, teacher and room overlaps, valid time ranges and active subject-teacher assignments. Concurrent conflicting saves produce one success and one conflict; adjacent periods are valid.
- Teacher names are projected into authorized schedule records without exposing account contact details to students. Cancelled periods stay stored for history and are excluded from workspace views.
- All 18 integration tests and production build passed. Browser verification is recorded below. No dependency or paid service added.
- Date-specific substitutions, holidays, cross-school conflict coordination and publication approval are separate remaining work.
- Browser verified period creation with an assigned teacher and room, and a 390px timetable without horizontal overflow. Saved `screenshots/timetable.png`. Tests also explicitly cover cross-class teacher conflicts and case-insensitive room conflicts.

## 2026-10-08 — Homework submissions and teacher feedback

- Added text answers with preserved versions, own-submission visibility, teacher feedback history and revision requests. Reviewed work requires a teacher revision request before a new answer.
- Added transactional submission/review audit records, latest-version review enforcement, school/class permissions and validated due dates. Lateness uses the displayed end-of-day UTC policy; late answers are accepted.
- Restricted the timetable router guard to its own route prefix so downstream student/teacher routes work correctly.
- All 19 integration tests and the production build passed. Tests cover spoofed student fields, peer-answer privacy, cross-school/class access, late status, feedback history and revision gating.
- Browser verification covers student submission and teacher review; screenshots accompany this milestone. Text answers only: private student attachments, school timezone configuration, rubrics and reminders remain tracked work. No new dependency or paid integration added.
- Browser verified a student answer and teacher revision request with visible feedback history. The 390px dialog had no page overflow and background scrolling remained locked. Saved `screenshots/homework-feedback.png`.

## 2026-10-08 — Sidebar account visibility

- Reserved a non-shrinking sidebar footer for the signed-in user and logout. Navigation scrolls independently instead of pushing account controls below the window.
- Reduced decoration/header spacing for short windows and preserved full-size navigation buttons. Mobile drawers use the same viewport-height layout.
- Browser verified at 1280×600: profile remained within the viewport, while navigation scrolled (272px viewport / 402px content). Saved `screenshots/sidebar-short-window.png`. Production build passed.

## Account-access milestone (2026-10-08)

- Completed durable hashed session/recovery storage, mandatory temporary-password replacement, authenticated password changes, session listing and sign-out of other sessions.
- Added authorized role and school/class editing; authentication generations invalidate access after password, membership and status changes. Teaching dependencies and student academic history prevent unsafe reassignment.
- Added integration coverage for restart behavior, onboarding gates, permission limits, revocation and concurrent single-use recovery. Real MySQL security verification passed with disposable fixture cleanup.
- Phase 2 remains in progress: normalized SQL, enrollment rollover, calendar, imports/exports and email delivery remain separate work. No paid service or dependency added.
- Validation: 20 integration tests passed; production build passed; browser checks confirmed Security controls and the account access dialog. MySQL restart/revocation checks passed.

## School calendar milestone (2026-10-08)

- Added school calendar navigation, a monthly grid and agenda, all-day multi-day events, school-wide holidays and class/role targeting.
- Added management editing and cancellation with a retained reason and transactional audit writes. Students/teachers receive only entries allowed by their class and role; school access remains enforced by the API.
- 21 integration tests passed, including impossible dates, reversed ranges, unauthorized writes, cross-school/class access, audience filtering, editing and cancellation history. Production build passed.
- Calendar holidays do not yet change attendance or timetable rules. Substitutions, session attendance and the remaining Phase 2 items are still open. No paid services or dependencies added.
- Browser validation: created and edited a demo event, confirmed its October 15–16 range in the grid and agenda, and corrected a shared empty-state CSS rule that expanded leading blank days.

## Development blank-screen fix (2026-10-08)

- Diagnosed an empty cached Vite entry module after a file write; the saved source and production bundle remained intact.
- Invalidated the stale module and configured the development watcher to wait for writes to settle before reloading.
- Browser verified login rendering after recovery; production build passed.

## Yearly calendar Excel milestone (2026-10-08)

- Added default Sunday holidays and all/second-and-fourth/second-only/fourth-only/no Saturday options before template download on Timetable.
- Added formatted full-year .xlsx workbooks, management-only upload validation and review previews; application is atomic, audited, school-scoped and repeatable, preserving manual calendar entries.
- Added leap-year, weekend occurrence, workbook round-trip, wrong-school, missing/duplicate-date, formula, stale/expired preview and concurrent application coverage. All 24 tests passed; production build passed.
- ExcelJS is a free backend runtime dependency, with a patched UUID override; npm audit reports zero known vulnerabilities. Holidays still do not change attendance or weekly class periods.
- Browser verification completed: template download with 2nd/4th Saturdays and Sundays off, full 365-date upload preview and successful application of 76 synthetic holidays. Workbook layout rendered and checked with the bundled spreadsheet tool.

## Calendar location and public holidays (2026-10-08)

- Moved yearly Excel planning from Timetable to Calendar.
- Added Include/Exclude public-holiday preference and country/state/region selection, offline holiday generation and retained reference names when days off are excluded.
- Added verified India 2026 central gazetted dates after identifying gaps in the bundled dataset, with source/license attribution in Settings and the interface. Other-year/regional coverage limits are documented and shown to administrators.
- Kept legacy workbook imports compatible; added location validation, regional rules, substitute dates and include/exclude tests. 26 tests and production build passed; dependency audit reports zero known vulnerabilities.
- Browser verified the relocated Calendar tools, Karnataka selection, Include/Exclude dropdown and successful template download; saved `docs/screenshots/calendar-public-holidays.png`.

## Holiday-aware attendance milestone (2026-10-08)

- Connected active school-wide Calendar holidays to both attendance endpoints with school-locked transactional checks. Includes imported dates and inclusive multi-day closures; cancelled, other-school and ordinary event entries stay open.
- Added holiday notices and disabled saves in the register and single-record dialog. Historical rows are retained and labelled; dashboard percentages exclude records on active holidays and restore eligibility when closures are cancelled or edited.
- Added regression coverage for both write paths, date boundaries, atomic rejection without audit/record writes, role/tenant scope, imported closures and cancellation. All 27 tests and production build passed. The initial sandbox test run lacked localhost access; the authorized rerun passed.
- Browser verified both forms on a synthetic demo closure and re-enabled controls on a school day. Saved `docs/screenshots/attendance-calendar-rules.png`; behavior and remaining attendance work are described in ATTENDANCE.md.

## Attendance correction approvals (2026-10-08)

- Added reasoned requests and independent leadership approval/rejection. Both direct attendance write paths now reject changes to saved statuses; unchanged saves stay idempotent and batch failures roll back atomically.
- Added one-pending-request guards, role/class/school visibility, self-review prevention, stale-record and holiday checks, retained request/review history and transactional audit records.
- Added the correction form, leadership review controls and pending/all/approved/rejected filters. Existing register statuses are read-only, and Mark all present only fills unrecorded students.
- Updated authorization/holiday regressions and added correction tests for bypass attempts, injected fields, concurrent reviews, stale records, closure conflicts and historical visibility. All 28 tests and production build passed.
- Browser verified teacher submission, unchanged attendance while pending, independent principal approval, updated register/dashboard and retained review history. Saved `docs/screenshots/attendance-correction-approval.png`; final form styling and disabled no-op register actions were also checked.

## Attendance card spacing fix (2026-10-08)

- Added 24px above the corrections card so it no longer touches the attendance history card. Browser measured the gap and saved `docs/screenshots/attendance-card-spacing.png`; production build passed.

## Complete Phase 2 implementation (2026-10-08)

- Added versioned relational migration, typed core tables, membership junctions, unique registers, mark/date checks and school-scoped foreign keys. Legacy records remain a backup. Indexed auth reads and READ COMMITTED transactions preserve concurrent credential generations during reviewed promotion.
- Added terms, initial enrollment history, single-use roster previews/promotions, Daily plus configurable attendance sessions, and preservation of own approved historical report access after promotion.
- Added snapshot-based PDF downloads, school report heading/accent/typed sign-offs, repeated headers and page footers. Generated and visually reviewed a synthetic 32-subject three-page PDF; no real school data used.
- Added dated holiday-aware timetable and audited substitute assignment/cancellation with teacher conflict checks and private reason filtering.
- Added private homework attachments, local fail-closed ClamAV adapter, upload quotas, bound-submission downloads and periodic staged/orphan/token/preview cleanup. User requested configuration and safe disabled states; real scanning remains unconfigured and file inputs are disabled.
- Added reasoned login-email edits, recovery token generation guards, configurable TLS SMTP invitations/reset delivery, delivery-failure revocation/audits and recovery issuance limits. Tests used a fixture mailer; no external email was sent. Real SMTP remains unconfigured.
- Added role-scoped directory search/pagination, shared 20-row tables, reviewed Excel people import with row errors/single-use apply and permission-scoped attendance/directory/results exports. Imported users require private activation and do not share a default password.
- Validation: 37 tests passed, production build passed, MySQL transaction/security/relational checks passed, including duplicate-email non-overwrite, cross-school references and rereading a concurrent user generation after row locking. Browser confirmed academic controls, session creation and saved Morning attendance, resource upload disabled state, card spacing and no console errors. Evidence: phase-two-academics.png, phase-two-attendance.png and phase-two-preview.png.
- Updated PLAN, architecture, cost policy, attendance guide, README and PHASE-2 setup/operations documentation. Phase 4 production readiness remains separate.

## Complete Phase 3 baseline (2026-10-09)

- Completed library, transport, assets/custody, ticket workflows, visitor logs and reviewed printable document requests with scoped permissions, retained history, stale-version guards and retry-safe writes.
- Added verified guardian account onboarding, explicit revocable child links, parent switching and own-child attendance/results/fees/resources/timetable/notices/calendar. Unchanged guardian contacts survive profile edits; changed contacts require fresh verification.
- Added in-app notifications/read receipts and current class-authorized private teacher/guardian messaging. Link revocation removes subsequent access; leadership cannot inspect private messages. Audited owner support sessions remain read-only.
- Added display branding/generated monograms, school accent, locale/timezone and English/Hindi family labels. No new external assets or paid dependencies.
- Added additive MySQL migration v8 with thirteen typed tables and a disposable-fixture operations verification script. Existing admissions, fees and leave remain integrated.
- Validation: 42 API tests passed; focused operations tests passed after final owner roster filtering; MySQL relational and operations checks passed. Browser exercised catalog/lending, route assignment and settings; desktop card gaps measured 24px, mobile had no horizontal overflow and sidebar sign-out remained accessible. Fixed native date submission and card/input/header spacing discovered during review.
- Updated PLAN, README and PHASE-3 operating guide. SMTP/ClamAV remain intentionally unconfigured. Phase 4 production readiness and mobile remain separate.

## Phase 3 publishing and usability improvements (2026-10-09)

- Added multi-class/section notice targeting with legacy single-class compatibility; teachers publish only to students in currently assigned classes and retain own-notice visibility. Added scoped branded notice downloads and parent child-target matching.
- Integrated verified guardian account creation/reuse and explicit links into atomic admission approval, with rollback for incompatible accounts. Student accounts were already automatic; activation remains a separate credential step. Added clear account creation summaries and inline verified-contact choices.
- Fixed View ledger feedback by scrolling and focusing the selected charge panel, with reduced-motion handling. Browser verified the ₹1,000 synthetic charge panel and payment/concession sections without recording a payment.
- Added scanned 256 × 256 PNG logos, 128 KB bounds, PNG pixel validation, school sidebar branding and immutable logo snapshots on reports/receipts/documents/notices. Branded workbook identity sheets preserve import layouts; resources download with a logo cover and preserved original pages/images, using server-only pinned pdf-lib.
- Added school-scoped gallery, leadership publish/archive, permission acknowledgment, metadata stripping, dimension/size/quota checks, private image reads, twelve-item pagination and lazy image loading. Uploads remain safely disabled until ClamAV is configured.
- Added additive MySQL migration v9 and gallery scoped-file/boolean checks. Validation: 46 tests and production build pass; MySQL operations checks pass. Browser reviewed multi-target and teacher publication, ledger focus, guardian review layout and upload disabled states. Synthetic two-page branded resource PDF rendered with Poppler and both pages visually checked.
- Updated PLAN, README, admission/asset guides and SCHOOL-PUBLISHING operating guide. No paid infrastructure added. Phase 4 remains required before real student data.

## 2026-10-10 — Phase 4 monitoring foundation

- Restarted the local web/API preview in demo mode; browser connection recovered after starting servers with loopback permissions.
- Added owner-only monitoring with full retained audit totals (fixing the previous 20-event counter), enabled accounts, independent schools, recent audited actions/actors and tracked upload storage.
- Added bounded minute buckets for completed API requests, client rejections, server failures, mean/maximum latency and process uptime. Counters store no request paths, identities, headers or payloads; health probes are excluded.
- Displayed explicit SMTP/scanner configuration states and ephemeral versus persistent storage. Configuration is not represented as successful infrastructure acceptance.
- Validation: 48 API tests pass, frontend production build passes. No database schema or paid services added. Production alerts, restore drills, privacy decisions and deployment acceptance remain unfinished Phase 4 items.

## 2026-10-10 — Encrypted backup and isolated recovery milestone

- Added offline repeatable-read MySQL snapshots of all 57 release tables plus tracked upload bytes, with exact table/engine checks and a 128 MB pilot limit. No plaintext backup files or secret arguments are written.
- Added built-in scrypt/AES-256-GCM encrypted bundles with authenticated headers, bounded decompression, row/file checksum and manifest verification; wrong keys and tampering fail closed.
- Added restore into new sg_restore_ databases/upload directories only, release-schema checks, parameterized inserts, explicit validation of 154 foreign-key constraints and mandatory session/reset revocation. Existing databases and live uploads are not overwritten or served.
- Added a disposable synthetic MySQL drill covering restored memberships, school isolation, files, audit history, token revocation, existing-target refusal and inconsistent-foreign-key rejection. Added a MySQL CI job for security, relational, operations and recovery checks; remote execution is not claimed from local validation.
- Validation: 50 API tests pass, production web build passes and local MySQL recovery drill passes. Added backup/recovery and incident-response guides, environment configuration, scripts and Phase 4 checklist updates. No paid service or new package dependency added.
- Actual-host recovery acceptance, school-controlled off-device storage/key custody, retention/privacy/export/deletion rules and deployment acceptance remain Phase 4 work. The demo application remains running.

## 2026-10-10 — Runtime permissions and school-isolation review

- Production API startup now skips schema creation/migrations regardless of the development auto-migrate flag and verifies current migration versions; db:init explicitly owns migration/bootstrap work. Failed schema initialization closes the pool.
- Enforced append-only audit records in direct/transactional stores, including caught demo transaction failures, and supplied reviewable table-specific runtime grants with SELECT/INSERT-only audit and read-only legacy/migration tables. No real account privileges were modified.
- Rechecked actor/target permissions inside account status/profile/access/recovery transactions, validated proposed assignments against the refreshed actor and made assisted token creation/audit atomic. Support sessions now require the initiating owner role to remain current. Raw API exception text is no longer logged.
- Added adversarial independent-school, guessed-ID, client-scope injection, cross-school notice and account-movement regression tests. Added a synthetic MySQL restricted-account drill and CI coverage.
- Validation: 54 API tests, production build, restricted-account MySQL drill, persistent authentication checks and recovery compatibility drill (57 tables/154 foreign keys) pass. Updated runtime-security operating guide, architecture, README, environment configuration and Phase 4 checklist. Independent penetration review and actual production privilege/audit retention acceptance remain open.

## 2026-10-10 — Deployment preflight and readiness milestone

- Added production configuration checks before store startup and an operator deploy:check command with optional read-only schema/connectivity checks. Invalid/demo/default-secret, public-bind, proxy, URL, partial SMTP and runtime recovery-secret settings are rejected without printing values.
- Added trusted loopback-proxy HTTPS enforcement for production application traffic, preserved CSP and disabled insecure-request upgrades only in development. API responses now prohibit caching.
- Added a separate database readiness endpoint with five-second caching, shared concurrent probes, a two-second deadline and bounded retries while a dependency remains pending. Failed probe connections are discarded; pool connect time and queue are bounded. Liveness remains separate and both probes are excluded from request KPIs.
- Added SIGINT/SIGTERM readiness draining, maintenance cancellation and connection/store shutdown with a ten-second failure deadline. Actual service-manager signal acceptance remains external work.
- Validation: 58 API tests and production build pass; development/read-only MySQL preflight passes, production preflight correctly rejects current development settings and live demo readiness reports ready. Updated deployment guide, configuration, README and Phase 4 checklist. Actual HTTPS deployment and remaining host/school release checks are still pending.

## 2026-10-10 — Isolated browser regression baseline

Added pinned free Playwright tooling, six Chromium checks against the built web app served by an isolated demo API on port 4100, and GitHub Actions browser execution. Checks cover script errors, desktop/mobile logout visibility, horizontal overflow, dialog keyboard focus wrapping/Escape/restoration/scroll locking, assigned school switching, teacher notice targeting, disabled uploads and student read-only actions. No live preview or MySQL data is changed.

Validation: production web build passed; all six browser tests passed. Dependency audit reported zero vulnerabilities. Initial runner launch overlapped the browser download; rerun after installation and corrected seeded-fixture expectations passed. No product code changes were needed for the covered behaviors. Broader accessibility, cross-browser and actual HTTPS deployment checks remain open. See BROWSER-TESTS.md.

## 2026-10-10 — Automated accessibility and text contrast

Added five pinned axe-core/Playwright accessibility tests with WCAG 2 A/AA and 2.1 A/AA tags across login at desktop/mobile sizes, four role dashboards, notice views and publishing dialogs. Fixed detected low contrast in sidebar connection text, role text, avatar initials, form labels and modal legends. Tests use the existing isolated synthetic server and run in the existing CI command without paid services. No rule suppressions. Automated scans complement rather than replace screen-reader and broader accessibility review.

Validation: production web build passed; all 11 browser tests passed (six workflow regressions and five accessibility tests). Dependency audit reported zero vulnerabilities.

## 2026-10-10 — System, light and dark themes

Added a keyboard-accessible Theme selector on login, the workspace header and mandatory-password setup. System is the default and follows OS preference changes live. Explicit light/dark choices persist in browser local storage, synchronize across tabs and remain usable when storage is blocked. Theme changes use CSS without animation loops, network services or new packages. Dark surfaces include navigation, panels, forms, dialogs, tables and operation controls; contrast scans caught and corrected inherited light-theme text. Exported documents retain their own formatting. Added browser checks for system tracking, persistence and dark login/dashboard/dialog accessibility.

Validation: all 13 browser tests passed, including theme behavior and dark-mode axe scans. Final web build passed after extending dark styles to operational helper surfaces.

## 2026-10-10 — Responsive theme controls and dark dropdowns

Removed absolute positioning from the mobile login theme control and gave it its own grid row. Workspace headers below 1000px now grow with wrapped controls, keeping the school selector and theme control above content rather than overlapping cards. Added dark option backgrounds/text and contrasting hover/selected/checkmark formatting across dropdowns. Theme selects reserve space for their arrow. Added a regression checking login separation, header/content boundaries and horizontal overflow at 320/390/768px, plus dark option colors.

Validation: web build and all 14 browser tests passed, including the new responsive layout and dark option regression.

## 2026-10-10 - School-first workspace branding

School workspaces now use their own display name and scanned uploaded logo in the main brand position, with an original initials-based fallback logo. The platform owner portal and shared login retain platform identity. A small Powered by Schoolglass Desk credit remains in the sidebar. Existing audited school-scoped accent settings drive buttons, navigation, sidebar/header tint and hero decoration, with calculated black/white text contrast. Managers can choose Forest, Ocean, Violet, Rose or Amber presets in Settings, or keep a custom hex accent. Personal System/Light/Dark brightness preferences remain independent. Added a principal-to-student palette persistence test and kept school-switch checks. Navigation background fading was removed to keep text contrast stable during selection.

Validation: production web build and all 15 browser tests passed, including school palette sharing, school switching, responsive layouts and light/dark accessibility scans.

## 2026-10-10 - Unified palettes and navigation polish

Unified school palette surfaces across the shell, panel/header/table backgrounds, badges, statistic icons, hero planet/rings/chips, dropdown highlights and neutral readable text. Compact select controls and popup options use smaller padding and bounded popup height. Only users assigned multiple schools see the school picker. Navigation uses eleven additional original SVG glyphs so each section has a distinct icon. Sidebar navigation reserves scrollbar space, disables horizontal overflow/scroll anchoring/end overscroll and removes hover translation to avoid end-of-list jitter. Browser checks cover distinct glyph geometry, scroll end stability, visible logout, single-school picker absence and multi-school switching.

Validation: all 16 browser tests passed; after final select/overscroll adjustments the five targeted school-brand/theme tests and final web build passed.

## 2026-10-10 - Shared appearance fallback

Applied the user-authorized fallback after dynamic appearance proved inconsistent. Removed school palette/custom accent controls and personal System/Light/Dark selectors, deleted the theme controller and broad dynamic CSS overrides, and fixed all workspaces to the original light appearance. Old stored accents and browser preferences cannot alter it. Kept school names/uploaded logos/fallback monograms, platform credit, compact selects, responsive header, distinct icons, stable sidebar scroll and conditional school switching. Regional settings saves retain the API-compatible fixed accent. Replaced retired theme tests with a regression for the shared appearance under an OS dark preference and old stored dark setting.

Validation: production web build and all 14 browser tests passed, including role accessibility, shared appearance under retired dark preferences, responsive layout and sidebar stability.

## 2026-10-10 - Two-option animated appearance toggle

Restored personal brightness preferences with a compact animated Light/Dark button group; System is implicit on fresh browsers rather than a visible option. System changes are followed until an explicit choice is made; choices persist and synchronize across tabs. Animation respects reduced motion. Login uses an in-flow toggle above its form and the workspace uses the responsive header, preventing overlaps. School palettes remain disabled and school identity is retained. Dark surfaces cover panels, inputs/options, dialogs, academic/report hints and operational helper surfaces; original photos/logos retain their colors rather than being inverted. Expanded axe scans to every principal page in both modes and publishing dialogs; fixed academic hint and table-heading contrast found by broader checks.

Validation: web build passed. Complete browser run passed 16 checks and found one transient light navigation contrast failure; after removing navigation fading, all three final appearance tests passed, covering system default/persistence and every principal page plus publishing dialog in both modes.

## 2026-10-10 - Sidebar identity and compact idle toggle

Removed the duplicate school badge/name/logo from school sidebars; the main identity is followed by the city. Owner mission-control details remain. Replaced wide text labels on appearance buttons with compact sun/moon symbols and accessible Light/Dark labels. The selected sun rotates slowly and the selected moon drifts continuously, using CSS transforms only; reduced motion disables both. The Pinterest page was inaccessible, so this is an original design rather than a copied animation. Validation: web build and nine targeted workspace/branding/responsive tests passed; compact-width, animation, reduced-motion and preference test passed.

## 2026-10-10 - Recorded day/night scene switch

Inspected frames from the user-provided MP4. Recreated its oval scene, layered rings, moving crescent/sun thumb, skyline, window lights, clouds and twinkling stars using original inline SVG/CSS rather than embedding or redistributing the reference media. A single accessible Dark mode switch provides light/dark states in a 96 by 48 pixel control, with system default, remembered choice and reduced-motion support. SVG gradients/clipping have unique instance IDs. Reference frames and decoder tools remain in ignored local data. Preview rendering was inspected locally.

Validation: final web build and scene-switch behavior passed; both complete principal-page appearance scans and responsive check passed. Final thumb-direction preview was visually inspected.

## 2026-10-10 - Rolling ball and complete scene transition

Corrected the reference switch mechanics based on the user's explanation: the ball now rotates 150 degrees as it travels, rotating the crescent with it. A warm sun gradient replaces the pearl/moon while the crescent withdraws and fades. The whole exposed track crossfades to a sunny sky with clouds and blue buildings; stars and illuminated windows fade out, and reverse when returning to night. Movement and scene morphing share an 850ms transition. Idle stars/clouds remain animated; reduced motion disables travel animations and applies end states immediately. Validation: web build passed; preference/animation regression passed with day/night background, sun, rotation and star-layer endpoint assertions. Both rendered endpoint previews were inspected.

## 2026-10-10 - Remove toggle divider

Removed the stationary yellow and pale-blue arcs highlighted by the user, leaving continuous day/night scenery behind the rolling ball. Ball rotation, moon/sun morphing and scene transitions are preserved.

## 2026-10-10 - Circular toggle ball and responsive gradient rim

Clipped the moon shading inside the circular ball so it cannot distort the outline. Enlarged the ball to fill the rounded track end and added a gradient outer rim. Reduced the control to 88 by 44 pixels on desktop and 76 by 40 pixels on small screens, retaining rolling transitions, idle animation and reduced-motion support.

Validation: web build, preference/animation regression and responsive checks passed. Inspected rendered light and dark endpoints; the responsive test verifies the compact width and layout at 320, 390 and 768 pixels.

## 2026-10-10 - Phase 4 local release bundle

Implemented school privacy notices with leadership approval and version checks, password-confirmed exports restricted to the requesting account, reviewed access/correction/deletion requests, and a leadership record inventory. Privacy requests use the existing Operations workflow; closing a request does not erase records. Owner and support sessions cannot perform personal exports or privacy mutations. Added the Security-page interface and documented reviewed disclosure, retention, holds and backup handling without inventing jurisdiction requirements.

Added bounded health/readiness probes, isolated synthetic capacity checks, a local release evidence report and a three-engine browser verifier. Each engine receives a fresh server so real authentication limits remain intact. Fixed Firefox dark input contrast by isolating its unsupported picker selector and WebKit dialog focus restoration for pointer and keyboard interactions. Added CI verification and optional container tooling; the container fallback remains unverified because Docker image download failed with the system drive full.

Documented later domain/HTTPS setup, production configuration, privacy operations and pilot acceptance. The user has no domain yet. Real-data release still requires school-approved privacy/consent/retention, independent security and manual accessibility review, actual-host deployment/restore acceptance and a controlled pilot. These external gates remain open in the plan.

Validation: final release verifier passed all 60 API tests, production build, all 54 browser scenarios (18 each in Chromium, Firefox and WebKit), and the isolated capacity check. Dependency audit reported zero vulnerabilities. Disposable MySQL operations checks passed privacy metadata roundtrips; development database preflight and local health/readiness probes passed. Visually inspected the dark privacy screen for spacing and readability. The report records the pre-commit revision and dirty working tree explicitly rather than claiming clean commit evidence.

Firefox/WebKit installs exposed a full C: drive. Only browser caches installed during this work were removed, and test browsers were installed in ignored apps/api/data/browsers on D:. C: remains nearly full; free system-drive space before further Docker work. No school database or user files were deleted. Remote CI, live HTTPS and container verification are not claimed as passed.

## 2026-10-10 - Login demo guidance and footer spacing

Login now checks the backend health mode and only renders demo shortcuts when it explicitly reports demo mode. MySQL and unavailable backends expose no demo credentials. Moved the login footer into normal document flow with a 24px gap so expanding content cannot overlap it. Validation: production build passed; Chromium checks against the running MySQL app at 1366x600 and 390x700 confirmed hidden demo guidance and a 24px gap below the login card.

## 2026-10-10 - Fictional school account import workbooks

Filled the supplied People import template with two separate sets of 24 fictional Indian students and 6 teachers, using unique name-based @whss.sgd and @sas.sgd identifiers. Each set spans Grades 6, 7 and 8, sections A/B, academic year 2026–2027. The supplied class lookup was empty, so these are proposed class choices that must be created with matching labels in each target school before import. Preserved import headers and role validation, original workbook sheets and first-school identity; the second workbook uses SAS Demo School. Verified saved row counts, plain-text fields, unique domains/class choices, and rendered readability. No accounts were imported. Current bulk import requires administrator-assisted recovery before users can set their initial password and log in; these identifiers do not provide mailboxes.

## 2026-10-10 - Bulk import temporary credentials

Kept the People upload template and columns unchanged. Successful atomic import now issues an independent cryptographically random 24-character temporary password for every account and returns a separate school-branded credentials workbook only to the importing normal management session. Workbook serialization happens before the transaction. Password hashes alone persist; neither previews nor audit records store plaintext credentials. The importing page offers download/dismiss controls, clears credentials on school change and never writes them to browser storage. Downloads remain available only while that page is open; recovery handles lost credentials. Existing mandatory first-login password change applies.

Validation: all eight Phase 2 API tests passed, including student/teacher temporary login, mandatory change gate, old-password rejection, unique passwords, replay denial, teacher authorization denial and plaintext absence from users/previews. Production build passed. Chromium end-to-end import verified unchanged headers, real template upload, successful credential download and dismissal. Existing imported accounts are not retroactively changed.

## 2026-10-10 - Explain people import prerequisites and row failures

Diagnosed the supplied 30-row WHSS workbook against local MySQL: no academic years or classes exist, so its proposed grade/year labels cannot resolve. No accounts or classes were created or modified. Preview now reports missing school classes directly and gives field-specific errors for names, emails, roles, class mismatches and duplicate accounts instead of a generic combined message. The upload template is unchanged. All eight Phase 2 tests passed, including specific invalid-role and missing-class diagnostics plus successful credentials import.

## 2026-10-12 - Calendar upload response handling

Replaced unconditional frontend response.json parsing with a shared guarded decoder. Empty or non-JSON proxy/server responses now display HTTP status and backend/MySQL retry guidance instead of an Unexpected end of JSON exception; non-JSON 413/429 responses get size/rate-limit explanations. Structured API errors remain unchanged. Calendar upload validates the .xlsx extension and existing 1 MB backend limit before sending. Local frontend/backend health checks currently returned valid MySQL responses; the original transient empty-response cause was not reproduced. Calendar import and response-decoder tests passed (four checks), including atomic application, school isolation, stale/reused preview rejection and oversized/empty/invalid responses. Production build passed. Workbook format unchanged.

## 2026-10-12 - Explicit local upload mode and scanner setup guide

At the user's request enabled unscanned-local in the ignored local API .env. Added required (default), disabled and unscanned-local upload modes shared by attachment scanning, workspace capabilities, settings/logo and gallery controls. Local unscanned UI messages make the state visible. Production configuration rejects unscanned mode and the scanner itself refuses it in production. Existing size/type/dimension/permission/quota checks remain. Disabled mode blocks new scanned attachment paths even with a scanner configured; existing downloads and bounded Excel imports are unaffected. Added optional CLAMAV_DATABASE_DIR passed as a direct scanner argument for custom signature locations.

Added UPLOADS-AND-CLAMAV.md with disable/re-enable steps, official Windows installation/configuration/signature-update references, Linux setup, runtime tests and handling of earlier unscanned files. No ClamAV binary was installed or claimed verified. Nine relevant tests and production build passed; the upload policy test was rerun successfully after adding the database-path option. Local configuration requires backend restart to reload environment values; committed .env.example remains scanner-required.

## 2026-10-12 - School records, imports, numbering and yearly planning

Implemented the requested school operations improvements as an integrated update. Owner can edit/archive/restore schools and organizations; school archival blocks member access, organization archival requires its schools archived first, and restoration respects organization status. Account profile/access editing remains available with roster Archive/Restore actions. Guardian contact editing/archive retains records and ends active access links. Teachers may be unassigned or have multiple explicit class/section memberships.

Kept the original four-column import compatible and added separate teacher/student templates. Teacher Class values accept semicolon-separated choices. Student templates include admission number, text birth date, address, explicit guardian-contact authorization and up to three contacts. Import remains atomic and returns unique temporary credentials as before. Missing enrollment numbers are allocated under the school lock using school code and a six-digit sequence, including historical-number reservations. Existing profiles are aligned with old numbers retained in metadata. New teacher staff defaults are marked for leadership review rather than presented as verified employment details.

Saved an ignored, consistent pre-change snapshot of 57 MySQL tables containing 453 rows. Backfilled numbers for 30 existing student/teacher accounts. Verified every original row identity still exists: 453 checked, zero missing. No existing accounts, attendance, fee records or guardian records were deleted. Automatically initialized teacher profiles are visibly marked for review of actual joining date/job details. New metadata uses existing JSON extensions and needs no schema migration.

Timetable adds academic/sport/event/non-academic subject categories, school/assembly/break/period timing controls, bounded randomized drafts across classes with a teacher in every teaching slot, and exact teacher/room/class overlap checks. Manual class Excel templates include authorized subject/teacher lookups. Reviewed batches save atomically and preserve existing schedules; infeasible staffing/conflicts reject the whole batch. Yearly fees select charge months and a recurring due day once, with short-month clamping, atomic monthly schedules, optional current-roster charging and retry protection. Existing fees/payments stay intact. Fixed Calendar Excel surfaces and expanded tools for readable dark mode.

Verified passwords are not globally unique: different users can choose the same password. Only changing an account to its own current password is rejected in the mandatory change flow. No real passwords were modified. Preserved the original publishing/logo/gallery regression test file separately from new workflow tests.

Validation: complete 68-test API suite passed, disposable MySQL operations verification passed, and production build passed. Six targeted new workflow tests passed again after final template/history updates. Six Chromium browser checks passed (all principal pages in light/dark, import credentials, expanded templates/planners and yearly fee creation); expanded planning checks also passed twice each in Firefox and WebKit. Mobile overflow and accessibility scans passed. Visually inspected the expanded dark Calendar. Added ENROLLMENT-AND-PLANNING.md, linked README and updated PLAN; production acceptance gates remain unchanged.

## 2026-10-12 - Consolidated live deployment guide

Replaced the earlier cloud plan with one complete CLOUD-DEPLOYMENT.md covering actual live service identifiers, provider setup, private R2, all Render variables/CA secret, completed migration, DNS/HTTPS/bot controls, conditional costs, cumulative caps, service pause/resume, code release/auto-deploy, schema migration and cloud backup limitations. Updated README and marked RENDER-SETUP as a historical reference. Confirmed official current Render/Aiven/R2 policies; documented that actual dashboard auto-deploy/billing/security settings remain operator checks. Documentation-only release uses [skip render] to avoid unnecessary build usage. No live service settings or school data changed.

## 2026-10-15 - Mobile feasibility and staged plan

Reviewed repository bearer-session authorization and existing web/mobile roadmap. Added MOBILE-PLAN.md: Expo/React Native/TypeScript, one existing backend, Android-first staged milestones, secure native session storage, school/child cache isolation, private files, online-first pilot, future push/offline acceptance and cost/distribution constraints. Node/npm/Java/adb are available; emulator is not on PATH and native build/device readiness remains unverified. No mobile scaffold, provider change or live data mutation in this planning milestone.

## 2026-10-15 - M1 mobile foundation implementation

Added isolated Expo SDK 57/React Native/TypeScript package with Expo Router, SecureStore sessions scoped by API server, login/restore/logout, mandatory password change/reset request, school identity/switching and system-default light/dark account settings. Session and school generation checks prevent stale requests restoring cleared context. Added isolated API integration and controller regressions plus reproducible 390px web-preview/accessibility check. Android/iOS/web JS export and Expo Doctor 21/21 passed; typecheck/lint and web/API build passed. Original web/API lockfile is unchanged; mobile owns its dependencies. Upstream mobile build/router audit findings are explicitly recorded as distribution blockers. Physical-device verification, signed binaries and M2 daily workflows remain pending; no live data/settings changed.

## 2026-10-15 - Physical iPhone Expo Go authentication instructions

Verified the supplied error against Expo's SDK 57 sign-in documentation: physical iOS Expo Go requires matching Expo CLI and device accounts. Corrected the earlier account-only-for-EAS guidance and added exact login/whoami, phone sign-in and reload steps. This is Expo development authentication, separate from school credentials; no paid Apple membership is needed for this preview. No credentials were requested or authentication state changed by the agent.

## 2026-10-15 - Mobile cold-start-aware login

Investigated reported principal sign-in timeout. Live custom-domain readiness responded 200 in approximately 0.44 seconds and an empty login request correctly returned 400 in approximately 0.32 seconds; no account credentials or live school data were used. Owner confirmed phone browser readiness succeeds. Original mobile deadline was 25 seconds, below Render's documented approximate one-minute wake-up time; the earlier failure itself was not reproduced or definitively attributed to cold start.

Added one unauthenticated readiness request with a 90-second deadline before credential submission and saved-session validation, plus visible startup progress and operation-specific network errors. Normal request deadlines remain bounded to 25 seconds; no login retries or keep-awake polling. Cancellation/generation guards prevent credentials being submitted after logout while connecting. Added readiness failure/delay/cancellation regressions. Native phone confirmation remains pending; browser readiness does not prove native request success.

Validation: 13 mobile tests, typecheck and lint passed; Android/iOS/web JavaScript export and isolated 390px mobile UI/accessibility checks passed. These checks do not reproduce native-device connectivity; reload Expo Go and confirm on the phone.

## 2026-10-15 - M2 student and guardian daily views

Implemented mobile daily navigation, current linked-child switching, scoped notices/read receipts, homework/resources and feedback reads, dated timetables, calendar, attendance summaries, published results, fees/manual receipts and lazy paginated gallery. Added native authenticated export sharing with app-private temporary file cleanup and stale-context/unmount guards. No public object URLs, offline writes, real account creation or data migrations. Added guardian dated-timetable and receipt reads and child payment history; shared receipt renderer preserves existing exports. Fixed guardian resource downloads to use the established cloud storage adapter.

Validation: 77 API tests passed, 17 mobile tests/typecheck/lint passed, web build and Android/iOS/web JS exports passed, Expo Doctor 21/21 passed. Isolated 390px UI/axe checks cover all student sections and guardian child/class changes, fees and notice acknowledgement. Test harness now forwards query strings correctly and bounds locator waits. Native file sharing/new guardian route live-deployment acceptance remains pending. No live school data or provider configuration was changed. MOBILE-DAILY-VIEWS.md documents deployment and device tests.

## 17 October 2026 — Mobile visual refresh

- Refreshed the mobile light/dark palette with indigo accents, translucent high-opacity cards, soft raised surfaces and pastel daily-view tiles. Text-bearing surfaces remain deliberately opaque enough to read.
- Added an original code-drawn orbit hero on sign-in and overview, plus press feedback. One native-driven transform loop pauses on background/navigation blur and respects reduced motion; no blur filters, external artwork, dependencies or network animation traffic added.
- Verified TypeScript, Expo lint, all 17 mobile tests and web export. Isolated browser checks passed login, school switching, student/guardian daily flows, light/dark accessibility and 390px overflow. Physical-device animation smoothness remains for Android/iOS acceptance.
- Reload Expo Go to see the mobile update. This change does not modify web/backend behavior, school data or deployment configuration.

## 17 October 2026 — Mobile identity, style comparison and daily workflows

Aligned mint/teal with the website and restored the original window mark. Added Glass/Clay/Maximalism session previews, native teacher workflows and student homework attachments/answers, shared school services, leadership operational actions and account password change. Added one authorized finalized-submission attachment JSON download endpoint with ownership/class/scan/staging regressions. No production data changes. See MOBILE-WORKFLOWS.md for exact coverage, web-only desk workflows, deployment and physical-device acceptance.

## 17 October 2026 — Selected Glass dashboard and feature navigation

Selected Glass, retired the temporary style chooser and adapted the supplied layout into a compact mint/teal school dashboard: identity header, search, quick actions, feature grid, branded card and fixed safe-area bottom navigation. Added role-relevant website-only features with an accessible, dismissible popup and explicit browser open, without credential transfer. Native Stack slides and web entry transitions honor reduced motion. Private session/school boundaries, data and API behavior remain unchanged. Updated isolated visual/navigation coverage and feature-discovery regressions; see MOBILE-WORKFLOWS.md.


## 17 October 2026 — Mobile school/service navigation and native glass

Added a global branded login top bar, school-name Home title, service titles/back navigation and persistent signed-in Sign out. Services now mirrors all role-relevant website sidebar sections and has separate section/action routes, sharing the existing workflow components rather than duplicating forms. Profile replaces More, with current user/school details, appearance/password controls and school switching. Multi-school directors must choose before any workspace read; foreground revalidation preserves a valid choice and existing stale-school guards still apply.

Added SDK-compatible Expo glass/blur/gradient modules. Supported iOS uses runtime-checked native Liquid Glass; other devices use bounded navigation blur/tint, with an opaque iOS Reduce Transparency fallback. Individual stacked screens have backed colour washes to prevent previous-screen text bleed. No paid service, server configuration, real account or production data changes. The website itself is unchanged in this mobile navigation update.

Validation: 21 mobile tests passed, typecheck and warning-free lint passed, Android/iOS/web JavaScript exports passed. Isolated demo browser checks passed top bars/signout, all principal sidebar services, separate pages and website-only popup, Profile in light/dark, 320px layout/axe, director choice/switch, teacher notice/attendance writes, student homework, guardian child isolation and mandatory-password gating. Screenshots contain synthetic local data. Native material fidelity, transition smoothness and OS file sharing remain physical-device acceptance; exports are not signed APK/IPA releases. Existing upstream mobile audit findings remain a distribution gate. No Render deploy required; install mobile dependencies and restart Metro.


## 17 October 2026 — Mobile original icons and animated feedback

Replaced dashboard/service/navigation glyphs with original local vector drawings and added consistent action icons. Increased screen entry motion to an eased lift/zoom/fade combined with native slides, preserving fixed navigation. Added school-orbit/pulse loaders for record loading, button busy states for sign-in/password/document actions, saving/upload labels on shared forms and a spring checkmark only on confirmed success. Loaders stop on background, screen blur and unmount; Reduced Motion retains static readable feedback. No artificial wait, progress percentages, write retry or production data changes.

Validation: mobile typecheck/lint and all 21 tests passed; Android/iOS/web exports passed. Isolated browser checks cover icon-bearing controls, light/dark/320px accessibility, delayed submission progress in reduced motion and actual orbit transform movement with motion enabled, plus existing role flows and child isolation. Device animation smoothness/native rendering still needs Android/iOS acceptance. Added SDK-compatible react-native-svg, with no paid assets or external image/font requests; existing upstream audit findings remain unchanged. Install mobile dependencies and restart Metro; custom native clients need a rebuild. No Render deployment required.


## 17 October 2026 — M4.1 account security and phase reconciliation

Reconciled MOBILE-PLAN.md with implemented M1–M4 source, retired More/style-preview notes and stale scaffold checkboxes. Defined M4.1 account security, M5.1 build preparation, M5.2 physical pilot and M6 optional push/offline extensions with explicit exit criteria. Added MOBILE-PILOT-CHECKLIST.md for account two-device acceptance, build/signing prerequisites and Android/iOS test records; unchecked items remain pending.

Implemented Active sessions from Profile and Services → Security for all roles. It reuses existing account endpoints for metadata and confirmed revocation of other same-account sessions, leaving the current session intact. Added cancellation, loading/error/empty/success states, no automatic retry and account/school/logout stale-response guards. No new API route, environment setting, dependency, migration, real account change or live-data mutation. All revocation checks use an isolated demo store.

Validation: 23 mobile tests, typecheck and lint passed; Android/iOS/web JavaScript exports passed. Integration checks verify own-session metadata, current-session survival, other-user isolation, revoked-token denial and mandatory-password gating. Unit checks cover late results after logout, 401 cleanup and no automatic retry on uncertain revocation. Browser checks cover the account page, cancellation/confirmation and real local revocation alongside prior mobile workflows. Two-device/OS acceptance and signed builds remain pending; no paid service or Render deployment was started.


## 17 October 2026 — M4.2 class attendance and date selection

Removed duplicate dashboard School workspace/School services buttons; retained Browse all services and existing quick/tab navigation. Added SDK-compatible native Android/iOS date selection with a browser date input fallback throughout mobile forms and timetable lookups. Optional due dates can be cleared and local-date helpers avoid UTC day shifts. Timetable/attendance start on device today.

Replaced per-student attendance submissions with a class/section roster and date/session selection, explicit Mark remaining present action, individual exception chips, totals and one shared review/confirmation. Unmarked students block submission; existing entries are locked for correction workflow. Sends only new entries in one existing atomic /attendance/batch request, respecting the 200-student limit. No batch splitting, automatic retries or backend changes. Date/session controls lock while saving and stale/unmounted responses are ignored. Successful feedback directs a register refresh; previously entered school data remains untouched.

Validation: 25 mobile tests, typecheck and lint passed; Android/iOS/web JS exports passed. Added date/leap-day and scoped/locked roster tests; local API integration verifies invalid batches save nothing, valid class batches save together, repeat submissions do not duplicate and saved statuses reject direct overwrite. Browser checks verify today default, disabled review on unmarked roster, bulk present plus absent exception, review/edit/submit, 320px accessibility and locked saved entries after refresh, alongside existing role/guardian/security flows. Native picker interaction and long-roster device performance remain acceptance work. New native module requires dependency install/Metro restart and custom development-client rebuild; no Render deployment or migration.

Audit now reports 22 findings (19 high, 3 moderate), including the added picker's indirect Expo path. Wider distribution remains subject to the existing upstream dependency review gate; no forced incompatible upgrade was applied.


## 17 October 2026 — M4.3 ambient motion and responsive navigation

Added a travelling accent rail and edge-orbit particles through one transform phase per focused screen. Effects respect Reduced Motion and stop on screen blur/background/unmount, with no extra requests, animated layout or animated blur. Refined branded glass top navigation and icon/text sign-out, plus a high-contrast active-tab capsule and floating dock shadow. Preserved service titles, school/role routing and existing interactions.

Rebuilt login as a compact welcome/form/footer, removing the oversized hero and signed-in bottom clearance. Measured content/viewport determine whether scrolling is needed; ordinary phone login fits without scrolling, while small screens, keyboard resize, large text and long feedback can still reveal all controls. No credentials, account behavior, school data, dependencies or backend configuration changed. Updated the phase plan and workflow documentation; actual native keyboard/material/frame-rate acceptance remains pending.

Validation: all 25 mobile tests, typecheck/lint and Android/iOS/web JS exports passed. Browser checks verify no scroll overflow at 390×844, actual ambient transform movement when motion is enabled, reduced-motion mode and 320px login/control reachability, along with existing role/attendance/security regression flows. Preview uses synthetic data; no live API writes. No Render deployment required.


## 17 October 2026 — M4.4 aurora, glass and settling transitions

Added original mint/violet radial-gradient aurora shapes behind screens, drifting/breathing on the same single focused phase as the faster 10-second orbit/rail. These soft-focus gradients avoid animated blur filters. Enhanced navigation blur fallback (65 intensity) and diagonal material highlights, retaining native Liquid Glass/Reduce Transparency fallbacks and backed text surfaces. Added a 520 ms eased fade/lift with a small zoom overshoot/settle. Small-screen testing caught transient horizontal overflow from the overshoot; an outer clip contains transformed content without clipping controls inside their scroll views.

No new dependency, asset download, network animation traffic, API/configuration or real-data change. Existing focus/background/reduced-motion controls remain. Updated MOBILE-PLAN.md and MOBILE-WORKFLOWS.md. All 25 mobile tests, typecheck/lint and Android/iOS/web JS exports passed. Isolated browser checks verify the aurora/rail move with motion enabled, login fit, light/dark contrast, 320px overflow and existing role/attendance/security workflows. Physical material fidelity and frame-rate acceptance remain pending. No Render deployment required.


## 17 October 2026 — Mobile capitalization and punctuation review

Introduced presentation-only sentence/field/value helpers for application-owned copy. Replaced raw camelCase record/profile labels with readable words, formatted controlled status/role/resource values and generated choice labels, preserved common acronyms, and displayed selected booleans as Yes/No. Corrected fallback punctuation, singular other-session wording and attendance count grammar. Original option IDs, request bodies, record values, names, passwords, emails/URLs and user-authored content remain unchanged. Updated workflow notes and browser expectations for the visible labels; no database/API/dependency changes.

Validation: 25 mobile tests passed; typecheck/lint and Android/iOS/web JS exports passed. Local browser regression checks cover updated record text, choice actions, account revocation wording, attendance and student/guardian workflows in light/dark and at small widths. No live school data mutation or Render deployment required.


## 17 October 2026 — M4.5 calendar, published reports and liquid tab navigation

Inspected the owner's local six-second reference clip in an isolated browser and used its draggable lens/stretch/settle motion as inspiration, without copying its third-party logos/assets. Added green-tinted native Liquid Glass/fallback indicator, drag selection, horizontal screen swipes with directional entry, explicit School day hub and origin-based tab ownership. Service pages opened from Services no longer activate School day; Profile security stays under Profile. Active-tab presses return to their hub. Horizontal capture resolves nested-scroll gesture competition, while vertical scroll/input/keyboard behavior remains guarded. Reduced Motion avoids spring settling; optical refraction and native feel remain device-dependent.

Added a month calendar with month controls, Today/Selected/Holiday/Event legend, date-expanded published details and overlapping-month holiday list. It uses existing school/guardian-scoped data, excludes cancelled/invalid events and supports leap days/ranges. Added shared branded subject/marks/result tables for student/guardian and teacher/leadership report reads; one exam selector/report/download replaces repeated student result cards and the teacher's download-only form. Existing authenticated PDF endpoints retain approved logos, totals/grades and configured teacher/principal sign-off names/lines. No signature image is forged/generated and typed names are not cryptographic signatures.

Redundancy/layout review removed duplicate global service refresh controls and nested report wrappers, reuses routes for repeated feature opens and replaces redundant footer clearances with one reserved dock region so controls do not sit beneath navigation. Existing complex desktop setup/import tools remain visible with website guidance. No API/database/dependency/provider configuration changes or live school mutations. Updated plan, workflow, pilot checklist and mobile README.

Validation: 27 mobile tests passed, typecheck/lint passed and Android/iOS/web JS exports passed. Added leap-year/range/cancellation and service-origin tests; expanded isolated API checks verify own-report access, other-student denial, teacher report read and PDF bytes. Browser scenarios exercise screen swipes, draggable indicator, active Services ownership, teacher/student tables, calendar date details, small screens and existing attendance/security/guardian workflows. Actual native back/keyboard gestures, lens material fidelity, long lists and OS PDF sharing remain phone acceptance. No Render deploy or paid service is required.


## 18 October 2026 — M4.6 floating dock and compact school screens

Restored the dock overlay requested by the owner, capturing actual screen content in one shared blur target and removing its solid surface backing. Retained scroll footer clearance for bottom controls, Reduce Transparency support and the efficient Android 12+ blur fallback. No per-card live blur was added. Added a slow login-logo backlight with background/Reduce Motion suspension and a compact login theme switch; initial appearance still follows the system.

Removed full-screen JavaScript drag tracking and snap-back, shortened root tab entry to 180 ms without zoom, stopped custom entry from doubling native service transitions, and removed competing position springs on dock release. Stabilized the scene wrapper. Marks now show one exam/assigned subject in a searchable class table with completion and unmarked counts; score-entry permissions and endpoints remain unchanged. Dated timetables for staff, students and guardians share an aligned time/subject/class/teacher/room board. No API, storage, school records or dependency changes.

Validation: typecheck, lint and all 27 mobile tests passed; Android/iOS/web bundles exported successfully. Browser review now explicitly tests login theme controls and the filtered teacher marks register. Corrected its notice-save race: review text existed before submission completed, so the script must wait for the write/loading state and workspace refresh before opening attendance. Physical phone frame-rate, native gestures and native glass fidelity remain acceptance checks; browser exports cannot measure these. Reload in Expo Go; no Render deployment is required.

Final isolated browser review passed in full: rapid reverse swipes, dock drag, login light/dark and normal/compact height, filtered marks table, leadership service pages, teacher write/attendance batch/review across resize, student timetable/calendar/results/homework and guardian isolation; accessibility/overflow checks passed. Reviewed generated dashboard and marks-register screenshots. No production requests or data changes were used.


## 18 October 2026 — Correct central login animation and branded loaders

Moved motion off the navigation logo and onto the central login logo at normal and compact heights. Replaced the old pulsing outline with one shared original Schoolglass mark, circulating mint/blue/violet gradient frame and travelling light sweep. Shared full/compact loaders now use that brand animation instead of a generic ring/school icon. The sign-in button and accessible progress label read “Logging in”; removed the duplicate full sign-in loader so the form remains compact. Login appearance switch remains available. Transform-only animation pauses on screen blur/background and respects Reduce Motion; no assets, packages, backend settings or school data changed.

Validation: typecheck/lint and all 27 mobile tests passed; iOS/Android/web exports passed. Isolated browser review verifies central placement, changing gradient transform, normal-height no-scroll login, compact layout, “Logging in” progress semantics with a delayed local sign-in, and actual logo-loader movement during a delayed notice submission. Reviewed the generated login screenshot. Native visual acceptance remains on the owner's phones; reload Expo Go, no Render deploy required.


## 18 October 2026 — Shattering brand loader and picker deprecation

Added a loader-only disassemble/rejoin cycle: four clipped fragments of the existing Schoolglass logo translate and rotate apart, reassemble exactly, pause, then repeat. Shared compact and full loaders opt in; the central login gradient is unchanged. Reuses one transform animation clock, suspends on blur/background, and shows an assembled mark under Reduce Motion. No new assets or dependencies.

Migrated the shared native DateField from datetimepicker's deprecated onChange to installed 9.1's typed onValueChange/onDismiss callbacks after checking Expo SDK 57 guidance and installed package documentation. Selection updates the date; Android closes after selection, dismissal leaves it unchanged, and iOS retains its inline Done action. No warning suppression was added. All native picker use goes through this field; web date inputs are unchanged.

Validation: typecheck, lint and all 27 tests passed; iOS/Android/web exports passed. The isolated browser submission check now measures a logo fragment's transform in addition to the gradient rotation. Native date selection/cancellation and warning absence remain device acceptance after Expo Go reload. No API/database/Render configuration or school data changes.


## 18 October 2026 — M4.7 paired directional tab slides

Replaced the 18 px post-route entry nudge with a shared Expo Router Tabs navigator for the four main roots. Both outgoing and incoming scenes translate across the viewport together over 380 ms with smooth easing and no crossfade. Swipe direction follows tab order in either direction; taps and dock drags use the same navigator. Removed RouteStage entirely so no second full-screen animation competes with the navigator. Gestures commit on release, with no JavaScript per-frame drag of the full stack. Native transitions use the navigator's native driver. Existing loaded tab state is retained; unfocused decorative loops remain suspended. Reduce Motion bypasses slides.

Moved the four screen files into the URL-transparent (tabs) route group, retained school/password/session guards and service routes in the parent stack, and updated Home navigation to select the nested tab instead of dismissing the parent stack. The root glass target/dock remain stationary outside the moving pages. No new packages, live data, API or Render configuration changes.

Validation: typecheck/lint and all 27 tests passed; iOS/Android/web exports passed. Expanded isolated browser review measures real outgoing/incoming page transforms during left and right swipes, proving both scenes move together in the expected direction; this caught and verified the nested Home-action correction. Existing role/security/service/attendance workflows are also reviewed. Native frame-rate, touch feel and OS back gestures remain phone acceptance. Reload Expo Go (restart Metro with cache clear if it retains old routes); no Render deploy required.

M4.7 guard follow-up: the public /login screen is now outside the protected tab and feature navigator. Opening / while signed out resolves to Login; logout removes the entire private navigator and its saved tab/service history. Signed-out retained service/profile/settings pages return no private content while root guards select the public screen, avoiding competing redirects into protected tabs. Added an early service-logout acceptance check and verified later logout after browsing all leadership services. Reduce Motion also sets the explicit transition duration to zero.

Final M4.7 isolated browser review passed completely: paired directional transforms, dock drag/Home action, service logout/login, all leadership services, director choice/switching, teacher notices and attendance, student/guardian workflows and required-password gates. Accessibility and small-screen overflow checks passed. No production API requests or data changes.


## 22 October 2026 — M5.1 Android pilot preparation

Added an EAS internal standalone Android APK preview profile, explicit approved HTTPS API, local version/build counters, and original launcher/adaptive icons generated from the existing Schoolglass geometric mark with a reproducible Node script. No project ID placeholder, private credentials, cloud build or store submission was created. Expanded ignore rules for local pilot reports and signing material.

Added a read-only `pilot:preflight` command with optional audit/local JSON report and a strict mode that fails unresolved gates. It checks release configuration, unexpected public environment names, icon-file existence, local Java/Android file presence and configured project ID without printing tokens or querying the school API. It explicitly reports no signed build. Its project-ID check is local configuration evidence, not remote account verification. Added tests for rejecting HTTP/credential-bearing endpoints, unexpected public variables and Metro-dependent builds.

Applied only Expo-recommended compatible patch updates: Expo 57.0.31, Router 57.0.29 and Sharing 57.0.24, preserving SDK 57 and the mobile lockfile. Expo CLI account is signed in; Java 17.0.16, Android SDK platforms 34/35/36, build tools and adb files exist. EAS project linking, quotas, actual SDK/license/device verification, signing and physical acceptance remain open. The refreshed audit still reports 22 findings (19 high, 3 moderate); they were recorded, not waived or forced away with incompatible downgrades.

Documented build, archive review, signing backup, APK install, update/versioning, cancellation, recovery and zero-investment boundaries in MOBILE-BUILD-GUIDE.md. Updated phase table, device checklist and stale README coverage statements. No backend/web changes, live school operations, paid services or signed binary produced.

Validation: all 29 mobile tests passed; lint/typecheck passed; Expo compatibility check reports dependencies up to date, Doctor 21/21 passed, and Android/iOS/web exports passed. Pilot preflight config is valid and correctly reports missing EAS project setup, audit review and manual signing/device gates. Original icon inspected visually; ignored report/credential paths verified. Native acceptance remains pending.

Final post-patch isolated browser review passed across leadership/director, teacher, student and guardian workflows, including directional tabs, logout guards, calendar/report reads and confirmed writes against synthetic local data only.


## 22 October 2026 — Expo linking, quota verification and upload review

Created/linked the free @jatinsinghrautela/schoolglass-desk project (eef665c0-7729-4f71-89f2-99daf806fa68) under the already signed-in owner account and configured its existing original icon. Checked EAS usage: Free plan, Android 0/15 builds used for the current cycle and estimated charges zero at the time of inspection. No paid upgrade or store submission was requested.

Reviewed the 22 audit findings against their three advisory roots and installed/registry metadata. braces 3.0.3 and node-forge 1.4.0 have no newer registry fix; patched decode-uri-component 0.5.0 is ESM-only while the installed query-string expects a CommonJS callable. No unverified override, major downgrade or audit suppression was applied. Added MOBILE-DEPENDENCY-REVIEW.md; public distribution remains gated.

Local EAS staging initially included Git metadata and ignored pilot reports. EAS's Git-root staging requires repository-root .easignore; added explicit exclusions for metadata, local evidence, environment/signing material and generated native directories while retaining example configuration. Added a read-only pilot:archive:check command that rejects private path patterns/symlinks, checks mobile config/lockfile and limits inspection to a dedicated canonical directory inside .pilot. Verified the revised local archive: 334 files, zero flagged paths. It is not a content secret scanner.

Automatic approval review rejected the attempted cloud-build action before execution because it would upload source/configuration to Expo and consume allowance without explicit authorization for that upload. No build was queued, no artifact/signing key produced, and the rejection was not bypassed. Completed local preparation and documented the exact pending approval: upload reviewed source to Expo EAS and consume one included Android build, without paid plan or store submission. No school API/data was touched.

Validation: all 30 tests, typecheck and lint passed. Archive scanner tests cover metadata, local records, environment/signing files, Windows/case variants and allowed examples; actual revised archive passed. Existing app runtime is unchanged apart from its non-secret Expo project configuration; previous source/export/browser validation remains recorded in the earlier entry. Pre-existing tsconfig edit remains unstaged.


## 22 October 2026 — Approved private Android build and archive hardening

Owner explicitly authorized Expo EAS source upload/build provided confidential data was excluded. A whole-repository archive failed local content review and was not uploaded. Tightened root .easignore and the archive checker to allow only mobile source/assets/build inputs (70 files), excluding backend/web/docs/tests/environment examples and local evidence. Separate bounded content checks found no known local secret/private-key/token matches in this archive. The repaired retry archive differs only in public npm lock metadata. No school API, database or uploaded school files were accessed or changed.

A proposed full cloud-environment export was rejected by automatic approval review because it could retrieve secrets; skipped it without bypassing the block. Build CLI reported no preview Plain text/Sensitive variables and used only the public API URL from the profile. Expo-managed signing credentials were generated, retained remotely and reused; no private signing file was exported or committed.

First job 3b9543f2-b1b0-4499-ad73-ac497dfb6406 failed during npm ci: missing optional @emnapi/core/runtime 1.11.3 lockfile records. Reproduced using npm 10; repaired in a clean isolated folder and passed Linux-targeted npm 10 ci dry-run. No existing package versions changed. EAS account usage after the early failure remained Android 0/15, estimated charges zero. Retry job 5bc4f0eb-154f-4fb0-b497-59d8a324fed7 is running with the repaired lockfile and existing remote signing key; no duplicate job, paid plan or store submission requested.

Validation: typecheck, lint and all 30 mobile tests passed with loopback access. The initial sandbox-only integration run could not connect to its synthetic local API; rerunning with local network access passed. Archive checker passed with 70 files/zero flagged paths. Native build result and phone acceptance are still pending; known upstream dependency gates remain. Pre-existing tsconfig edit remains unstaged.


### Successful artifact verification

Retry 5bc4f0eb-154f-4fb0-b497-59d8a324fed7 finished successfully (Gradle assembleRelease 20m33s). Downloaded the 104,586,556-byte APK into ignored .pilot. apksigner verification passed: one RSA 2048-bit signer, v2 signature valid. aapt confirms Schoolglass Desk, com.jatinsinghrautela.schoolglass, 0.1.0/1, minimum API24/target36 and four native architectures. APK SHA-256 is 36354c4309e7ea3637fbe4662a7e254cf8402c78547a82ef9a2fd44b3effe050. Exact-byte checks for two known local secret values found no matching APK entries; this is bounded verification, not a universal audit.

Post-success Expo usage: Free, Android 1/15, iOS 0/15, total 1/30; no overages and estimated total charges zero. Added artifact/install links, identity/hash/signature details and the dummy-account acceptance handoff to the build guide. No APK, raw signed log URLs, account usage export, private signing key, credentials or school data are committed. Phone installation/acceptance, iOS signed distribution and upstream dependency gates remain pending. No paid plan or store submission was made.


## 22 October 2026 — Standalone login keyboard and password visibility correction

Owner reported password input hidden by the Android keyboard in standalone 0.1.0/1, despite usable Expo Go behavior. Login used iOS-only keyboard avoidance and conditionally disabled its ScrollView from pre-keyboard dimensions. Enabled Android height avoidance, measured the screen's actual offset beneath the external custom top bar, removed the conditional scrolling lock, added bottom safe-area handling, and compacted the decorative logo/header while the keyboard is open. Declared Android softwareKeyboardLayoutMode resize explicitly (the Expo default, not a claimed change of default). No generated native files or new dependencies were introduced.

Shared Field now renders a labelled, theme-aware eye/eye-off control for secure inputs, covering sign-in, mandatory password change, profile changes and workflow confirmations. Passwords remain masked initially; toggling does not modify the field value. Existing autocomplete behavior is preserved, and the 44-point button has a dedicated padded area. App source is prepared as 0.1.1 with Android versionCode2, preserving the existing package and remote signing key.

Validation: mobile typecheck/lint and all 30 tests passed with local loopback access. The first sandbox check was interrupted before integration completed; reran the suite successfully. The web export generated the review bundle (interrupted after export output); six isolated browser cases using that bundle passed for light/dark at normal, small and keyboard-sized viewports: mask/reveal/hide value preservation, field scrollability, zero horizontal overflow/page errors. External browser requests were blocked; no live school API/data was used. Native Android keyboard behavior remains a required replacement-APK phone check. No new cloud build or allowance consumption occurred; the previous explicit approval was for one included build only, so a replacement build awaits approval. Pre-existing tsconfig edit remains unstaged.

References checked before native API edits: Expo SDK57 reference/app config, Expo keyboard handling guide, React Native KeyboardAvoidingView and ScrollView documentation. Known dependency advisories remain unchanged.


## 22 October 2026 — Navigation contrast over dashboard artwork

Owner screenshots showed inactive light-theme dock labels blending into the dark hero poster. Blur alone retained too much source colour, and the tint lived inside the blur material, giving platform-dependent results. Added a separate theme-aware contrast layer above the BlurView/native GlassView and below highlights/children. Floating light/dark navigation now uses 88% backing tint; the top bar uses 94%; the selected green capsule uses 86%. Underlying content remains faintly visible and blurred. Reduce Transparency continues to use the existing opaque fallback. No extra blur passes, timers, native modules or dependencies were added.

Strengthened unselected tab foreground colours in both themes and made the small Sign out label use the primary readable text colour. Preserved dock position, green selected indicator, gestures and transitions. Mobile data, backend and web UI are unchanged.

Validation: typecheck/lint and all 30 mobile tests passed; web export passed. Isolated synthetic principal sign-in reviewed both themes before/after scrolling and at 320px width, with zero page errors/horizontal overflow and all four tab labels visible. Screenshots were inspected for light/dark poster and scrolled states, plus the small light layout. All API traffic was redirected to an ephemeral local demo store; external requests blocked and no live school data touched. Local screenshots/review scripts remain ignored in .pilot. Native Android/iOS material rendering remains a physical-phone acceptance check. This joins the prepared 0.1.1/2 login correction; no new EAS build or quota consumption was started. Pre-existing tsconfig edit remains unstaged.


## 22 October 2026 — Confirm before signing out

Added a shared sign-out confirmation for the navigation button and the connection-paused screen. Android/iOS show Cancel and Sign out; Cancel, Android Back and outside dismissal leave the session unchanged. Only the explicit Sign out callback invokes the existing session cleanup/revocation. iOS alert follows the selected app theme, with Cancel preferred; the web preview uses the browser confirmation dialog. No new dependency, school data change or cloud build. Native popup appearance/dismissal remains a phone check. This is part of prepared 0.1.1/2.

Validation: mobile TypeScript and lint checks passed; diff whitespace check passed. Native dialog acceptance remains pending.



## 22 October 2026 — Approved replacement Android APK 0.1.1/2

Owner explicitly requested building the replacement APK containing login keyboard/password controls, navigation contrast and sign-out confirmation. Before upload, EAS Free usage was Android 1/15, estimated charges zero. Staged a fresh 71-file mobile-only archive: zero flagged paths, no matches for two known local secret values or checked private-key/token patterns. These are bounded checks, not a universal audit. No school data/backend source/env/signing files are included. No cloud secret export requested.

Submitted build b4b700cf-306e-4706-bba6-6cb5a39762ca with preview/internal APK, same Expo-managed signing credentials, app 0.1.1/versionCode2 and unchanged package ID. CLI reported no Plain text/Sensitive preview variables and only the profile's public API URL. Existing source typecheck/lint/tests and browser checks remain passed as recorded above. Build is in progress; no duplicate job, paid upgrade, store submission or live-data mutation. Pre-existing tsconfig edit remains unstaged.


### Replacement build finished and verified

Build b4b700cf-306e-4706-bba6-6cb5a39762ca finished successfully, Gradle assembleRelease 11m50s. Downloaded 104,588,824-byte APK into ignored .pilot. SHA-256: 88009d4ba8049d7dbeca9364d114a77b399918f59a0e594fda86e3425afcdb90. apksigner verifies one RSA2048 signer with valid v2 signature; certificate SHA-256 c6992b2386a0eaf90c691021ecd92dee5efa9eccc8c338363007dccc5cf9db3f matches the prior APK. aapt confirms Schoolglass Desk, same package, version0.1.1/code2, minimumAPI24/target36, four architectures, and windowSoftInputMode0x10 (adjustResize). Exact-byte checks for two known local secrets found no APK entries; no values printed or committed.

Expo Free usage after success: Android 2/15; estimated overage/total charges zero. Added current download/install link and update-over-existing instructions to the build guide/checklist; source build corresponds to commit686ea05 plus the pre-existing local tsconfig edit staged in the reviewed archive (still unstaged in Git). No APK/raw evidence/signing files or credentials committed; no school data changed. No paid subscription, duplicate build or store submission. Physical-phone regression acceptance and existing dependency review gates remain pending.


## 22 October 2026 — Reusable Android/iOS build documentation

Owner requested detailed future-contributor instructions for APK/IPA generation without starting an iOS build or paid enrollment. Added MOBILE-APK-IPA-BUILDING.md covering account/project ownership, source/dependency/API preparation, mobile-only privacy archive review, Android EAS cloud/local and Windows-native Gradle/signing routes, iPhone EAS cloud/local, Xcode personal-team and paid-team archive/export routes, optional TestFlight/store and simulator profile examples, verification/update/stop/troubleshooting steps. Clarified Windows local EAS limitations, seven-day free personal provisioning, simulator versus device artifacts, release variant versus trusted Android signing, and original-key reuse for updates. Profile examples are documentation only; committed eas.json remains preview-only.

Linked the guide from the root/mobile READMEs and pilot build guide. Checked instructions against current repository config and official Expo/Android/Apple documentation. Validated Markdown code fences, local links and whitespace. This documentation-only change did not launch builds, export signing credentials, modify school data or enable paid services. Unexercised local/iOS routes are explicitly labelled; existing native device/dependency acceptance gates remain. Pre-existing tsconfig edit remains unstaged.


## Production database migration to TiDB Cloud (2026-12-21)

Migrated the production database from the former Aiven MySQL service to TiDB Cloud Serverless. Imported and verified all 57 source tables and 486 rows with zero row-count mismatches; checked 154 foreign-key constraints. TiDB contains one additional `sg_cloud_budget` table initialized for production storage accounting. Created and tested a dedicated runtime account with only `SELECT`, `INSERT`, `UPDATE` and `DELETE` privileges on `schoolglass_migration`; no DDL, global privileges or grant option. Configured verified TLS on port 4000 using Node's trusted CA store, so no custom CA file is required in Render. Updated runtime connection/preflight and backup connection configuration. Production `/api/health` reports `ok` in MySQL mode and `/api/ready` reports `ready`; the website was confirmed working. Aiven details above are retained solely as dated history. The source database and original backups were preserved; do not repeat the import or restore the old snapshot over live data.
