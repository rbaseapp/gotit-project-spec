# 13 — מטריצת עקיבות ואחריות

## 2026-10-30 - Persistent Chrome authentication

FR-AUTH-EXT-001 / UC-01 / P01-P02 / SCR-01 / SEQ-02 → Chrome
`src/background/auth.ts` → `test/auth-session.test.mjs` (16 new regression cases).
Production/DEV local verification passed; Google/Store live acceptance pending.
[Canonical contract and evidence](06_CHROME_EXTENSION.md#2026-10-30---persistent-extension-authentication-146-local).

## 2026-10-26 - Curriculum studio

FR-STUDIO-01 through FR-STUDIO-07 and FR-ADMIN-EDIT-30D map to authoring-studio.test.ts, admin-program-content.integration.test.ts, Admin gateway tests, Core admin-mfa tests and Web unit-readings tests.
[Canonical contract and evidence](49_CURRICULUM_STUDIO.md).

## 2026-10-25 — Lesson summary scroll access (DEV Live)

UC-07 / SCR-10 / P12–P13 → `PrivateLessonPage` fullscreen lifecycle →
`test/e2e/guided-lesson.spec.ts` Hebrew/English pending, failed/retry and expanded
report wheel-scroll/return cases. Web `631335c`: 431 local unit checks, 23 gateway
checks and 11 local plus 11 published-DEV-asset browser cases passed.
[Cause, source and verification](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#2026-10-25--lesson-summary-scrolling-local-correction).

## 2026-10-25 — Direct tutor speech (local)

FR-LESS-ADAPTIVE / UC-07 / SCR-10 / P12 → Backend activityEvent and adaptive
Realtime policy → `private-lesson-adaptive-service.test.ts` opening, answer,
resume and replay checks. [Behavior and verification limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#2026-10-25--direct-tutor-speech-local-correction).

## 2026-10-21 — Lesson completion and report layout fix (local)

UC-07 / SCR-10 / P12–P13 → CurriculumService.recordLesson, private-lesson
completion, LessonSummary and pending-report layout → curriculum completion,
adaptive-service, summary and browser checks. [Contract and local evidence](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#15-תיקון-סיכום-והמשך-מסלול--2026-10-21-מקומי).
No API/schema change or hosted rollout; owner work in the main checkouts preserved.

## 2026-10-21 — Private lesson message direction

FR-LESS-007 → SCR-10 / UC-07 / P12/P13 → Web `textDirection.ts`,
`LessonWorkspace.tsx`, legacy `PrivateLessonPage.tsx`, `lesson-room.css` →
`test/lesson-workspace.test.tsx`, `test/e2e/private-lesson-flow.spec.ts`.
[Canonical behavior, local evidence and deployment limits](33_PRIVATE_LESSON_CONVERSATION_DEV.md#dominant-message-direction--2026-10-21).

## 2026-10-17 — DEV matching source words

FR-FOCUS-DEV-001/007 -> SCR-04 / UC-05 / P08 -> `MatchingGame` in
`DevFocusGamePage.tsx` -> Hebrew/English five-card final-board, playback,
checkpoint-resume and correct-match cases in `test/focus-games.test.tsx`.
[Root cause and verification](37_FOCUS_GAMES_DEV.md#matching-source-word-visibility-correction--2026-10-17).

## 2026-10-17 — DEV mandatory email proof

FR-AUTH-001/009/010 -> UC-01 / SCR-01 -> existing Core challenges and Web email
form -> 39 PostgreSQL auth tests, four component cases and live DEV gateway OTP
acceptance. Missing server-side email configuration repaired in DEV only.
[Canonical activation and evidence](27_EMAIL_AUTH_RECOVERY.md#dev-activation-and-acceptance--2026-10-17).

## 2026-10-17 - Homework preparation source IDs

PC-05-07 / PC-18 -> CourseService.prepareHomework source-ID mapping and OpenAiCourseGenerator diagnostics -> multiline/control-character daily/unit cases, unknown-ID no-write/replay cases, report grounding, privacy-safe HTTP/refusal/incomplete diagnostics, disposable PostgreSQL course persistence. [Canonical incident and evidence](22_PERSONAL_COURSES_IMPLEMENTATION.md#homework-source-identifiers-and-safe-provider-diagnostics---2026-10-17).


## 2026-10-17 — Automatic multilingual reconciliation

FR-CON-07/08/09/10 → ConceptAssignmentService/provider, durable jobs, workload quotas and migration 1792281000000 → multilingual automatic-name regression, pending/retry/owner isolation, migration rehearsal, original alias and learning-state preservation. SCR-ADM-WORD → Words visible-image refresh on assignment changes. [Contract and verification](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-multilingual-reconciliation-and-workload-isolation--2026-10-17).

## Admin recent activity ? 2026-10-16

FR-ADM-ACT-01?03 / SCR-ADM-HOME / UC-ADM-ACT-01 ? Admin ActivityDashboard/dataProvider/gateway ? Core subscription and Product usage list filters ? gateway tests, disposable PostgreSQL admin-activity integration and isolated Chrome desktop/mobile checks. [Canonical contract and evidence](46_ADMIN_ACTIVITY_DASHBOARD.md).


## 2026-10-16 ? Multilingual concepts and shared images

FR-CON-01?03 ? Backend concepts and image consumers ? Admin editor/gateway ? fast/PostgreSQL/browser checks. [44 ? Multilingual concepts and shared images](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md).

## Admin editing visibility 0.3.1 — 2026-10-16

FR-ADM-13 maps visible-action requirements to ResourceEditor, existing owner/gateway authorization tests and the focused real-MFA browser check. [Canonical behavior, verification and rollout](43_ADMIN_CONSOLE_FOUNDATION.md#editing-visibility-correction-031-2026-10-16).

## Admin owner feedback 0.3 — 2026-10-16

FR-ADM-09–13 map to Core staff/plan services, Product catalog/prompt references, Admin guides/forms and focused gateway/real-DB/browser evidence. [Canonical requirements, contracts, checks and rollout](43_ADMIN_CONSOLE_FOUNDATION.md#owner-feedback-completion-03-2026-10-16).

## 2026-10-12 — Shared application header

Owner reports disappearing goal/streak -> Web `03aa2ab` persistent shell snapshot/source contexts -> route-controller DOM identity and mutation tests, zero/language/user cases, 2000ms delayed browser observations -> DEV `dep-db6jf10n74is73aa107g`, live pending-route metric continuity. [Canonical evidence](05_WEB_FRONTEND.md#persistent-metrics-during-navigation).

Owner requires identical Today chrome across screens -> Web `a3a3065`
`Topbar.css`/single navigation/status design and shell portal -> invariant
navigation/portal/selection tests and 12 desktop/mobile RTL/LTR geometry/style
comparisons -> DEV `dep-db6hg2om7kps73dulqjg` Live with four authenticated route comparisons. [Canonical correction](05_WEB_FRONTEND.md#owner-correction-one-fixed-today-design).

Owner reuse/modularity request -> Web `AppShell`/`Topbar`/`TopbarAccountMenu`,
`appNavigation` and three `LearningStatusBar` consumers ->
`test/app-shell.test.tsx`, `test/learning-status-bar.test.tsx`, existing dashboard,
practice and word-screen regressions plus local old/new RTL/LTR browser fixtures.
No backend contract or screen journey change. Web `bf55d86` -> Render DEV
`dep-db6h5r0473hc73de2v5g` Live -> authenticated dashboard/practice/word-screen
acceptance. Production unchanged.
[Canonical ownership and release evidence](05_WEB_FRONTEND.md#shared-application-header--2026-10-12).

2026-10-11: SCR-04 Continue / Finish session primary labels retain white text. [Correction and evidence](37_FOCUS_GAMES_DEV.md#primary-button-text-correction--2026-10-11).

## 2026-10-11 — Fixed daily task rewards and answer Toasts (DEV)

Owner now selected fixed 100/75/50 XP completion bonuses. Server ledger awards once
per scoped profile day; Web displays server amounts/claimed state and persistent
green/red quick-review Toasts with success confetti. Additive dashboard contract;
existing XP tables, no migration, Core/billing or privacy expansion. Completion
criteria, cap separation, sequence, checks and rollout are owned by the
[canonical dashboard follow-up](35_DASHBOARD_DESIGN_DEV.md#fixed-task-rewards-and-answer-toasts--2026-10-11).

## 2026-10-11 — Dashboard owner acceptance corrections

SCR-01 / FR-DASH-DEV-004 / UC-05 -> Web `e5760cc` ->
`DashboardQuickReview`, `DevDashboardPage`, `dashboard-design.css` ->
`test/dashboard-design.test.tsx` (receipt feedback, automatic continuation/close,
stable answer retry, failed close retry, activity-based XP badges) and RTL/LTR
browser fixtures. [Canonical source and release evidence](35_DASHBOARD_DESIGN_DEV.md#owner-acceptance-corrections--2026-10-11).

## 2026-10-07 — New-program language-pair regression

FR-PATH-005 / UC-PATH-05 -> ProgramsPage -> GET word-packs explicit pair query ->
`test/programs.test.tsx`, `test/word-packs.test.ts` and
`test/integration/program-catalog.integration.test.ts`. New-account availability,
profile mismatch, loading/retry/save errors and preserved owner/profile checks.
[Canonical scope, evidence and rollout](31_LEARNING_PATH_FIDELITY_DEV.md#2026-10-07--new-program-language-pair-discovery).

## 2026-10-07 — Multilingual home illustration

SCR-02 illustration request -> Web `LearningHero`, original/textless hero and
self-hosted fonts -> `test/learning-hero.test.tsx` (asset readiness, ten-language
cycle, RTL/reduced motion, document visibility and cleanup) plus existing
`test/e2e/dashboard-home.spec.ts` (10 viewports). Local implementation only.
[Canonical behavior and evidence](05_WEB_FRONTEND.md#2026-10-07--multilingual-home-illustration).

## 2026-10-07 — Persistent production login restoration

Signed-out login requirement -> Web AuthPage, EmailAuthForm and scoped
auth-production.css -> `test/e2e/auth-layout.spec.ts` (HE/EN, 320/390/1280px)
plus email recovery and focused-learning browser coverage. Shared release source
contains the original restore so subsequent main/DEV branch releases retain it.
[Canonical behavior, incident cause and evidence](05_WEB_FRONTEND.md#2026-10-07--production-login-retained-across-dev-releases).

## 2026-10-07 — Consistent desktop home height follow-up

SCR-02 / FR-UX-001 -> Web `figma-review.css` ->
`test/e2e/dashboard-home.spec.ts` and `test/e2e/ux-navigation.spec.ts`.
Full-width continuation card stays above two secondary cards at every desktop
height; remaining viewport space grows the primary card, eliminating the large
bottom gap and the short-window side layout. Regression checks assert both
viewport fit and footer proximity to the viewport bottom, including selected
and resumed programs and 2560×1440 displays. [Canonical behavior and accessibility limits](17_SCREEN_CATALOG.md#2026-10-07--desktop-home-fits-the-viewport).
Follow-up Web source `57c8160` (based on `660dd21`); no API/schema/provider changes.

## 2026-10-07 — Desktop home viewport layout

SCR-02 / FR-UX-001 -> Web `LiveDashboardPage.tsx` and `figma-review.css` ->
`test/e2e/dashboard-home.spec.ts` and `test/e2e/ux-navigation.spec.ts`.
Viewport fit covers the resting home, continuation artwork, secondary cards,
footer actions and compact sidebar. [Canonical screen behavior and limits](17_SCREEN_CATALOG.md#2026-10-07--desktop-home-fits-the-viewport).
Local working tree based on `c1f3c4b`; no API, schema or provider changes and no
deployment. Local quality gate passed: 236 Vitest / 20 gateway-security cases,
typecheck, lint and build. Browser evidence is recorded in the changelog.

## 2026-10-06 - Canonical teacher playback and smart entry

FR-GUIDED-001/003 -> UC-GUIDED-01 / SCR-10 / SEQ-14 -> Backend `468357129d919b1dcacd15a409ec78d77e69bf68` required generated title, optional legacy stored title -> failure-first strict provider boundary regression plus preserved legacy guided/language PostgreSQL cases. [Actual provider diagnosis and pending rollout](30_FIGMA_FULL_DEV.md#required-generation-title--backend-source-checkpoint).

FR-GUIDED-006 -> UC-GUIDED-01 / SCR-10 -> TeacherVoicePreview -> allowed Blob sample failure/retry/cleanup regression. FR-UX-007 -> UC-UX-05 / SCR-UX-05 -> scoped dashboard/library/unit/pack ready entry -> 320/390/1487px language-preservation cases. Source `gotIt-front@2ad61a31a33cdb52809c85a0b2abd78a6a6de983`; [local gates and live-pending boundary](30_FIGMA_FULL_DEV.md#web-playback-and-entry-follow-up--source-checkpoint).

## 2026-10-06 - Meaning recognition rounds and touch repair

FR-PRAC-007 -> UC-05 / P08 / SCR-03-04 / SEQ-04 -> Web LiveGameSessionPage, LiveDragDropBoard, production styles and eight locale catalogs -> Backend unseen-first matching selection -> live, drag-drop unit/browser and PostgreSQL distinct-round regressions. [Exact source and release evidence](29_MEANING_MATCHING_ROUNDS.md).

## 2026-10-06 - Fullscreen game entry follow-up

Web `9cff6a0f1de1c22da04e6d5ed285171d258457fb` follows the Figma correction. Fullscreen game entry stays contained in RTL; regression now samples the mounted game at animation start/middle/end. 84 viewport cases and local check (207 unit / 20 gateway-security), formatting and zero-finding audit passed. **DEV Live at exact source; delivered CSS and readiness verified; 393/393 local browser cases passed. Linux CI passed 207 unit / 393 browser / 20 gateway-security cases, build/type/lint and zero-finding audit; production excluded.** [Canonical source, behavior and release gate](28_UX_2_1_DEV.md#2026-10-06---game-entry-regression-follow-up).

## 2026-10-06 - Figma fidelity correction, DEV Live

Web `e1948281adabe34d2ff6c4e4dc4f949e90c33436`. FR-UX-003/005/006 and new FR-UX-007 map to failure-first home/lesson geometry, teacher-picker request regression, localized program grouping and HE/EN short-screen response tests. No domain/API authority changed. **DEV Web is Live at this source; authenticated home/program/preparation UI smoke and three DEV readiness endpoints passed. Active voice appearance is fixture-verified; no real provider call was started.** **Historical CI checkpoint: 333 browser passes / 60 initial demo-game overflow failures, resolved and verified by the 9cff6a0 follow-up above.** [Canonical changes and evidence](28_UX_2_1_DEV.md#2026-10-06---figma-fidelity-correction-local-checkpoint).

## 2026-10-06 - UX DEV deployment evidence

FR-UX-001?006 / SCR-UX-01?03 and existing learning screens ? Web `0e88da53f679a142bf040a51b4c428b6652e0a72` ? passing CI run `37429705998` ? DEV deploy `dep-db2al4m0tbcc738i0g6g` ? authenticated dashboard/programs/library/letter-input/history smoke. All intended variants and live provider operations are not individually certified. API/schema/learning policy unchanged. [Canonical DEV release and acceptance](28_UX_2_1_DEV.md#dev-web-release-and-authenticated-smoke-2026-10-06).

## 2026-10-05 - UX 2.1 DEV checkpoint

FR-UX-001–006 → UC-UX-01–04 → P06/P08/P09/P10/P11/P12/P13 → SCR-UX-01/02/03 plus existing learning screens → SEQ-13 → Web `a535a880c3ee8746ebb49d65ce714ed0fcfd8a70` → learning-navigation/library-context/lesson-draft/letter-keyboard/live/private-lesson/ux-navigation tests. API/DB/Chrome contracts unchanged. [Canonical coverage, local verification and deployment blocker](28_UX_2_1_DEV.md).

## 2026-10-05 - Chrome verified email entry points

Chrome `46dff89bbc974d932abc7228f09ce23198954a34`: FR-AUTH-001/009/010 -> popup Web entry points / background registration guard -> test/email-registration.test.ts. Packaged 1.4.5, Store pending. [Canonical](27_EMAIL_AUTH_RECOVERY.md).

## 2026-10-05 - Web email verification and recovery

Web `da913168f85baddc844978412058cf888117e85c`: FR-AUTH-001/009/010 -> UC-01/SCR-01 -> EmailAuthForm, API contracts/gateway -> test/email-auth.test.tsx and test/e2e/email-auth.spec.ts. [Verification and rollout](27_EMAIL_AUTH_RECOVERY.md).

## 2026-10-05 - Email verification and recovery

FR-AUTH-001/009/010 ? UC-01 / SCR-01 / SEQ-01 ? Core auth/email services, challenge migration, email-delivery unit tests and email-auth PostgreSQL suite. Source `core-platform@b2e46bd5bfc95f2da994675492f59571d6fa81b3`. [Behavior, test details and deployment status](27_EMAIL_AUTH_RECOVERY.md).

## 2026-10-05 - Selected-language practice

FR-PRAC-006 / UC-05 / P08 / SCR-03/04 -> Backend `e5f4817b8544b95da739ce4f462e95f50b99689c` (`practice.language.ts`, `practice.service.ts`, PostgreSQL integration regressions) and Web `e3cab2ef89ed2424c71ae961b6a6cbd44399c1e0` (`useLearningLanguage`, Learn/session pages, `learning-language.test.tsx`, `live.test.tsx`, practice-results fixtures). Failure-first regressions and live English/Arabic smart smoke verified. [Canonical behavior and production evidence](26_PRACTICE_LANGUAGE_ISOLATION.md).

## 2026-10-05 - FR-CAP-008 free Google preview

FR-CAP-008 / UC-02A / P04 / SCR-X01 and SCR-X02 -> `gotIt-backend@98136a06cc3aaee14263011e3307ca1f920a21bf`, `capture.routes.ts`, `test/free-google-preview.test.ts` -> authenticated explicit dictionary preview succeeds without vocabulary-write entitlement; save and AI gates remain. [Regression and deployment evidence](10_OPERATIONS.md#2026-10-05---free-google-preview-rollout).

## 2026-10-04 - Dev migration verification

Backend `10602736bdf5422116eb838e57e9d708318156be` migration inventory -> `gotit_dev` 32/32 recorded migrations -> repeat-up zero pending -> schema/privilege, normalization and unique catalog readback. Core `6f4098dcbeb868441a4ed0b9787af1fa84dd5bd6` -> 24/24 records. No code/regression test change was required for applying existing migrations. HTTP readiness is separate evidence and does not validate dev Backend isolation because its configured DB is production. See [operational evidence](10_OPERATIONS.md#2026-10-04---dev-database-migration-catch-up).

## 2026-10-01 — FR-LESS-006

P12, UC-07/UC-11, SCR-10/SCR-PC-00A → `TeacherAvatar.tsx`, `avatarMotion.ts`,
מד השמע ב־`privateLesson.ts`, CSS ונכסי שני המורים → בדיקות avatar-motion,
teacher-avatar, private-lesson-connection, private-lesson ו־Playwright.
מקור: `gotIt-front@67034504f698e0c928ea1b703f5c35a116e5d0dd`;
[ראיות](25_TUTOR_AVATAR_MOTION.md): Render Live ו־smoke של קוד ונכסים עברו;
שיחה קולית חיה ומכשיר פיזי לא אומתו.

## 2026-10-01 — FR-PACK-005 production evidence

`gotIt-backend@10602736bdf5422116eb838e57e9d708318156be` is deployed as Render `dep-davb9j9srm7s73bb3p70`. The dedicated migration and product-only preflight passed, then production readback verified 60×50, 3,000 unique English entries, version 4, the renamed topic and archived/remapped prior progress. Authenticated SCR-16 smoke opened Basic unit 3 and read its 50 entries and existing known/unknown state. This closes the catalog and display acceptance for the observed release; new Hebrew draft meanings still need editorial review. See [23](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — FR-PACK-005 / UC-04B / SCR-16 unique-unit correction

The requested no-duplicate English path maps to `gotIt-backend@10602736bdf5422116eb838e57e9d708318156be`, `migrations/1790800011000_english-unique-catalog.js`, its source/catalog assets, `test/word-packs.test.ts`, `test/integration/practice.integration.test.ts` and `test/integration/english-catalog.integration.test.ts`. The existing `/word-packs*` contracts and Web unit view consume the same pack IDs and API fields. Acceptance: 60×50 entries, 3,000 unique English forms, Hebrew coverage, title **לימוד שפה מאפס**, and no known progress assigned to a changed word or sense. Saved old associations are archived and exact matches restored. Local/unit/PostgreSQL evidence passed; production migration and smoke remain pending at this checkpoint.

## 2026-10-01 - SCR-16 footer readability

`gotIt-front@5bb3f95e7bd16c252d5b57f1d8ec537c2217d99c` maps the bulk-known action readability requirement to `src/production.css` and the 320px/525px/1920px modal checks in `test/e2e/responsive.spec.ts`. The new check enforces at least 100px of width per footer action. Local Web check passed (165 Vitest, 16 gateway, typecheck, lint, build) and targeted responsive passed 1/1. Preceding `e519242` is production verified for the Hebrew copy and reversible two-word known/undo flow in Render `dep-dava57ghfsis73c06h0g`; this layout commit's deploy is pending.

## 2026-10-01 - FR-PACK-006 / UC-04C / SCR-16 bulk known correction

`gotIt-front@4512a93c648867af130c973867fdecfb09f96a1e` maps the corrected selected-word behavior to `src/pages/EnglishLearningPathPage.tsx`, eight locale catalogs, `test/live.test.tsx` and `test/e2e/responsive.spec.ts`. The Web uses existing Backend `PUT /word-packs/:id/known` (`gotIt-backend@14012a0`); Backend `d8d930a` empty `POST /add` support remains but is not triggered by the preview. Regression includes failed-write retry, selected-ID scope, preserved links and 320px/525px/desktop layout. Local check: 164 Vitest, 16 gateway, typecheck/lint/build; targeted responsive 1/1. Deploy pending at this source checkpoint.

## 2026-10-01 — FR-AUTH-011 persistent Web session

`gotIt-front@9fb80b2`: `src/lib/api.ts` and `src/context/AppContext.tsx` implement SCR-01/UC-01 restoration from browser local storage, with regressions in `test/api.test.ts` and `test/app.test.tsx`. Local focused tests and build passed. Render `dep-dav9obaj9qps73e5j320` is Live at the exact SHA and public readiness passed; authenticated browser restart remains pending. Core's default absolute refresh expiry remains 30 days.

## 2026-10-01 - FR-PACK-006 production evidence

Backend `gotIt-backend@d8d930a7dfbeb01f8f951359c67a3b837fcc99f7` is Live on Render `dep-dav9ef1srm7s73eegcng`; Web `gotIt-front@623202a3e1f5c51b71baf12bd1c78c4a0967860b` is Live on `dep-dav9f0lg1s2s73couufg`. Public readiness and path checks passed. Authenticated SCR-16 smoke verified two-word selection, clear/disabled states and removal/re-addition of an existing link, restoring the original state. PostgreSQL regression covers clearing the final link. Maps FR-PACK-006 / UC-04C to production UI plus Backend contract evidence.

## 2026-10-01 - FR-PACK-006 / UC-04C / SCR-16

`gotIt-front@623202a3e1f5c51b71baf12bd1c78c4a0967860b` maps the multiword unit request to `EnglishLearningPathPage.tsx`, responsive CSS, eight UI catalogs, `test/live.test.tsx` and `test/e2e/responsive.spec.ts`. Backend `d8d930a7dfbeb01f8f951359c67a3b837fcc99f7` accepts the zero-ID replacement and has schema/PostgreSQL regressions. Web check (161 Vitest, 16 gateway) and two targeted Playwright checks passed; exact-commit deployment and authenticated live smoke pending.

## 2026-10-01 — FR-PACK-005 selected-word removal backend

`gotIt-backend@d8d930a7dfbeb01f8f951359c67a3b837fcc99f7` maps the requested remove-only-selected action in SCR-16 to the existing transactional pack selection replacement and its newly accepted empty `entryIds` payload. Source: `src/modules/word-packs/word-packs.validation.ts`; regressions: `test/word-packs.test.ts`, `test/integration/practice.integration.test.ts`. 207 fast and 59 PostgreSQL tests passed locally; production deployment and authenticated smoke are pending.

## 2026-10-01 — SCR-16 production deployment evidence

The Hebrew path name and preview alignment `gotIt-front@5dd490426768c983c8eef368e2f512ea2b9a780c` are deployed as Render `dep-dav8pnk9v7es73fjv47g` (Live, exact source SHA). Public route and `/ready` passed; served CSS and JS contain the changed rules and text. Authenticated visual unit smoke remains unverified because the production browser presented Login.

## 2026-10-01 — SCR-16 path name and preview controls

`gotIt-front@5dd490426768c983c8eef368e2f512ea2b9a780c` maps the requested Hebrew path name and SCR-16 unit preview alignment to `src/locales/he/translation.json`, `src/production.css`, `test/live.test.tsx` and `test/e2e/responsive.spec.ts`. The local gate passed 160 Vitest, 16 gateway and two targeted Playwright tests across 320px, 525px and desktop. Exact-SHA production deployment and visual smoke remain pending.

## 2026-10-01 — SCR-16 Web release evidence

The FR-PACK-005/SCR-16 one-click layout fix `gotIt-front@383482331ca895c1491123643138bd0973fd7395` is Live on Render `dep-dav4nrgjo6nc73fgnt9g`. Public route/health and served CSS/JS asset smoke passed; post-deploy authenticated visual rendering remains unverified because the signed-in tab was unavailable. Local component and 320px/1920px layout regressions plus 375 responsive checks passed. Backend sense smoke had passed earlier on its exact release.

## 2026-10-01 — FR-PACK-005 readable one-click controls

`gotIt-front@383482331ca895c1491123643138bd0973fd7395` maps SCR-16 per-word known-button readability to `EnglishLearningPathPage.tsx`, `production.css`, `test/live.test.tsx` and `test/e2e/responsive.spec.ts`. Local 160 Vitest, 16 gateway and 375 Playwright checks passed. Backend sense handling is production verified on `10bf197`/Render `dep-dav4i2p7lnhs73aqouc0`; Web visual deployment remains pending at this checkpoint.

## 2026-10-01 — FR-PACK-005 contextual sense correction

`gotIt-backend@10bf19712bc9831a77dd9672c5f78701577a2966` maps the named English-unit content and already-known skip requirement to forward migration `1790800010000`, its 213-row correction asset, the sense-aware known-entry join, `test/word-packs.test.ts`, and `test/integration/practice.integration.test.ts`. The latter verifies that month `May` stays separate from modal `may`, while identical modal senses propagate. Local 207 fast/59 PostgreSQL tests passed; production verification pending at this checkpoint. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — FR-PACK-005 migrator compatibility trace

`gotIt-backend@8db500a5594fbc99c1d3e104701b31bd37c372b0` maps the protected first-known-word flow to the product-profile FK and standard profile initialization. `test/integration/practice.integration.test.ts` covers no prior profile, scoped state, cross-unit propagation and reversal; local 206 fast/59 PostgreSQL tests passed. The initial production migration failed on a Core schema permission denial before replacing catalog content; corrected migration retry and deploy remain pending. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — FR-PACK-005 Web trace

`gotIt-front@cbc5bac2a374e150c3d1ef31e77041cba27f387e` maps FR-PACK-005 / UC-04B / SCR-16 to `/english-learning`, `EnglishLearningPathPage.tsx`, the additive word-pack parser, eight locale catalogs and `test/live.test.tsx`. The test covers unit names, full-unit and per-entry known actions, reversal and the unknown-only install payload. Local Web check (160 Vitest, 16 gateway) and 374 responsive checks passed. Backend source is `gotIt-backend@14012a0`; production verification is pending. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — FR-PACK-005 backend trace

`gotIt-backend@14012a0c6683dde3659bf9e239a7c016adef9a0b` maps FR-PACK-005 / UC-04B / SCR-16 to migrations `1790800008000` and `1790800009000`, the 60-unit catalog asset, `PUT /api/v1/word-packs/:id/known`, additive `GET` progress/entry fields, and known filtering in pack practice. Regression: `test/word-packs.test.ts` and `test/integration/practice.integration.test.ts`, plus migration down/up in the disposable PostgreSQL suite. Backend gates passed (206 fast, 59 integration); Web commit and production verification are pending. Canonical detail: [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 - SCR-00 shell assessment placement

`gotIt-front@d2d59437d57580ba3e9db5b8cdc933baf798b2db` maps the removal of duplicate lesson-level UI and generic live notice to `src/components/AppShell.tsx`, `src/styles.css`, and `test/app-shell.test.tsx`. The top-bar assessment link and Free/demo notice cases passed locally in 159 Vitest tests; 374 Playwright responsive checks and 16 gateway tests passed. No API or data migration.

Render deployment `dep-dav3tlnpn0mc73a0fp90` reports `Deploy succeeded | Live` for the exact source SHA. Production Web `/ready` returned HTTP 200. An authenticated `/dashboard` browser reload showed the English A2-B2 assessment in the top bar, no sidebar assessment card, and no generic live-account notice.

## 2026-10-01 — SCR-16 unit identity

`gotIt-front@66767de` maps the level-identification requirement on each English path card to `EnglishLearningPathPage.tsx`, `production.css`, and the Basic/Advanced combined-card regression in `test/live.test.tsx`. Production `satellite` data was checked separately and remains Advanced unit 5. Local Web check passed. Render deployment `dep-dav2m90jo6nc73f7uefg` is Live for that SHA; `/ready` returned 200, and the authenticated browser showed both card labels and `satellite` in the Advanced unit 5 preview. No API or data migration.

## 2026-10-01 — FR-PACK-004 production activation

Backend `74eb91d` and Web `4da3411` are deployed. Migrations `6000` and `7000` ran with the dedicated role after local schema/full backups and read-only preflight. PACK-01/FR-PACK-004 and SCR-16 were verified in production by exact data counts (3 tracks, 60 packs, 3,000 entries, 50 each), both `/ready` endpoints, and authenticated first/last unit previews. The test-account 50-entry installation remains unverified in production. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Initial FR-PACK-004 deployment gap (resolved)

Backend `74eb91d` and Web `4da3411` were initially observed with a healthy but empty route and 9 topics. The dedicated credential was found in the ignored provisioning file and the content migration completed as recorded above.

## 2026-10-01 — FR-PACK-004 / UC-04 / SCR-16

`gotIt-front@4da34116f8b5c6242d5e7ace61f63493ebf185af` maps the dedicated English course requirement to `/english-learning`, `EnglishLearningPathPage.tsx`, existing `/api/v1/word-packs*`, existing catalog/progress tables, and `test/live.test.tsx`. Source path slugs tolerate the original and renamed catalog during rollout. Local Web check passed; production deploy and authenticated catalog smoke remain unverified. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — PACK-01 English path data correction

`gotIt-backend@74eb91d5691b357cbbe60e8262135977a5d2921f` maps the requested course name and corrected Hebrew meanings to `word_topics`, `word_pack_entries`, migrations `1790800006000` and `1790800007000`, `test/daily-english-catalog.test.ts`, and the PostgreSQL catalog subtest in `test/integration/practice.integration.test.ts`. API shape is unchanged. Local gates passed as recorded in [11_TESTING](11_TESTING.md); production migration and smoke remain open.

## 2026-10-01 — Initial English learning catalog trace

The Hebrew-to-English path request maps to existing PACK-01, the word-pack process, `SCR-07`, `/api/v1/word-packs*`, and the existing pack tables. `gotIt-backend@ba9ab573749d7a2705f44738c40b45d4d30c777a` supplies the catalog migration and `test/daily-english-catalog.test.ts`; it does not supply a dedicated path screen. Production migration/smoke are unverified. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — FR-LIB-008 visual correction

`gotIt-front@adb2011869d851c3e01dc0dfa247e06084604dbe` addresses
the SCR-05/06 RTL alignment failure for UC-13. The changed
`LiveVocabularyPage.tsx`, `production.css`, and `test/live.test.tsx`
connect source and guide in one reading group. Web check passed locally
(154 Vitest, 16 gateway). Render deployment `dep-dauormu0tbcc73c43lkg`
was observed Live on 2026-10-01 and the corrected English alignment was
confirmed in the live browser. Arabic-to-Hebrew follow-up data readback
confirmed 12/12 populated items; live SCR-05/06 smoke confirmed the reading
guide for an Arabic item in the list and detail.

## 2026-10-01 — FR-LIB-008 / UC-13 / SCR-05 and SCR-06

Web `gotIt-front@c585b8860756e739859137d6e391643c321c5282`
maps the additive library phonetic fields to the list and detail guide.
`test/live.test.tsx` verifies Hebrew guide placement and rejects the
`hebrew_niqqud` scheme. `npm.cmd run check` passed locally
(154 Vitest, 16 gateway). The backend trace and 84/84 data readback are
recorded below. The Web commits were observed Live on Render and the live
vocabulary list/detail showed saved reading guides on 2026-10-01.

## 2026-10-01 — Vocabulary reading guide

Initial pilot: owner-scoped English expressions can carry a Hebrew reading guide
in existing phonetic columns. Backend source:
`gotIt-backend@c138f5464de818552a54ca584c43ccdaee980da0`;
`library.repository.ts` list fields; regression:
`test/integration/practice.integration.test.ts` (owner and foreign user).
84/84 active English items in the requested account were populated and read
back in the production database. Backend deployment
`dep-dauope8jo6nc73e0n2dg` was observed Live for this commit and `/ready`
returned HTTP 200. Web rendering and Arabic follow-up evidence are recorded
above.

## תיקון רצף השיעור — 2026-09-30

PLQ-01/02/03/05 מקושרות ל־private-lesson.prompt/service ולבדיקות private-lesson
ו־courses ב־Backend; PLQ-04 מקושרת ל־PrivateLessonFlow, PrivateLessonPage ולבדיקות
flow/component/browser ב־Web. ההגדרות והגבולות הקובעים: [22, סעיף 9](22_PERSONAL_COURSES_IMPLEMENTATION.md).

## תוספת קורס אישי — 2026-09-30

FR-PC-001–005 ממפות את PC-01–28 למודול `courses`, למסכי CoursePage/HomeworkPage,
ל־12 נתיבי API ול־learning_documents/learning_commands. פירוט דרישה→מימוש→בדיקה
ב־[22, סעיף 7](22_PERSONAL_COURSES_IMPLEMENTATION.md); תוצאות סופיות ב־[11](11_TESTING.md).
מצב: ממומש ונבדק מקומית, טרם נפרס; קבלת ספק, מכשיר ואיכות פדגוגית נשארות נפרדות.

PC-01–04 ו־PC-13–14 מכוסים גם בזרימת בחירת סוג מסלול ומטרה, חזרה לקורס הפעיל
והמשך ישיר מסיום התרגול. בדיקות הקורס ב־Backend וב־Web מכסות דילוג על שאלות
שכבר נענו, בידוד היסטוריה ותרגול לפי קורס וקישור לשיעור הבא שנבחר בשרת.
[החוזה והזרימה](22_PERSONAL_COURSES_IMPLEMENTATION.md).

## 1. דרישה → מימוש

| ID                    | דרישה                             | רכיב               | API                                     | נתונים                             | בדיקה עיקרית                                                                                                                                                                       | מצב                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| --------------------- | --------------------------------- | ------------------ | --------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AUTH-01               | register/login מבודד application  | Core               | `/auth/register`,`/login`               | users, credentials, sessions       | core auth integration                                                                                                                                                              | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| AUTH-02               | Google Web + Extension            | Core/Web/Chrome    | `/auth/google*`                         | provider clients, identities       | google auth suites + live                                                                                                                                                          | ממומש; live config נדרש                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| AUTH-03               | Facebook                          | Core/Web           | `/auth/facebook`                        | identities                         | `gotIt-front/test/facebook.test.tsx` (blank App ID override, full-SDK readiness, explicit popup over FedCM, load/login timeout, late callback, retry), Core Facebook suites + live | Web popup/timeout/retry verified at `7c956aa2e517aed331d98ce9228860bb1afb8f3c`. Core secret repair Live in `dep-davots49v7es738kolqg` at `6f4098dcbeb868441a4ed0b9787af1fa84dd5bd6`: Meta app credential, real owner-account Facebook exchange twice, session/profile and readiness returned 200; logout 204, repeat login and invalid-token 401 passed. Public Meta verification/publication and non-role acceptance remain pending ([evidence](24_FACEBOOK_LOGIN_ROLLOUT.md)) |
| AUTH-04               | email verification/reset          | Core/Web           | TBD                                     | TBD                                | TBD                                                                                                                                                                                | מתוכנן P0                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| BILL-01               | plans/status/trial                | Core/clients       | `/billing/plans`,`/status`              | billing tables                     | billing/access tests                                                                                                                                                               | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| BILL-02               | checkout/webhook/portal           | Core/Web           | billing mutations                       | checkout/subscription/events       | webhook + live Paddle                                                                                                                                                              | ממומש; rollout נדרש                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| BILL-03 / FR-BILL-006 | Free status-only in billing UI    | Web                | Core plans + status                     | none                               | `gotIt-front/test/billing-page.test.tsx` (Free and paid states), `npm run check`; Render `dep-dav2137pn0mc739o6l30`, `/ready`, billing asset smoke                                 | local pass at `gotIt-front@196cf9593cda52360160d620d02091071b421ce5`; deployed asset verified; authenticated UI smoke pending                                                                                                                                                                                                                                                                                                                                                   |
| CAP-01                | contextual preview                | Backend/Web/Chrome | `/captures/preview`                     | enrichment_runs                    | enrichment/capture tests                                                                                                                                                           | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| CAP-02                | sense-safe save                   | Backend/clients    | `/captures`                             | items/translations/occurrences     | integration + replay                                                                                                                                                               | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| LIB-01                | browse/filter/edit/bulk           | Backend/Web        | `/learning-items*`                      | vocabulary tables                  | library/client tests                                                                                                                                                               | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| PACK-01               | leveled word packs                | Backend/Web        | `/word-packs*`                          | pack tables                        | word-pack tests                                                                                                                                                                    | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| PRAC-01               | server-authoritative exercises    | Backend/Web        | `/practice/*`                           | sessions/exercises/attempts        | practice integration                                                                                                                                                               | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| PRAC-02               | cross-day smart matching rotation | Backend/Web        | `/learning/queue`, `/practice/sessions` | current-revision matching attempts | practice integration: next-day queue after correct board; production-data read-only smoke                                                                                          | Deployed; authenticated HTTP smoke pending                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| LEARN-01              | five-skill evidence + mastery     | Backend/Web        | `/learning/*`                           | progress/effects/events            | learning tests                                                                                                                                                                     | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| GAME-01               | XP/level/streak                   | Backend/Web        | dashboard/gamification                  | XP/daily/gamification              | learning/dashboard tests                                                                                                                                                           | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| READ-01               | AI reading + quiz                 | Backend/Web        | `/reading*`                             | generated content                  | reading/client tests                                                                                                                                                               | ממומש; provider acceptance נדרש                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| SPEECH-01             | TTS/pronunciation                 | Backend/Web        | audio/assessments                       | attempt receipts                   | speech tests + device                                                                                                                                                              | ממומש; live/device נדרש                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| IMG-01                | relevant study image              | Backend/Web        | study image                             | item/image assets                  | provider relevance tests                                                                                                                                                           | ממומש; live eval נדרש                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| LESSON-01             | Realtime private lesson           | Backend/Web        | `/private-lessons*`                     | lesson tables                      | lesson suites + live                                                                                                                                                               | ממומש; live/device נדרש                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| TRANS-01              | export/import                     | Backend/Web        | `/export`,`/import`                     | items/receipts                     | transfer/client tests                                                                                                                                                              | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| EXT-01                | capture from page                 | Chrome             | capture APIs                            | browser storage                    | extension verify + manual                                                                                                                                                          | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| PRIV-01               | export/delete/retention           | all                | export + TBD delete                     | all user data                      | legal/delete acceptance                                                                                                                                                            | חלקי                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| OPS-01                | health/readiness/shutdown         | services           | `/health`,`/ready`                      | —                                  | health/gateway tests                                                                                                                                                               | ממומש                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| OPS-02                | monitored restoreable production  | Ops                | —                                       | backups/logs/metrics               | restore/incident drill                                                                                                                                                             | פתוח P0                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

## 1.1 עקיבות תהליך ומסך

| Requirement group       | Process IDs | Screen IDs                 | Sequence IDs   |
| ----------------------- | ----------- | -------------------------- | -------------- |
| Identity/session        | P01–P03     | SCR-01, SCR-00, SCR-11     | SEQ-01, SEQ-02 |
| Capture/library         | P04–P06     | SCR-05–SCR-07, SCR-X01–X03 | SEQ-03, SEQ-05 |
| Packs/practice/learning | P07–P09     | SCR-02–SCR-04, SCR-08      | SEQ-04, SEQ-09 |
| Reading                 | P10–P11     | SCR-09, SCR-04             | SEQ-06         |
| Private lesson          | P12–P13     | SCR-10, SCR-00             | SEQ-07         |
| Billing                 | P14         | SCR-13, SCR-14, SCR-00     | SEQ-08         |
| Transfer                | P15         | SCR-12                     | SEQ-10         |
| Release/operations      | P16         | n/a                        | SEQ-11         |

## 2. בעלות RACI מוצעת

דרישות שאושרו ומומשו מקומית: [קורסים אישיים ושיעורי בית](21_PERSONAL_COURSES_AND_HOMEWORK_PROPOSAL.md).
קריטריוני PC-01–PC-28 במסמך זה מקשרים את הרחבת P08–P09/P12–P13 למסכי SCR-PC-00A–00B,
SCR-PC-01–04 ול־SCR-10. הם כוללים סשן היכרות בכתב ובקול, אישור העדפות לפני יצירה
ואישור תוכנית או בקשת שינויים לפני הפעלה. ראיות הבדיקה וגבולות המימוש נוספו ב־
[22](22_PERSONAL_COURSES_IMPLEMENTATION.md), בנפרד מטבלאות ה־baseline ההיסטוריות.

| תחום                  | Responsible         | Accountable       | Consulted              |
| --------------------- | ------------------- | ----------------- | ---------------------- |
| Core identity/billing | Core engineer       | Platform owner    | Security, Finance      |
| Learning domain/API   | Backend engineer    | Product tech lead | Learning expert        |
| Web UX/gateway        | Frontend engineer   | Product tech lead | Design, Security       |
| Extension/Store       | Extension engineer  | Product tech lead | Privacy, Support       |
| Data/migrations       | Backend/Core owners | Platform owner    | DBA/Ops                |
| Providers/AI quality  | Backend engineer    | Product owner     | Privacy, Finance       |
| Security/privacy      | Security owner      | Business owner    | Legal, all engineering |
| Release/observability | Ops owner           | Platform owner    | all engineering        |

שמות אנשים ותאריכים יתווספו בתכנון release; הטבלה אינה מקצה סמכות בפועל.

## 3. Baseline Verification — 2026-09-29

| Repo          | Commit    | Worktree בעת המיפוי | Gate בהרצה זו                                            |
| ------------- | --------- | ------------------- | -------------------------------------------------------- |
| gotIt-backend | `9f57e7e` | clean               | typecheck, 140/140 tests, build — עבר                    |
| gotIt-front   | `c410a90` | clean               | typecheck, lint, 97/97 tests, build, 13/13 gateway — עבר |
| core-platform | `1e9d259` | clean               | typecheck, 26/26 tests, build — עבר                      |
| gotIt-chrome  | `d6659b1` | clean               | typecheck, 28/28 tests, build, package verify — עבר      |

Release 1.4.4 של `gotIt-chrome@e8d70a45246d7a191e66e784bb0a47774d8076f6`
מעדכן את ראיית EXT-01 לאריזת החנות: `npm run verify` עבר עם 39/39 בדיקות,
ו־`npm run package` בדק את ה־manifest מתוך ה־ZIP הסופי, ללא מפתח ובגרסה
הצפויה. הזהות הקבועה של `dist` אומתה בנפרד. ה־ZIP טרם הועלה לחנות;
בדיקת translation/settings מחוברת מתוך מועמד החנות עוד נדרשת.

ההרצה אינה כוללת integration suites שדורשים PostgreSQL, את 276 בדיקות Playwright
הרספונסיביות, או acceptance חי מול OAuth/Paddle/AI/Speech. build ה־Web עבר עם
אזהרת performance על chunk ראשי גדול מ־500KB; היא אינה שגיאת build אך רשומה ב־Roadmap.

## 4. Contract Drift Register

| ID       | פער                                                          | השפעה                             | תיקון מוצע                             |
| -------- | ------------------------------------------------------------ | --------------------------------- | -------------------------------------- |
| DRIFT-01 | תוקן בסבב קורסים: קטלוג 68 נתיבים, כולל 7 lesson ו־12 course | בדיקת ספירה/ייחודיות ו־HTTP נוספה | יצירה אוטומטית מתוך mounts עדיין הרחבה |
| DRIFT-02 | תוקן Backend README ל־39 טבלאות לאחר מיגרציית קורסים         | ספירה מאומתת ב־PostgreSQL         | baseline הישן היה 37                   |
| DRIFT-03 | Extension README מזכיר current 41-route release              | נתון היסטורי                      | להפנות ל־API catalog generated         |
| DRIFT-04 | מסמכים היסטוריים כוללים סטטוסים ישנים                        | החלטות עלולות להתבסס על snapshot  | הפרויקט הזה הוא entrypoint חדש         |

## 5. עדכון המטריצה

בכל שינוי משמעותי:

1. הקצה ID לדרישה.
2. עדכן component/API/data/test.
3. סמן status רק לפי evidence.
4. הוסף migration/compatibility/rollout אם נדרש.
5. עדכן CHANGELOG ו־baseline commit לאחר release.

2026-10-02: `gotIt-front@3fa4da4f31023682c9308d686fb04dbb0676b590` slows avatar lip response for FR-LESS-006; locally verified (173 Vitest, 16 gateway, 2 avatar Playwright). Exact SHA is Live on Render; production delivered-code/readiness smoke passed. See [canonical behavior and regression evidence](25_TUTOR_AVATAR_MOTION.md).

2026-10-02 follow-up: `gotIt-front@3ec2d2899e4cf6504e65aba01f19e425c9a87942` further slows FR-LESS-006 avatar lips; 173 Vitest, 16 gateway and 2 avatar browser tests passed. Exact SHA is Live; production readiness and delivered-code smoke passed. [Current thresholds and evidence](25_TUTOR_AVATAR_MOTION.md).

## 2026-10-06 — DEV UX dependency release gate

Web `0e88da53f679a142bf040a51b4c428b6652e0a72` adds source-map offset security
regressions to the existing release quality gate and patches the locked dependency.
FR-UX-001–006 behavior and APIs are unchanged. Tests and owner-controlled DEV TLS
credential/deployment evidence are tracked in [the canonical checkpoint](28_UX_2_1_DEV.md).

# Guided learning traceability — 2026-10-06

| Requirements          | Implementation / tests                                                                                                                                                     | Status                                                                                                                                            |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-GUIDED-001–005     | private-lesson activity/service/repository/routes; private-lesson-activity/unit tests; guided-lessons PostgreSQL tests; SEQ-14; Web LessonWorkspace/Summary and guided E2E | Backend 4683571 / Web 7c68ca1 Live in DEV; actual guided start/stages/replay/report/cleanup pass; live review regrading/physical mic not verified |
| FR-GUIDED-006         | voiceSample + private-lesson-voice-sample / Blob preview tests                                                                                                             | Unit provider bounds/cleanup and actual TTS sample/playback accepted in DEV                                                                       |
| FR-UX-007 / FR-UX-010 | practice validation/service, lesson repository, reading queue; practice integration language/pack cases                                                                    | Backend locally/integration verified                                                                                                              |
| FR-UX-008             | course.words + course-words unit/PostgreSQL cases                                                                                                                          | Owner/normalized multiple-meaning boundaries verified                                                                                             |
| FR-UX-009             | profile validation/repository/types + profile integration legacy merge/isolation                                                                                           | Owner persistence verified                                                                                                                        |

[Canonical requirement criteria, exact source SHA and release evidence](30_FIGMA_FULL_DEV.md). Web 2559d5b adds CourseJourney, approved unit words, scoped SmartPracticeReadyPage, account/minutes and persisted InterfacePreferences; 224 unit/20 gateway/nine new browser cases pass. Complete browser/CI/deployment gate remains pending; fixture counts do not imply individual acceptance of every design frame.

Latest checkpoint: Backend `4683571` and Web `2ad61a3` Live in DEV; real guided
start/stages/replay/report/history/temporary-row cleanup and teacher sample pass.
FR-GUIDED-005 -> summary homework -> `7c68ca1` -> guided browser contrast regression
fails before/passes after at three widths. FR-UX-007 keeps selected report-word scope
through pace/session; FR-UX-009 existing choices survive save. Full Web 406/406 and
Linux CI pass at `2ad61a3`; contrast follow-up deployment pending.
[Canonical exact evidence and unverified boundaries](30_FIGMA_FULL_DEV.md#real-guided-acceptance-and-contrast-follow-up--2026-10-06).

Final `7c68ca1` Live/CI success supersedes the pending rollout above. FR-UX-007
independent article quiz -> saved reading -> letter/delete/capacity input -> actual
server correct/+8 XP grading; FR-UX-009 retained preferences/save success; reading
provider configuration repaired only in DEV. [Current exact release and acceptance](30_FIGMA_FULL_DEV.md#final-deployment-and-authenticated-smoke--2026-10-06).

## 2026-10-06 — DEV learning-path correction

FR-PATH-001/002 → server journey/image contracts → unit and real PostgreSQL regressions. See [canonical contract and exact source](31_LEARNING_PATH_FIDELITY_DEV.md).

Web 914aa06 maps FR-PATH-003/004/005 to live smoke and 413 passing CI browser regressions. Memorization full-shell image/control regression covers the subsequently observed flex compression. [Exact source, behavior and release evidence](31_LEARNING_PATH_FIDELITY_DEV.md).

## 2026-10-06 — Practice clarity / native reading guides

[Canonical behavior, exact source commits, API/provider/data bounds and verification evidence](32_PRACTICE_CLARITY.md). Backend and Web are implemented and locally verified; source publication and deployment remain pending release-target clarification. No new deployment verified.

## 2026-10-06 — Unit study source checkpoint

FR-UNIT-001/002 → WordPackStudyService / UnitWordBrowser / EnglishLearningPathPage / LiveLearnPage → word-pack-study, unit-study.integration and unit-study browser regressions. [Contract, source and verification](32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-07 - Private lesson conversation room

FR-LESS-007/008/009 -> UC-07 -> P12/P13 -> SCR-10 -> SEQ-16 -> LessonWorkspace, PrivateLessonPage, privateLessonText -> lesson-workspace/private-lesson-text/private-lesson/guided-lesson/private-lesson-flow tests. [Contract and evidence](33_PRIVATE_LESSON_CONVERSATION_DEV.md).

## 2026-10-07 ? DEV practice hub restoration

SCR-03 / UC-05 / P08 / FR-PRAC-006 ? Web `LiveLearnPage`, isolated `learn-restored.css` ? existing live language, Figma family, navigation and unit-scope regressions. No API/schema/learning-policy change. [Canonical behavior and release evidence](34_PRACTICE_HUB_RESTORATION_DEV.md).

## 2026-10-11 — DEV dashboard design

SCR-01 / UC-05 / UC-06 / FR-DASH-DEV-001–005: the approved program and personal-word dashboards reuse existing server mechanisms, with an exact DEV hostname boundary. [Canonical behavior, tests and release status](35_DASHBOARD_DESIGN_DEV.md).

## 2026-10-11 ? Approved DEV practice design

SCR-03 / UC-05 / P08 / FR-PRAC-006 -> Web `DevPracticePage`, `practiceDesignEnabled`, scoped shell/styles, eight catalogs and original illustrations -> unchanged practice/dashboard APIs -> host-boundary, selected-word/return, server-goal, resume/status and stale-language regressions. [Canonical behavior and release evidence](36_PRACTICE_DESIGN_DEV.md).

## 2026-10-11 - Focus games in DEV

FR-FOCUS-DEV-001 through 005 -> UC-05 -> P08 -> SCR-04 -> SEQ-17 -> DevFocusGamePage/useFocusSession/focusPractice -> focus-games.test.tsx and design-qa.md. External provider acceptance is unverified. [Canonical contract and evidence](37_FOCUS_GAMES_DEV.md).

2026-10-11 DEV practice entry correction: library languages absent from profile capabilities now use real profile preferences; five direct game cards replace unfinished placeholders. Twelve regressions and the full 284-unit / 20-gateway suite passed. Real DEV acceptance is tracked in [37](37_FOCUS_GAMES_DEV.md#dev-entry-regression-and-correction-2026-10-11).

## 2026-10-11 - Owner game-design corrections (local)

FR-FOCUS-DEV-006 / SCR-04 / UC-05 / P08 -> DevFocusGamePage, useFocusSession, Modal and scoped CSS -> test/focus-games.test.tsx regressions for exit/focus, pending dashed matching, animated next card and completion over retained board; full check 287 unit / 20 gateway and local Chrome fixtures. DEV release pending. [Canonical behavior and verification](37_FOCUS_GAMES_DEV.md#owner-game-design-corrections--2026-10-11-local-unreleased).

### DEV practice alignment — 2026-10-12

FR-FOCUS-DEV-007 → SCR-04 / UC-05 / P08 → useFocusSession, FocusListeningGame, DevFocusGamePage, focus-alignment.css → focus-games and letter-input regressions plus viewport/live DEV evidence. See [canonical scope and evidence](37_FOCUS_GAMES_DEV.md#owner-plan-versus-dev-alignment--2026-10-12).

### Session-end video correction ? 2026-10-12

FR-FOCUS-DEV-008 ? SCR-04 / UC-05 / P08 ? DevFocusGamePage, useFocusSession, focus-alignment.css ? focus-games.test.tsx Audio.play/speech and animated gift regressions plus Chrome geometry/visual checks. [Canonical behavior, scope and evidence](37_FOCUS_GAMES_DEV.md#session-end-reference-video-and-cloze-audio--2026-10-12).

## 2026-10-12 — My Words DEV

FR-LIB-DEV-001 → SCR-05/06 / UC-03 / P06 / SEQ-13 → DevMyWordsPage, myWords, library repository/validation → five UI regressions, 34 PostgreSQL practice tests and same-viewport source/implementation visual QA. [Canonical behavior, API, validation and DEV release evidence](38_MY_WORDS_DESIGN_DEV.md).

2026-10-12 FR-FOCUS-DEV-008 clarification: annotated green target is the central `.xpbig img`, superseding the header target. [Canonical clarification and evidence](37_FOCUS_GAMES_DEV.md#central-reward-coin-destination-clarification---2026-10-12).

## 2026-10-12 - Illustrated My Programs (DEV)

DEV programs now derive card content/progress from existing resources, generate scoped AI covers and language-specific Mohi, and preserve the fixed shared header. API, cache/privacy invariants, responsive QA, checks and rollout are owned by [39 - Programs design DEV](39_PROGRAMS_DESIGN_DEV.md).

2026-10-13 NFR-NAV-DEV-001 -> SCR-05/06 and My Programs / UC-03 / P06 -> resourceCache, useCachedResource, navigationResources, AppShell -> resource-cache.test.tsx, program-artwork-cache.test.ts and authenticated DEV repeated-navigation timings. [Canonical evidence](39_PROGRAMS_DESIGN_DEV.md#navigation-loading-correction---2026-10-13).

## 2026-10-13 - DEV program chooser

The screenshot-based, dynamic new-program chooser is implemented and locally verified in Web. Final desktop/mobile/browser QA passed after reconnection; the new chooser is now deployed and authenticated navigation is verified in DEV. See [canonical behavior and evidence](40_PROGRAM_CHOOSER_DEV.md).

## 2026-10-13 - Program map DEV

FR-MAP-DEV-001/002, UC-MAP-DEV-001, NFR-MAP-DEV-001 -> Web
EnglishLearningPathPage / ProgramUnitMap / ProgramMapSidebar / programMapModel ->
nine program-map component/model tests, 350-case suite, 21 gateway checks and
desktop/mobile browser evidence. [Canonical scope and status](41_PROGRAM_MAP_DESIGN_DEV.md).
No API/schema/learning-policy change.

## 2026-10-14 - Settings reference design in DEV

SCR-11 now has the approved category navigation and profile layout in Web DEV,
with existing supported settings, isolated category saves, eight locales and
320px RTL/LTR. Unsupported account actions remain explicitly unavailable per
owner selection. No API/schema/Core/Backend/Chrome change. Local validation and
exact deployment status are owned by the [canonical settings contract](42_SETTINGS_DESIGN_DEV.md).

## 2026-10-14 - Independent Admin Console foundation

Created a separate React-admin/Node administration foundation with Core-authenticated access, eight explicit module connection states, read-only gateway, CI and a Render Web Service Blueprint. Owner-service management APIs and writes remain deferred. Local checks include 23 tests, build, clean dependency audit, official Blueprint schema validation and isolated desktop/mobile browser QA. [Canonical scope and evidence](43_ADMIN_CONSOLE_FOUNDATION.md).

## 2026-10-16 - Admin Google sign-in, locally verified

Admin UI Google credential callback -> same-origin `/admin-api/auth/google` -> existing Core `/api/v1/auth/google` -> independent trusted `/auth/me` admin check. Public client configuration, scoped GIS CSP and rejection/retry states are implemented in `gotit-admin`; no Core/account/role changes. TypeScript, 31 tests, build, Blueprint validation and mocked local browser flow passed. Published to main; final CI passed and Render served the new Google configuration/build/referrer policy. After the owner registered the origin, real Google button loading and opening the official sign-in page passed without origin denial. Full account login/Core admin-role acceptance remains owner acceptance. [Canonical publication evidence](43_ADMIN_CONSOLE_FOUNDATION.md#google-publication-and-live-check-2026-10-16).

## Operational administration, 2026-10-16

The owner requested completing all eight Admin capabilities, including editing and
program creation. The cross-service implementation, requirements, API/data/security
boundaries, browser states and rollout evidence are maintained in
[the canonical Admin release](43_ADMIN_CONSOLE_FOUNDATION.md#operational-administration-02-2026-10-16).
This records local implementation and verification; production deployment is a
separate explicitly recorded release step. Existing learner Web/Chrome contracts
remain compatible.

## Admin user details — 2026-10-16

FR-ADM-14–18 / SCR-ADM-USR -> Core admin.learner/account resolver, Product admin.learner/profile repository, Admin UserShow/UserSettings/gateway -> admin-operations PostgreSQL integration, gateway boundaries and isolated browser QA. [Canonical mapping](44_ADMIN_USER_DETAILS.md).

## All-user vocabulary and quick image replacement - 2026-10-16

FR-CON-04/05/06 -> WordAdmin, regenerateConcept, Admin Words/ConceptImage and fixed gateway routes -> focused PostgreSQL, gateway, Pixabay and browser checks. [Canonical contract and verification](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#all-user-vocabulary-and-quick-image-replacement--2026-10-16).

## Quick word-card images and automatic backfill - follow-up 2026-10-16

FR-CON-07/08 removes manual setup from image replacement: cards offer an inline Pixabay gallery and one-click GPT with editable prompt. Migration 1792192000000 derives exact bilingual image identities and reuses existing pictures; learning state is preserved. New unlinked words are prepared within the authorized action. [Current contract, process and production evidence](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#quick-card-actions-and-automatic-historical-linking-follow-up-2026-10-16).

FR-CON-09 → shared SQL resolver, ConceptImagesService, WordAdmin, ensureWordImageConcept → `translation-concept-links.integration.test.ts` and existing concept/admin/practice/catalog PostgreSQL suites. [Southern / جنوبي incident and release evidence](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#new-language-translation-linking-correction-2026-10-16).

## 2026-10-16 — Modular prompt and Realtime management

FR-ADMIN-PROMPT-001–004: editable instructions/modules, live-lesson sections/stages, supported session parameters and synthetic browser → Backend → OpenAI previews. Existing version/audit/permission boundaries remain authoritative. API, data, privacy, acceptance and exact validation evidence are owned by [44 — AI prompt management](44_AI_PROMPT_MANAGEMENT.md). No live rollout is claimed.

## Admin program and lesson editor - 2026-10-16

Application-scoped shared and personal unit content, full course revision,
published learner templates, Realtime previews/snapshots and measured lesson
statistics are owned by [45 - Admin program editor](45_ADMIN_PROGRAM_EDITOR.md).
This is local/integration implementation evidence; shared-environment migration
and deployment remain separate.

## Automatic concept assignment - 2026-10-16

FR-CON-07-09 map automatic assignment/backfill to queue triggers, semantic provider/worker, effective image bindings and Admin pending/retry status, with fast/PostgreSQL/browser evidence. [Canonical contract](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-assignment---2026-10-16).


## FR-PC-001 / UC-11 / P12 / SCR-PC-00B inline review - 2026-10-17

Owner: [personal courses](22_PERSONAL_COURSES_IMPLEMENTATION.md#inline-interview-preference-editing---2026-10-17).
Web: PreferenceReview, CoursePage and eight locale catalogs; Backend:
CourseService.updatePreferences. Regression evidence: Web preference-review.test.tsx
(all ten edit groups, cancellation/focus, list limits, failure retention and language
locking), courses.test.tsx (PUT retry receipt and approval guard), Backend
courses.test.ts (full preference correction, replay, reapproval and language lock).
Existing course browser and disposable PostgreSQL suites cover the affected flow.

DEV release evidence for this requirement: Web `50ca36d`, Backend `7d45042`, Live
Render records, 72 course browser cases and authenticated editor/cancel acceptance.
[Canonical rollout](22_PERSONAL_COURSES_IMPLEMENTATION.md#completed-inline-review-dev-rollout-and-acceptance---2026-10-17).


## 2026-10-17 - Settings sign-in and reminder correction

FR-SETTINGS-DEV-004/005 / UC-SETTINGS-DEV-002 / SCR-11 / P03: supported
Google/Facebook/email methods, no Apple placeholder, grouped reminder channels,
explicit availability reasons and isolated changed-field saves are locally
implemented in Web. [Canonical contract, tests and rollout limits](42_SETTINGS_DESIGN_DEV.md#owner-correction---2026-10-17).

## 2026-10-17 — Approved-plan vocabulary layout

Personal-course plan activation → next-lesson card → Web `CoursePage.tsx`,
`courses.css`, `figma-review.css` → `test/e2e/courses.spec.ts` approved-plan
actionability/overlap regressions (RTL/LTR, mobile/tablet/desktop, long/scaled text).
[Canonical cause, behavior and verification boundary](22_PERSONAL_COURSES_IMPLEMENTATION.md#approved-plan-vocabulary-overlap-correction--2026-10-17).


## 2026-10-18 - Admin curriculum workspace

FR-ADMIN-CURRICULUM-WORKSPACE / SCR-ADMIN-PROGRAMS / P-ADMIN-CURRICULUM: searchable program/unit navigation, inline words, selected lesson/material/practice editors, explicit content origins and server-owned editable station thresholds/durations. [Canonical behavior, API, local tests and rollout limits](47_ADMIN_CURRICULUM_WORKSPACE.md).

## Cloze regression correction — 2026-10-21

FR-FOCUS-DEV-002/008 → SCR-04 / UC-05 / P08 → Backend `hideAnswers` and Web
`useFocusSession.playSentence` / automatic advancement →
`test/practice-context.test.ts`, `test/integration/practice.integration.test.ts`,
`test/focus-games.test.tsx`, `test/speech-playback.test.ts`.
[Canonical behavior and verification](37_FOCUS_GAMES_DEV.md#whole-word-cloze-and-uninterrupted-sentence-feedback--2026-10-21).

## 2026-10-21 — Adaptive private lessons: accepted design and local implementation

FR-LESS-ADAPTIVE-001–006 → P12/P13 / UC-07 / SCR-10 → Backend planner,
activity service/store, journal/report and Realtime contract; Web voice binding,
activity commands/progress; Admin authoring/readiness/statistics →
`private-lesson-adaptive.test.ts`, `private-lesson-adaptive-service.test.ts`,
`adaptive-lessons.integration.test.ts`, Web `adaptive-lesson-voice.test.ts`,
`adaptive-lesson-workspace.test.tsx`, `api.test.ts` and `guided-lesson.spec.ts`.
**Implemented and checked locally; live-provider quality, measured learner effect
and hosted rollout remain unverified.** [Canonical implementation and evidence](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md).

## 2026-10-21 — Adaptive lessons: DEV release evidence

Final Backend/Web/Admin commits are Live in DEV, the dedicated migration is applied, and one real synthetic provider acceptance passed. The latest status supersedes earlier local-only checkpoints. [Canonical rollout, checks and limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#14-פריסת-dev-ובדיקת-ספק--2026-10-21).

## 2026-10-30 - Administrator PRO access

FR-ADMIN-PRO: current administrator role -> centralized Chrome capability + Backend quota/minute exemption + Web labels -> promotion/demotion, ordinary exhaustion and no purchased-grant spending regressions. [Canonical contract and release](50_ADMIN_PRO_ACCESS.md).
