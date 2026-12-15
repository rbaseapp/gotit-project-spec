# יומן שינויים

## 2026-12-15 — רצף שיעורים פרטיים

בחירת סוג מסלול ומטרה לפני ההיכרות, כניסה לשיעור הבא של הקורס הפעיל ומעבר ישיר
מסיום התרגול לשיעור הבא. התכנון האדפטיבי משתמש בדוח הקודם ובתרגול של אותו קורס.
[החוזה ומסכי הקורס](docs/22_PERSONAL_COURSES_IMPLEMENTATION.md).

## 2026-10-30 - Persistent Chrome login (1.4.6, local)

Preserve login on temporary refresh failures; silently recover Google sessions
for the original Core user; keep explicit logout authoritative over late auth
responses. Production/DEV local verification passed with 67 tests. Store rollout
and real Google acceptance remain pending. Concurrent owner changes preserved.
[Canonical contract and evidence](docs/06_CHROME_EXTENSION.md#2026-10-30---persistent-extension-authentication-146-local).

## 2026-10-26 - Curriculum studio and monthly editing verification

Implemented locally: structured teaching plans, linked homework, AI proposals/batch editing, draft history, rehearsals, independent readings and 30-day browser editing trust. No deployment or live-provider acceptance. [Contract](docs/49_CURRICULUM_STUDIO.md).

## 2026-10-25 — Lesson summary scroll access (DEV Live)

Release the active lesson's body scroll lock on completion so the summary's bottom
actions remain reachable, including report preparation, failure/retry and expanded
details. Owner-authorized Web `631335c` is Live in DEV; readiness, delivered code
and all 11 hosted-asset browser cases passed with synthetic APIs.
[Cause, source, regression checks and rollout limits](docs/48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#2026-10-25--lesson-summary-scrolling-local-correction).

## 2026-10-25 — Direct tutor speech (local)

Adaptive tutor responses explicitly start with selected lesson content and omit
acknowledgements about reading or presenting text, including translation help and
lessons with older stored session prompts. [Contract and verification limits](docs/48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#2026-10-25--direct-tutor-speech-local-correction).

## 2026-10-21 — Lesson summary and curriculum continuation fix (local)

Owner-approved DEV release is Live: Backend `f56a85b`, Web `6ef43ba`, preserving
the exact previously deployed baselines. [Release evidence](docs/48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#151-פריסה-מאושרת-לdev--2026-10-21).

Fixed report preparation layout below shared chrome and adaptive beginner lesson
completion from server participation and natural finish; summary returns to the
unit map. [Scope, checks and rollout limits](docs/48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#15-תיקון-סיכום-והמשך-מסלול--2026-10-21-מקומי).

## 2026-10-21 — Adaptive private lessons implemented locally

Owner approved the cross-unit design. Backend now prepares/reviews duration-aware
core/support/extension banks for current and future content, enforces task/family
progression and stable command receipts, and derives reports/homework from actual
server turns. Web shares voice/text task state, filters late duplicate transcripts
and offers truthful activity/finish states. Admin exposes authored adaptation,
readiness and measured aggregate outcomes. Additive revision migration is verified
on disposable PostgreSQL. No live-provider acceptance or deployment.
[Canonical contract and local evidence](docs/48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#13-החוזה-הממומש-לאחר-אישור-הבעלים--2026-10-21).

## 2026-10-21 — Adaptive private lessons: diagnosis and proposal

Investigate early material exhaustion across private-lesson entry points. Propose
duration-aware core/support/extension activities and server-owned progression,
including authored material, two-attempt limits, Realtime turn control, existing
guided-activity drift, privacy and cross-unit acceptance. **Design only; application
code and deployed behavior unchanged.** [Canonical proposal](docs/48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md).

## 2026-10-21 — Private lesson message direction

Use the majority of letters in each lesson message for RTL/LTR, so an English
opening cannot flip a mostly Hebrew tutor bubble. [Behavior and local verification](docs/33_PRIVATE_LESSON_CONVERSATION_DEV.md#dominant-message-direction--2026-10-21).

## 2026-10-17 — Approved-plan vocabulary layout

Move the personal-course vocabulary preview into responsive normal flow so its
independent text direction cannot place it over lesson actions. Preserve mobile
unit actions and draft approval. [Cause, behavior and local verification](docs/22_PERSONAL_COURSES_IMPLEMENTATION.md#approved-plan-vocabulary-overlap-correction--2026-10-17).

## 2026-10-17 — DEV matching word visibility

Remove the automatic final-board audio mode that replaced source words with
numbers. Preserve playback and server grading; add failing-before/passing-after
Hebrew/English final-board and resume regressions. [Canonical root cause and
release evidence](docs/37_FOCUS_GAMES_DEV.md#matching-source-word-visibility-correction--2026-10-17).

## 2026-10-17 — Activate email OTP in DEV

Diagnose missing DEV mail-provider settings, configure an owner-approved
domain-scoped sending key and sender, and redeploy Core DEV. Verify no pre-proof
login, invalid/replayed code rejection, successful verification/login and logout.
32 fast Core, 39 isolated PostgreSQL, four Web auth and 20 gateway/security cases
passed. Provider delivery confirmed; independent inbox receipt remains unverified.
Production excluded. [Canonical evidence](docs/27_EMAIL_AUTH_RECOVERY.md#dev-activation-and-acceptance--2026-10-17).

## 2026-10-17 - Homework source-schema correction

Reproduce DEV strict-schema rejection caused by newline-bearing saved quotes. Replace raw quote enums with server-owned source IDs, preserve exact evidence, add safe provider diagnostics and regression coverage. Main local gates and read-only provider acceptance pass. The isolated DEV patch f0233a3 is now published and Live; authenticated preparation and saved homework resume pass. [Canonical incident and evidence](docs/22_PERSONAL_COURSES_IMPLEMENTATION.md#homework-source-identifiers-and-safe-provider-diagnostics---2026-10-17).


## 2026-10-17 — Automatic multilingual assignment completion

Verify semantic extension of automatic name meanings across languages/scripts and regional tags. Isolate historical reconciliation from live-word quotas, defer exhausted workloads durably, and refresh Admin images after assignment. Add a non-destructive retry migration, legacy-wait recovery during rolling deployment and stable named migration baselines in disposable tests. Backend 246 fast/138 PostgreSQL and Admin 50 tests passed. Released to main and deployed; all 263 active words have completed valid meaning bindings, including the name incident. [Canonical behavior and release evidence](docs/44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-multilingual-reconciliation-and-workload-isolation--2026-10-17).

## 2026-10-16 ? Admin activity homepage

Replaced the Admin introduction/module tiles with recent users, subscriptions, cancellations, personal programs, templates, words and measured AI failures. Added scoped server-side activity filters, independent paging and navigation. Published and deployed to Core, Product and Admin; authenticated live acceptance passed. [Canonical release evidence](docs/46_ADMIN_ACTIVITY_DASHBOARD.md).

## 2026-10-16 — New-language shared image linking

Fix Southern / جنوبي sharing through one reviewed Hebrew translation anchor. One SQL resolver now serves word cards, cached images and image replacement; ambiguous or conflicting meanings stay separate. Additive function migration preserves all stored learning/media. Backend 6db6db6: 242 fast and 121 PostgreSQL cases, typecheck/build/format/Docker passed. [Contract and rollout evidence](docs/44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#new-language-translation-linking-correction-2026-10-16).


## 2026-10-16 ? Multilingual concepts

Implemented local Backend/Admin concept management and language-independent persistent image reuse. Includes forward migration, concurrency/revision safeguards and local verification. [Canonical contract](docs/44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md). Not deployed.

## 2026-10-16 — Admin editing visibility 0.3.1

Applicable editing actions remain visible and disabled with Hebrew unlock/permission reasons. Open dialogs disable confirmation on MFA expiry. Owner authorization and grants remain unchanged. Typecheck/build, 42 gateway/config tests, focused real-MFA browser checks and published Admin CI pass; UI follow-up deployment is pending. [Canonical correction](docs/43_ADMIN_CONSOLE_FOUNDATION.md#editing-visibility-correction-031-2026-10-16).

## 2026-10-16 — Admin owner feedback 0.3

Implemented explicit staff roles/permissions, effective Free/Basic↔Pro access, source-derived base prompt previews, prepared English-from-zero catalog, visible program creation and Hebrew field guidance. Core adds an additive scoped override migration; payment state and learning evidence are preserved. [Requirements, verification and pending ordered rollout](docs/43_ADMIN_CONSOLE_FOUNDATION.md#owner-feedback-completion-03-2026-10-16).

## 2026-10-12 — Shared application header (DEV)

Web `03aa2ab`: keep one status display mounted during navigation and preserve known same-language goal/streak while requests load. Scoped language and authenticated-owner resets prevent cross-scope display. 317 unit / 20 gateway / 22 focused checks and delayed browser navigation passed. DEV `dep-db6jf10n74is73aa107g` deployed successfully; authenticated pending-page acceptance passed. [Lifecycle correction](docs/05_WEB_FRONTEND.md#persistent-metrics-during-navigation).

Owner rejected shared code with visual variants and selected Today as the fixed
design. Web `a3a3065` removes all screen variants/header CSS overrides, fixes the
status host in the shell and covers remaining shell screens. Local 314 unit,
20 gateway and 12 browser cases pass. DEV deployment `dep-db6hg2om7kps73dulqjg` is Live; four authenticated screens match. Production unchanged. [Correction and release](docs/05_WEB_FRONTEND.md#owner-correction-one-fixed-today-design).

Extract Topbar/account/assessment/navigation modules and replace three duplicated
goal/streak/language strips with one controlled LearningStatusBar and shared CSS.
Existing routes, visual variants and page-owned scope/actions are preserved.
311 unit / 20 gateway tests, typecheck/lint/build and local RTL/LTR layout checks
passed again after integrating latest DEV fixes. Web `bf55d86` deployed to DEV:
Render `dep-db6h5r0473hc73de2v5g` Live; authenticated acceptance passed on all three
screens, readiness/routes return 200, no console errors/warnings. Production
unchanged. [Canonical details](docs/05_WEB_FRONTEND.md#shared-application-header--2026-10-12).

2026-10-11: SCR-04 Continue / Finish session primary labels retain white text. [Correction and evidence](docs/37_FOCUS_GAMES_DEV.md#primary-button-text-correction--2026-10-11).

## 2026-10-11 — Fixed daily task rewards and answer Toasts (DEV)

Owner now selected fixed 100/75/50 XP completion bonuses. Server ledger awards once
per scoped profile day; Web displays server amounts/claimed state and persistent
green/red quick-review Toasts with success confetti. Additive dashboard contract;
existing XP tables, no migration, Core/billing or privacy expansion. Completion
criteria, cap separation, sequence, checks and rollout are owned by the
[canonical dashboard follow-up](docs/35_DASHBOARD_DESIGN_DEV.md#fixed-task-rewards-and-answer-toasts--2026-10-11).

## 2026-10-11 — Dashboard edges, automatic quick review and task XP

Web `e5760cc` published to `dev`: align header/strip controls to viewport edges,
retain highlighted choices with concise receipt feedback and automatic 900ms
continuation/completion, reverse gift/XP order and restore activity-based XP badges.
Owner selected no fixed task rewards. Full Web check passes (286 unit tests,
20 gateway tests); local Hebrew/English 320px and desktop fixtures verified.
[Canonical behavior, source and deployment evidence](docs/35_DASHBOARD_DESIGN_DEV.md#owner-acceptance-corrections--2026-10-11).

## 2026-10-08 — Prepared-path availability delivered to DEV

Deploy Web main `4847cab` and Backend `76cee7d` (catalog fix on the existing live
DEV baseline) without dropping DEV-only capabilities. Both Render deployments
are Live; readiness returns HTTP 200 and the signed-in English/Hebrew New Program
page enables Open From Zero without the false unavailable message.
[Deployment and verification evidence](docs/31_LEARNING_PATH_FIDELITY_DEV.md#2026-10-08--prepared-path-fix-deployed-to-dev).

## 2026-10-07 — New-account prepared-path availability

Correct Backend/Web mismatch between selected New Program languages and saved
profile catalog filtering. Distinguish loading/error from unsupported pairs and
await pair save before entering the map. Local source only; deployment pending.
[Contract and verification](docs/31_LEARNING_PATH_FIDELITY_DEV.md#2026-10-07--new-program-language-pair-discovery).

## 2026-10-07 — Multilingual home illustration

Web home retains its original illustration and cycles the book/mug/note text
in ten languages every four seconds, with static reduced-motion behavior.
Shared lettering patches and self-hosted fonts retain the scene and hearts.
Locally verified: 239 unit, 10 dashboard browser and 20 gateway/security cases;
typecheck, lint and build. [Behavior and verification limits](docs/05_WEB_FRONTEND.md#2026-10-07--multilingual-home-illustration).

## 2026-10-07 — Preserve production login across DEV commits

Restore the production login to the shared Web release source after a later
main deployment dropped the feature-branch-only fix. Add failure-first HE/EN
browser layout coverage alongside existing email recovery checks. Checkpoint
`8025168`; [canonical behavior and release evidence](docs/05_WEB_FRONTEND.md#2026-10-07--production-login-retained-across-dev-releases).

## 2026-10-07 — Consistent desktop home proportions

Web source `57c8160` (based on `660dd21`) removes the short-window side layout. The
continuation card remains above both secondary cards on desktops and grows
into the remaining viewport height, keeping footer actions close to the bottom
without clipping content. Short windows use smaller spacing and inline word
actions. Browser regressions verify 30 cases: 1024×600 through 2560×1440,
selected/resumed programs, language selection, loading and HE/EN/AR navigation.
Typography, controls, imagery and content width scale together on large displays.
`npm.cmd run check` passed (236 unit / 20 gateway-security cases, typecheck,
lint and build); the final stylesheet also passed a fresh production build.
Mobile keeps its existing flow. API/schema/provider contracts are unchanged;
no live deployment acceptance performed. [Screen contract](docs/17_SCREEN_CATALOG.md#2026-10-07--desktop-home-fits-the-viewport).

## 2026-10-07 — Teacher picker portraits

Web source `660dd21` gives the portal teacher picker its own styles:
80px Rachel/Mike portraits, readable names and full-width cards, with the audio
badge hidden so it does not cover the portrait. Existing selection and separate
voice-sample controls are retained. `npm.cmd run check` passes (236 unit tests,
20 gateway/security tests, typecheck, lint, build). Playwright CLI verifies HE/EN
at 320/390/1280px, image loading, no overflow, selection and focus restoration.
No deployment or physical-device check performed.
[Screen contract](docs/17_SCREEN_CATALOG.md#131-setup).

## 2026-10-07 — Desktop home viewport layout

Local Web working tree based on `c1f3c4b` reduces desktop home card height,
typography and whitespace according to viewport height, combines secondary
actions in a footer and compacts short-window sidebar navigation. The original
continuation artwork is retained. Selected/resumed programs and vocabulary homes
share the responsive layout; mobile and expandable content remain accessible.
`npm.cmd run check` passed (236 Vitest, 20 gateway-security, typecheck, lint, build).
Focused browser verification passed 26/26 cases with
`npm.cmd run test:responsive -- test/e2e/dashboard-home.spec.ts test/e2e/ux-navigation.spec.ts --workers=3`.
Coverage includes Hebrew/English/Arabic, program loading,
continuation, language selection and 1024×600 through 1920×1080 desktop sizes.
No deployment performed. [Screen behavior and limits](docs/17_SCREEN_CATALOG.md#2026-10-07--desktop-home-fits-the-viewport).

## 2026-10-07 - Private lesson conversation DEV

Approved responsive conversation room with inline text/voice input, real teacher state, acknowledged written-turn retry and explicit finish-to-report continuity. Compatible with deployed legacy setup/session and existing guided activities. Exact source, tests and release acceptance: [canonical evidence](docs/33_PRIVATE_LESSON_CONVERSATION_DEV.md).

## 2026-10-06 — Unit game scope repair Live in DEV

Backend `5111096` restricts smart-game answer choices as well as targets to the
scoped session pool; the original distractor query fails the new regression.
Web `54275f4` rejects general/other-unit resumed sessions and displays the unit
context. Exact-source Render deployments are Live; both readiness checks return 200. 33 PostgreSQL and 34 live Web component tests, applicable type/lint/build
gates pass. Fresh authenticated unit button/chooser/game navigation and real
pronoun image/example are verified. [Evidence](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 — Preserve concurrent DEV Backend work

Backend merge `207275d` combines pronoun repair `417a7be` with the independently
advanced DEV reading-guide source `19ca338`. Clean merge; 243 fast tests and
typecheck pass. Web `7b82902` is published to DEV; final live verification follows.
[Delivery evidence](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 — Visible unit context during games

Web `7b82902` keeps the unit title and exclusion explanation visible inside games
and applies server catalog image policy. Red/green mobile regression, four focused
unit browser cases, press-to-talk, type/lint/build pass. DEV follow-up pending while
preserving concurrent branch work. [Details](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 — Pronoun image live acceptance correction

Backend `417a7be` repairs the observed unrelated stock image for I with grammatical
pronoun briefs and fresh cache policy. 236 fast tests, focused real PostgreSQL,
type/build/format pass. Initial DEV release is Live and an actual unit game uses
unit 1 words; companion visible game context and follow-up deploy are pending.
[Canonical evidence](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 — Unit study DEV delivery authorized

Owner confirmed the DEV target. Backend `48ec269` is published to the configured
DEV branch; Web `935e17b` merges the tested fix with current DEV without changing
application code from `7c66148`. Existing complete regression evidence is reused;
deployment and actual media/game smoke are in progress. Production is untouched
by this delivery. [Canonical record](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 — Unit study regression gates verified

Exact Web source `7c661486dae2d602fc6d4c549bd5ec65097f54a9` passes all 225 unit,
417 browser and 20 gateway tests locally, plus type/lint/build/format and zero-finding
audit. Its full Linux GitHub validation also succeeds. Backend `48ec269` retains
235 fast / 69 real PostgreSQL passes. Both source branches are published; production
main and services are untouched pending DEV-only versus broader-release direction.
[Evidence and scope](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 — Unit study Web source checkpoint

Web `7c661486dae2d602fc6d4c549bd5ec65097f54a9` adds independent image/example loading
and retry, explains and reverses familiar-word exclusion, and opens the game chooser
with validated unit/language scope. Four new and seven existing map browser cases,
32 isolated live component tests, type/lint/build, 20 gateway tests, formatting and
zero-finding audit pass. Full unit rerun and release-target clarification remain
pending; neither source main nor a deployed service is changed by this task.
[Canonical source, acceptance and release boundary](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 — Unit study media and scoped games checkpoint

Backend `48ec269adcec0c43fe73ddee62161b5f026128f5` supplies guarded catalog image/example
POSTs before installation, without learning writes. All 235 fast/69 PostgreSQL tests,
type/build/format/diff and zero-finding audit pass. Web isolated work and four new
browser tests exist; full gate/commit and release are pending. [Canonical record](docs/32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-06 - DEV path rollout verified and live memorization follow-up

Backend `b3c1b73` and Web `914aa06` are exact-SHA Live in DEV. Authenticated map/word/activity/level/teacher-lock smoke and mobile overflow checks pass; exact Web CI passes 225 unit/413 browser/20 gateway/type/lint/build/audit. Live smoke additionally exposed full-session image compression/replay clipping. Follow-up `51b92b3f4c053b9f20e1859c138618fef8dc166b` fixes it with red/green 12 full-shell image tests and full check passing; its exact DEV deployment, matching served CSS hash and real 260/180px image/replay smoke are verified. Final-source Linux CI also passes 225 unit/413 browser/20 gateway/type/lint/build/audit. Production unchanged. [Canonical evidence](docs/31_LEARNING_PATH_FIDELITY_DEV.md).

## 2026-10-06 - Canonical learning/account DEV release verified

Web `7c68ca16a7b6ef2633bfe0424207fea301ff6dea` Live with exact served CSS hash and successful Linux 224 unit/406 browser/20 gateway/type/lint/build/audit gates. Backend `4683571` remains Live after DEV-only reading model correction from leftover Anthropic to available repository-default `gpt-6-luna`. Actual lesson/report/cleanup/history, account settings/minutes, reading creation/meaning/save/quiz and clickable-letter/deletion/capacity/server correct/+8 XP smoke pass. All DEV readiness endpoints return 200; actual screenshots saved. Production untouched; agreed exclusions and physical mic/live-review limits remain. [Final evidence](docs/30_FIGMA_FULL_DEV.md#final-deployment-and-authenticated-smoke--2026-10-06).

## 2026-10-06 - Real guided DEV acceptance and summary readability

Backend `4683571` Live: actual generated lesson/Realtime/typed stages/slow/support replay/report and scoped history pass; DB confirms report and 313-second duration with zero temporary rows. Web `2ad61a3` passes 406 local and Linux CI. Source `7c68ca16a7b6ef2633bfe0424207fea301ff6dea` repairs low-contrast homework helper copy; three real-response browser fixtures fail before/pass after, check 224 unit/20 gateway/type/lint/build passes. New Web rollout pending. [Canonical source/deployment/provider boundaries](docs/30_FIGMA_FULL_DEV.md#real-guided-acceptance-and-contrast-follow-up--2026-10-06).

## 2026-10-06 - Strict generated lesson title repair

Backend `468357129d919b1dcacd15a409ec78d77e69bf68` fixes actual DEV provider schema rejection by requiring the new title for generation while retaining optional legacy stored titles. Provider boundary regression fails before/passes after; 230 fast, two relevant PostgreSQL cases, type/build/format pass. Backend rollout/provider lesson acceptance pending. Web `2ad61a3` is deployed, its sample playback works, 406/406 local browser cases and exact Linux CI pass. [Diagnosis, source and deployment boundary](docs/30_FIGMA_FULL_DEV.md#required-generation-title--backend-source-checkpoint).

## 2026-10-06 - Canonical Web voice sample and smart entry repair

Web `2ad61a31a33cdb52809c85a0b2abd78a6a6de983` repairs real DEV teacher playback with allowed Blob URLs and cleanup, and routes scoped library/unit/dashboard entry through the smart ready/pace screen. Security policy is unchanged. 224 unit/20 gateway, type/lint/build/format and targeted three family/eight idle/four drag cases pass; stable full browser gate and this follow-up deployment remain pending. [Source, failure diagnosis and trace](docs/30_FIGMA_FULL_DEV.md#web-playback-and-entry-follow-up--source-checkpoint).

## 2026-10-06 - Complete canonical Web learning/account source

Web `2559d5bb22a928add4a56e53e74e9d514d0167fd` implements desktop/mobile canonical screen families, server guided commands/review/replay, actual reports, scoped unit vocabulary/smart practice, independent games/reading, account/minutes and persisted UI preferences. 224 unit / 20 gateway / nine new browser cases, type/lint/build/format/audit pass; complete 406-case browser gate and CI running. Backend is Live in DEV; Web rollout/provider acceptance pending. Scope exclusions remain owner-approved. [Exact source and behavior](docs/30_FIGMA_FULL_DEV.md#web-checkpoint-pending).

## 2026-10-06 - Canonical guided Backend Live in DEV

Backend `43a429ceeed3a2cd4715724a4d78568f846ef4d0` is Live at `dep-db2fgvu7bikc73djr8rg`. Apply the additive guided migration only to the verified DEV database using its existing administrator; actual runtime strict preflight and read-only normalization audit pass with unchanged grants. Health/readiness pass. Web and authenticated provider acceptance remain pending. [Deployment evidence](docs/30_FIGMA_FULL_DEV.md#backend-dev-deployment-and-migration--2026-10-06).

## 2026-10-06 - DEV Backend audit gate

Backend `43a429ceeed3a2cd4715724a4d78568f846ef4d0` patches only proxy-addr 2.0.8, adds two trust-subnet regressions and passes 230 fast tests/typecheck/build/zero audit findings. Record the verified DEV administrator target and local product-only pre-migration backup; migration/deploy pending. [Canonical checkpoint](docs/30_FIGMA_FULL_DEV.md#backend-security-release-gate-follow-up).

## 2026-10-06 - Guided lessons and canonical Figma DEV contracts

Record Backend `0404c8cc72bbb4f32a125f4c9e255318beff9a60`: owned guided activity/review/replay, approved course words, pack/language history, smart review-only choice, persistent UI preferences and bounded real teacher voice samples. Typecheck/build, 228 fast and 67 PostgreSQL tests pass. Additive migration and exact-SHA DEV deployment are pending. Production excluded; parent/child relationships, deletion and native Play purchases are explicitly deferred. [Requirements, API, data, privacy, sequence and release gate](docs/30_FIGMA_FULL_DEV.md).

## 2026-10-06 - Recurring meaning matching

Document the targeted Web repair for recurring recognition boards, shared styling and finger-aligned mobile drag. Source and local/deployed evidence are tracked in [29](docs/29_MEANING_MATCHING_ROUNDS.md).

## 2026-10-06 - Fullscreen game entry follow-up

Web `9cff6a0f1de1c22da04e6d5ed285171d258457fb` follows the Figma correction. Fullscreen game entry stays contained in RTL; regression now samples the mounted game at animation start/middle/end. 84 viewport cases and local check (207 unit / 20 gateway-security), formatting and zero-finding audit passed. **DEV Live at exact source; delivered CSS and readiness verified; 393/393 local browser cases passed. Linux CI passed 207 unit / 393 browser / 20 gateway-security cases, build/type/lint and zero-finding audit; production excluded.** [Canonical source, behavior and release gate](docs/28_UX_2_1_DEV.md#2026-10-06---game-entry-regression-follow-up).

## 2026-10-06 - Correct DEV Figma fidelity after owner review

`gotIt-front@e1948281adabe34d2ff6c4e4dc4f949e90c33436` corrects home illustrations/hierarchy, localized program cards, compact teacher preparation and full-width avatar/message voice lessons. 207 unit / 20 gateway-security cases passed; failed visual/short-screen regressions were corrected and passed. Fixture screenshots are preserved. **DEV Live; authenticated UI smoke verified; production excluded.** **Historical CI checkpoint: 333 browser passes / 60 initial demo-game overflow failures, resolved and verified by the 9cff6a0 follow-up above.** [Canonical checkpoint](docs/28_UX_2_1_DEV.md#2026-10-06---figma-fidelity-correction-local-checkpoint).

## 2026-10-06 - UX redesign deployed to DEV

Switch only DEV Web to `feat/ux-2-1-dev`; `0e88da53f679a142bf040a51b4c428b6652e0a72` is Live in deployment `dep-db2al4m0tbcc738i0g6g`. Verify current DEV targets, three readiness endpoints, new served assets and authenticated dashboard/program/library/map/teacher-prep/history screens. Writing smoke checks repeat/delete/clear/capacity and receives real correct/100%/+10 XP; stopped session appears in history. Preserve production/main and existing sessions. [Exact evidence and remaining acceptance limits](docs/28_UX_2_1_DEV.md#dev-web-release-and-authenticated-smoke-2026-10-06).

## 2026-10-06 - DEV Backend Live and UX CI acceptance

Record owner Backend deployment `dep-db2a6ajtqb8s73cluji0` Live at `e5f4817b8544b95da739ce4f462e95f50b99689c`. Web `0e88da53f679a142bf040a51b4c428b6652e0a72` CI passed 206 unit, 391 browser and 20 gateway/security cases plus type/lint/build/audit. Frontend release remains pending: diagnose the owner's Core upstream login error and distinguish it from workstation connection/TLS failures that block fresh HTTP/Render checks. No production rollout or new application code. [Current checkpoint](docs/28_UX_2_1_DEV.md#backend-live-and-google-login-diagnosis-2026-10-06).

## 2026-10-06 - DEV UX dependency patch and corrected TLS handoff

Document Web `0e88da53f679a142bf040a51b4c428b6652e0a72`: source-map-js 1.2.2, two failure-first security cases plus normal mapping compatibility, passing type/lint/206 unit/build/20 gateway-security gates and zero audit findings. Record the initial prepared URL's missing TLS, failed Backend deploy, corrected `verify-full` connection and successful direct strict preflight. Owner Render save, new-SHA CI and DEV release acceptance remain pending. [Current checkpoint](docs/28_UX_2_1_DEV.md#dependency-patch-and-corrected-tls-handoff-2026-10-06).

## 2026-10-06 - UX DEV connection verification

Update the release gate for `gotIt-front@a535a880c3ee8746ebb49d65ce714ed0fcfd8a70`: the owner saved Backend DEV Core/database targets, but Backend deployment `dep-db29rjgm7kps73e2lptg` failed because the connection uses administrator `gotit_dev_user`. At the owner's request prepare the existing DEV `gotit_runtime` password; direct verified-TLS login and strict runtime preflight passed with unchanged privileges. Owner-controlled Render credential save and a successful running DEV deployment remain pending. Frontend redesign remains locally verified and not deployed. CI retry passed all code/browser/gateway/build steps but failed the audit for `source-map-js@1.2.1`; the audit finding also reproduced locally. [Current evidence](docs/28_UX_2_1_DEV.md#dev-connection-follow-up-2026-10-06).

## 2026-10-05 - UX 2.1 DEV checkpoint

Record `gotIt-front@a535a880c3ee8746ebb49d65ce714ed0fcfd8a70` on DEV feature branch: compact responsive redesign, independent game flow, clickable spelling letters, contexts, current-message lessons and immediate reader/stable publication retry. 206 unit, 17 gateway, 391 browser cases passed locally. No server release: Backend DEV targets production DB. [Coverage and evidence](docs/28_UX_2_1_DEV.md).

## 2026-10-05 - Email rollout preparation

All three source SHAs are pushed to main. Full production DB backup and read-only preflight passed; all Resend DNS records are published. Resend domain verification passed; action-time approval for the scoped sending key remains pending. Core/Web new releases are not deployed; Store automation is unavailable and 1.4.5 remains a local validated archive. [Exact checkpoint](docs/27_EMAIL_AUTH_RECOVERY.md#production-preparation-checkpoint-2026-10-05-1809-utc-onward).

## 2026-10-05 - Chrome verified email entry points

Record gotIt-chrome@46dff89bbc974d932abc7228f09ce23198954a34, Web registration/recovery entry points, legacy-registration guard, eight locales, 41 passing tests and validated keyless 1.4.5 package. No Store publication claimed. [27](docs/27_EMAIL_AUTH_RECOVERY.md).

## 2026-10-05 - Web email proof and recovery

Record gotIt-front@da913168f85baddc844978412058cf888117e85c, five authentication modes, eight locales, exact gateway allowlist and 183 Vitest/17 gateway/4 responsive passing tests. Production pending. [27](docs/27_EMAIL_AUTH_RECOVERY.md).

## 2026-10-05 - Core email ownership and recovery

Document core-platform@b2e46bd5bfc95f2da994675492f59571d6fa81b3: OTP registration, recovery, revocation, additive tables, Resend setup and 31 fast/41 PostgreSQL passing tests. Production remains pending. See [27](docs/27_EMAIL_AUTH_RECOVERY.md).

## 2026-10-05 - Preserve selected practice language in Web

- Web `e3cab2ef89ed2424c71ae961b6a6cbd44399c1e0` prevents loading-time language replacement and cross-language resume. Isolated Web check (179 Vitest, 16 gateway) and 15 browser checks passed. Backend source is Live and both queues were observed scoped correctly; Web exact SHA is Live; English/Arabic study and first-exercise smoke passed with zero scored attempts. Concurrent email-auth changes preserved. [Canonical evidence](docs/26_PRACTICE_LANGUAGE_ISOLATION.md).

## 2026-10-05 - Exclude mislabeled foreign-script practice words

- Backend `e5f4817b8544b95da739ce4f462e95f50b99689c` adds source-script validation before queue limits and across new/legacy practice content. 209 fast and 62 PostgreSQL tests passed, including failure-first incident regression. No data rewrite or migration; exact SHA Live and English/Arabic smart smoke production verified. [Canonical behavior and delivery](docs/26_PRACTICE_LANGUAGE_ISOLATION.md).

## 2026-10-05 - Fix free-account Google translation preview

- `gotIt-backend@98136a06cc3aaee14263011e3307ca1f920a21bf` removes the vocabulary-write gate only from authenticated explicit dictionary preview. Added failure-first HTTP regression; 209 fast and 60 PostgreSQL tests, typecheck/build and changed-file formatting passed. Save/AI remain gated. The exact SHA is Live on Render; public HTTP smoke and read-only production preflight/normalization passed. Free-account Store smoke awaits the user retry. [Canonical rollout evidence](docs/10_OPERATIONS.md#2026-10-05---free-google-preview-rollout).

## 2026-10-04 - Dev database catch-up

- Applied 15 existing GotIt migrations to `gotit_dev` for Backend `10602736bdf5422116eb838e57e9d708318156be` after a validated full backup; Core was already current. Repeat-up, schema, runtime DML grants, normalization and 60-pack/3,000-unique-entry checks passed. Dev service readiness returned 200, but dev Backend currently points to production; configuration repair awaits owner decision. [Exact evidence and limitation](docs/10_OPERATIONS.md#2026-10-04---dev-database-migration-catch-up).

## 2026-10-02 - Verify real Facebook login after credential repair

- Production Core Facebook exchange returned 200 twice after credential repair; authenticated `/auth/me` and GotIt `/profile` returned 200, logout returned 204 and repeat Facebook login succeeded. The owner confirmed real login and the authenticated learning UI was observed. Invalid-token gateway smoke returned 401. Current Core environment deployment `dep-davots49v7es738kolqg` is Live at `6f4098dcbeb868441a4ed0b9787af1fa84dd5bd6`. Public Meta publication/non-role acceptance remain blocked by incomplete business verification. No source changed or credential values were recorded. [Evidence and verification limits](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-02 — Further calm tutor lip motion

- `gotIt-front@3ec2d2899e4cf6504e65aba01f19e425c9a87942` uses a 110 ms audio envelope and 160 ms mouth crossfade after further visual feedback. Web check (173 Vitest, 16 gateway) and 2 avatar browser tests passed. Render `dep-davp0egu01pc73fjqnig` is Live for this SHA; readiness, delivered 160 ms CSS and smoothing/component smoke passed. Live voice conversation was not tested. [Behavior and evidence](docs/25_TUTOR_AVATAR_MOTION.md).

## 2026-10-02 - Repair and validate Facebook server credential

- The owner completed Meta password confirmation; the actual current App Secret differed from Core's saved value and was transferred only to its secret environment configuration. Core environment deployment `dep-davots49v7es738kolqg` is Live at `6f4098dcbeb868441a4ed0b9787af1fa84dd5bd6`. Meta app-credential validation from the new runtime returned 200 with a token present; public Core/Web readiness and login HTTP smoke passed. No credentials were recorded and no source/API/schema changed. Fresh account exchange and public Meta verification/publication remain pending. See [rollout evidence](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-02 - Verify owner Facebook secret update deployment

- Core Render `dep-davojrmgekts73escndg` is Live at `core-platform@6f4098dcbeb868441a4ed0b9787af1fa84dd5bd6`; Core/Web readiness and login HTTP checks passed. Meta still rejects the active 8-character server credential: client-credential HTTP 400/code 1, debug-token app-signature HTTP 400/code 190. No credential values were recorded. Meta requires owner password re-entry before current-secret comparison; positive Facebook exchange remains blocked. No source/API/schema changed. See [rollout evidence](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-02 — Slower tutor lip movement

- `gotIt-front@3fa4da4f31023682c9308d686fb04dbb0676b590` filters rapid lip flicker with gentler audio smoothing and a 110 ms eased crossfade. Web check (173 Vitest, 16 gateway) and 2 avatar browser tests passed. Render `dep-davom667bikc73ese7e0` is Live on this exact SHA; production readiness and delivered CSS/smoothing/component smoke passed. Live voice conversation was not tested. [Behavior and evidence](docs/25_TUTOR_AVATAR_MOTION.md).

## 2026-10-01 — Tutor avatar Web deployed

- Render `dep-davbpls9v7es73f6nk7g` is Live for exact `gotIt-front@67034504f698e0c928ea1b703f5c35a116e5d0dd`. Web/Backend readiness, the private-lesson route, delivered CSS/JS and both generated frames returned 200. PNG bytes match source hashes; delivered component/helper pose, inactive, invalid-input and silence smoke passed. Live voice acceptance remains unverified because Google chooser input timed out. [Evidence and limits](docs/25_TUTOR_AVATAR_MOTION.md).

## 2026-10-01 — Tutor avatar motion locally verified

- `gotIt-front@67034504f698e0c928ea1b703f5c35a116e5d0dd` adds male/female rounded speech frames, adjacent source-over mouth blending, approximately 30Hz time-based audio smoothing, eyelid-only blinking during speech and subdued continuous breathing. Reduced motion and invalid/inactive/silent input are covered. Web check passed (172 Vitest, 16 gateway, typecheck/lint/build); eight focused avatar/audio regressions and ten avatar/lesson-flow Playwright checks passed. Pose grid visually inspected. Production deploy and smoke pending; see [avatar motion](docs/25_TUTOR_AVATAR_MOTION.md).

## 2026-10-01 - Diagnose rejected Facebook server credential

- A real user token passed Meta inspection for the correct GotIt app, email scope, email and future expiry. A read-only check using the active production Core runtime configuration returned Meta HTTP 400/code 1 `Error validating client secret.` The owner was handed the exact Meta and Render screens to enter the current secret and save/rebuild/deploy. No source/API/schema changed, and no credential values were recorded. Positive Core exchange remains pending; the earlier invalid-token 401 did not prove that the secret was valid. See [rollout evidence](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-01 - Verify deployed Facebook popup and bounded waiting

- Render Web `dep-davbhmqd0e5s73fbfn5g` is Live at `gotIt-front@7c956aa2e517aed331d98ce9228860bb1afb8f3c`. Readiness/login/bundle HTTP smoke passed; production opens Meta's consent popup and an unanswered attempt exits with retry. Real-account exchange remains pending because the continuation controls were disabled during observation. This app exposes only incomplete business verification; the owner has no registered business, so public publication is blocked pending a supported verification path. See [rollout evidence](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-01 - Select Facebook popup OAuth explicitly

- `gotIt-front@7c956aa2e517aed331d98ce9228860bb1afb8f3c` sets `fedCM: false` and verifies the popup SDK contract in the regression. Web check passed (167 Vitest, 16 gateway, typecheck, lint, build), deployment pending. The earlier readiness fix deployed as `dep-davbbu6k1f9s739lb390` with passing public smoke, but HTTPS login remained unanswered. The owner has no registered business; Meta publication remains blocked while the supported verification path is checked. See [rollout evidence](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-01 — Unique English path deployed

- Backend `10602736bdf5422116eb838e57e9d708318156be` is Live in Render `dep-davb9j9srm7s73bb3p70` after a validated backup, dedicated migration and passing restricted preflight. Production readback confirmed 3,000 unique English entries in 60 version-4 units, the new title and archived prior progress; public health/readiness and signed-in unit-3 preview passed. See [evidence](docs/23_ENGLISH_LEARNING_PATH.md). Editorial review of new Hebrew drafts remains open.

## 2026-10-01 - Wait for complete Meta SDK readiness

- `gotIt-front@8423c90012bd803bf4f9c231559fa1226c21c792` waits for `fbAsyncInit`, retains the 15-second bundle-loading deadline, cleans up a queued bootstrap for retry and initializes replacement SDK instances. The regression covers incomplete bundle loading and a successful retry. Web check passed (167 Vitest, 16 gateway, typecheck, lint, build); local Chrome opened Meta's OAuth dialog. Production deployment and real-account acceptance remain pending. Core's owner-reported replacement secret deploy `dep-davb4unavr4c73b9ing0` is Live, with passing readiness and invalid-token smoke. Meta business portfolio is connected but Unverified. See [rollout evidence](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-01 — Unique English path replacement, source verified

- Backend `10602736bdf5422116eb838e57e9d708318156be` replaces the repeated catalog with the learner-supplied 60×50 globally unique English entries, renames the topic to **לימוד שפה מאפס**, and archives prior known/learning links before remapping exact source-and-meaning matches. 208 fast, 59 existing PostgreSQL and one focused migration regression passed, along with typecheck/build/targeted formatting. Production migration and deployment are pending at this checkpoint; new draft Hebrew translations need editorial review. See [path handoff](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 - Facebook activation checkpoint

- Meta Basic settings visibly show the saved GotIt icon and required policy/deletion URLs. Publish remains disabled because Meta requires a new business portfolio and business verification. The owner reported resetting the initially exposed Meta App Secret; the replacement Core Render configuration and deployment have not yet been verified. Real-account acceptance remains pending. See [rollout evidence](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-01 - Bound unanswered Facebook login attempts

- `gotIt-front@af299153dde90879aafa0aa3a42e1ae8a8d2469d` adds a 60-second deadline around the Meta SDK login callback. An unanswered popup now releases the loading button, presents a localized retry message and discards late callbacks. Regression covers the missing callback and retry. Local `npm.cmd run check` passed: typecheck, ESLint, 166/166 Vitest, build and 16/16 gateway tests. Render Web `dep-davai067bikc73da9usg` is Live at that exact SHA; public readiness/root/asset returned 200 and the asset contains the new Hebrew timeout copy. Core Render secret configuration was saved and environment deployment `dep-davaj95g1s2s739oq9h0` is Live; Core readiness returned 200 and a synthetic invalid-token gateway smoke returned 401 `FACEBOOK_TOKEN_INVALID`. Meta icon, publication and real account acceptance remain pending.

## 2026-10-01 - Final bulk-known footer deployed

- Render Web `dep-davaakflot8c73cu3sig` reported `Deploy succeeded | Live` for exact `gotIt-front@5bb3f95e7bd16c252d5b57f1d8ec537c2217d99c`. Web `/ready`, `/english-learning` and Backend `/ready` returned 200. Authenticated Advanced unit 10 visual smoke showed two selected words, readable Hebrew Add selected / I already know / Undo known controls in a two-row footer, and no Remove selected action. The selection was cleared and the modal closed; the unit remained at its original 2/50 known count. The preceding `e519242` release had already passed reversible two-word known/undo server smoke.

## 2026-10-01 - Readable bulk-action footer

- `gotIt-front@5bb3f95e7bd16c252d5b57f1d8ec537c2217d99c` widens the English unit preview and lays out its five footer actions in a responsive grid. This follows an authenticated live check in which the new long Hebrew labels were readable but compressed into narrow vertical buttons. Local Web check passed (165 Vitest, 16 gateway, typecheck, lint, build); targeted 320px/525px/desktop responsive Playwright passed 1/1 with a minimum action width assertion. This CSS release's deploy is pending at the source checkpoint.
- The preceding corrected-copy Web release `e5192422075850a7db6c64134a13565d3c3acf58` reached Live in Render `dep-dava57ghfsis73c06h0g`. Web and Backend `/ready` and `/english-learning` returned 200. Authenticated smoke bulk-marked `illegal` and `regulation` known, then bulk-unmarked them; both row states and the unit's original known count (2/50) returned.

## 2026-10-01 - Repair Hebrew bulk-known labels

- `gotIt-front@e5192422075850a7db6c64134a13565d3c3acf58` restores four Hebrew strings that were encoded as question marks in the first bulk-known release and adds an exact-copy regression. Web check passed (165 Vitest, 16 gateway, typecheck, lint, build); focused i18n/live tests passed 30/30 after incorporating the unrelated Facebook Login commit. The first bulk-known Render deployment `dep-dav9s5btqb8s73d0bvd0` was Live for `4512a93` but its Hebrew bulk buttons displayed question marks; this fix's deployment and authenticated smoke are pending at this source checkpoint.

## 2026-10-01 - GotIt Facebook Login configuration in progress

- `gotIt-front@c5c6e0173515a1de05baf55a3f4c56c2452e0722` supplies Meta App ID `2207127606520765` when the build override is blank, so the Facebook button can initialize the SDK. The regression covers the blank override. Local `npm.cmd run check` passed: typecheck, lint, 164 Vitest tests, build, and 16 gateway tests.
- Meta app `gotit` has `email` ready for testing, JavaScript SDK login enabled, allowed domain `gotit.rbaseapp.com`, exact root redirect URI, and the GotIt privacy, terms and deletion-instructions links. Core production's `gotit` Facebook provider row was set to the same App ID and read back enabled. Render Web deployment `dep-dav9uak1nsns73at2gk0` is Live at the exact source commit; `/ready`, `/` and the served JavaScript returned 200, and the bundle contains the App ID and SDK loader. App Secret configuration, Meta publication and live sign-in smoke remain pending; see [Facebook rollout](docs/24_FACEBOOK_LOGIN_ROLLOUT.md).

## 2026-10-01 - Selected English words: known and undo actions

- `gotIt-front@4512a93c648867af130c973867fdecfb09f96a1e` keeps multiword checkboxes and Add selected, replaces Remove selected with bulk I already know and Undo known actions, and clears the checks only after a successful known-state write. It uses the existing protected `PUT /word-packs/:id/known`; the Backend empty-selection add contract remains available but is no longer a preview removal action. Local check passed (164 Vitest, 16 gateway, typecheck, lint, build), and targeted 320px/525px/desktop responsive Playwright passed (1/1). Production deployment and authenticated smoke pending at this source checkpoint.

## 2026-10-01 — Persistent Web sign-in, locally verified

- `gotIt-front@9fb80b2` stores the rotating refresh token in browser local storage, migrates existing tab storage, and restores the account after a browser restart. Logout clears both stores; an invalid session still requires sign-in. Transient startup network failures retain the token for a later retry. Core's existing session expiry remains 30 days by default from login; no Core API or database change. Focused tests passed 23/23, typecheck, lint, build, gateway 16/16 and targeted formatting passed. The full Vitest run had one unrelated English unit test failure on concurrent uncommitted edits. Authenticated restart smoke pending.
- Render Web deployment `dep-dav9obaj9qps73e5j320` reports `Deploy succeeded | Live` at exact source `9fb80b2d02a3017511080eefbb3470e750968a4c`. Web and Backend `/ready` returned 200; the served Web bundle `/assets/index-D9vzuLtW.js` contains the persistent `gotit.refresh` path. Authenticated browser close/reopen smoke awaits completion of the Google account chooser by the account owner.

## 2026-10-01 - Multiword unit controls deployed

- Render Backend `dep-dav9ef1srm7s73eegcng` is Live at `gotIt-backend@d8d930a7dfbeb01f8f951359c67a3b837fcc99f7`; Web `dep-dav9f0lg1s2s73couufg` is Live at `gotIt-front@623202a3e1f5c51b71baf12bd1c78c4a0967860b`. Both `/ready` endpoints and `/english-learning` returned HTTP 200. An authenticated production unit preview displayed selection controls; two checks changed the selected count and action states. A linked word was removed and re-added, with the original removable state restored.

## 2026-10-01 - Multiword controls in the English unit preview

- `gotIt-front@623202a3e1f5c51b71baf12bd1c78c4a0967860b` adds checkboxes, select all/clear, and add/remove-selected actions in SCR-16. Existing linked words remain included when adding a subset; removal affects checked linked words only, including the final link through Backend `d8d930a7dfbeb01f8f951359c67a3b837fcc99f7`. Web check passed (161 Vitest, 16 gateway, typecheck, lint, build); two targeted Playwright layout checks passed. Production Web deploy and authenticated smoke are pending.

## 2026-10-01 — Empty word-pack selection supported in Backend source

- `gotIt-backend@d8d930a7dfbeb01f8f951359c67a3b837fcc99f7` allows `POST /api/v1/word-packs/:id/add` with `{"entryIds":[]}`. The existing transactional replacement of the pack selection can now exclude its last linked word while retaining the installed unit. Backend typecheck, build, 207 fast tests, 59 PostgreSQL integration tests and targeted formatting passed. Production deploy and authenticated selection smoke are pending.

## 2026-10-01 — Hebrew path preview Web deployed

- Render Web `dep-dav8pnk9v7es73fjv47g` is Live for exact `gotIt-front@5dd490426768c983c8eef368e2f512ea2b9a780c`. Public `/ready`, `/english-learning`, CSS and JS returned 200; the served assets contain the new preview layout and Hebrew title. A fresh browser tab showed Login, so authenticated visual unit smoke remains unverified.

## 2026-10-01 — Hebrew path name and unit preview alignment

- `gotIt-front@5dd490426768c983c8eef368e2f512ea2b9a780c` changes the Hebrew path label to "לימוד שפה מאפס" in navigation and the heading. The 50-word preview aligns word, meaning and known buttons and keeps the footer controls padded within the modal on short screens. Local `npm.cmd run check` passed (160 Vitest, 16 gateway, typecheck, lint, build); two targeted Playwright checks passed at 320px, 525px and desktop. Production deploy and visual smoke are pending at this checkpoint.

## 2026-10-01 — English preview Web deployment

- Render Web deployment `dep-dav4nrgjo6nc73fgnt9g` reports `Deploy succeeded | Live` for exact source `gotIt-front@383482331ca895c1491123643138bd0973fd7395`. Public `/ready` returned 200, `/english-learning` returned 200, and the served CSS plus dynamically imported English path JavaScript contain the scoped row layout. Backend `/ready` remained 200; readback still found 213 corrections, 3,000 entries and zero known rows after reversing the smoke mark. The prior authenticated browser tab was lost before a post-Web visual check, so the button's production rendering has not been visually confirmed after this Web deploy.

## 2026-10-01 — English preview known-button layout

- `gotIt-front@383482331ca895c1491123643138bd0973fd7395` gives each English-path preview row a two-column layout so the single-word known button stays on one line at desktop and 320px phone widths. Component and layout regressions were added. `npm.cmd run check` passed (160 Vitest, 16 gateway, typecheck, lint, build); 375/375 Playwright responsive checks passed. Web deploy pending at this source checkpoint.
- Backend `10bf19712bc9831a77dd9672c5f78701577a2966` is Live in Render deployment `dep-dav4i2p7lnhs73aqouc0`. The dedicated migration applied and readback confirmed all 213 corrections, 3,000 entries and zero pre-existing known rows. Backend/Web `/ready` returned 200; authenticated browser smoke saw the corrected meanings and kept month `May` independent of modal `may`.

## 2026-10-01 — Contextual meanings in English units

- `gotIt-backend@10bf19712bc9831a77dd9672c5f78701577a2966` adds forward migration `1790800010000` for 213 contextual Hebrew corrections in the supplied 60-unit course. Affected packs move from version 2 to 3. Already-known propagation now requires the same normalized English expression and Hebrew meaning, keeping month `May` separate from modal `may`.
- Local typecheck, build, 207 fast tests, 59 PostgreSQL integration tests and targeted formatting passed. Production migration and exact-SHA deploy are pending in this source record. See [English path](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — English known-state migration role fix

- `gotIt-backend@8db500a5594fbc99c1d3e104701b31bd37c372b0` changes the new known-entry FK to the GotIt profile and initializes that profile on first known-word action. The first production migration attempt had stopped at a Core schema permission denial before catalog replacement; no extra Core grant is required.
- Local typecheck, build, 206 fast tests, 59 PostgreSQL integration tests and targeted formatting passed. Production migration retry and deployment pending. See [English path](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — English named-unit and known-word Web controls

- `gotIt-front@cbc5bac2a374e150c3d1ef31e77041cba27f387e` adds named unit cards, one-click whole-unit and per-word known toggles, completed/known progress and unknown-only unit installation on `/english-learning`. Hebrew and English copy plus six English fallback locale catalogs are included.
- Local `npm.cmd run check` passed (160 Vitest, 16 gateway, typecheck, lint, build); 374 Playwright responsive checks passed. Production deployment and authenticated smoke remain pending. See [English path](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Supplied English units and known-word backend

- `gotIt-backend@14012a0c6683dde3659bf9e239a7c016adef9a0b` replaces the English path catalog with 60 named thematic units (50 entries each) and adds a protected one-action known-word API, cross-unit propagation for repeated English forms, completed counts and pack-practice omission. It preserves evidence/XP and guards the content migration against existing learner progress.
- Local gates passed: typecheck, build, 206 fast tests, 59 disposable PostgreSQL integration tests and targeted formatting. Repository-wide formatting reports 36 pre-existing files. Production migration, deployment and authenticated smoke remain pending. See [English path](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 - Remove duplicate shell level card and live notice

- `gotIt-front@d2d59437d57580ba3e9db5b8cdc933baf798b2db` removes the sidebar lesson-level card and the generic live-account notice. The latest lesson assessment remains linked in the top bar; Free read-only and demo notices remain. `test/app-shell.test.tsx` covers the reported duplicate and both retained notice states. Local `npm.cmd run check` passed typecheck, lint, 159/159 Vitest tests, production build, and 16/16 gateway tests; `npm.cmd run test:responsive` passed 374/374 Playwright checks. No API, schema, or configuration change.

Render deployment `dep-dav3tlnpn0mc73a0fp90` reports `Deploy succeeded | Live` for the exact source SHA. Production Web `/ready` returned HTTP 200. An authenticated `/dashboard` browser reload showed the English A2-B2 assessment in the top bar, no sidebar assessment card, and no generic live-account notice.

## 2026-10-01 — Chrome Web Store ZIP 1.4.4 with separate local identity

- `gotIt-chrome@e8d70a45246d7a191e66e784bb0a47774d8076f6`: the local unpacked build retains its stable public key; the Store package is now named `gotit-chrome-WEBSTORE-v1.4.4.zip` and its archived manifest is checked for the expected version and absence of `manifest.key`. A failed archive check removes the ZIP. The README identifies the correct upload file.
- Local verification passed: typecheck, 39/39 tests, unpacked identity check, Store package build, and independent ZIP inspection (one root manifest, version 1.4.4, no key or sourcemaps). This is a prepared local artifact, not a Chrome Web Store upload or published release. Authenticated translation and settings smoke from the Store package remains pending.

## 2026-10-01 — English unit cards identify their level

- `gotIt-front@66767de` displays Basic, Good, or Advanced on every English path unit card, including cards viewed after their section heading scrolls offscreen. Production data confirms `satellite` belongs to Advanced unit 5 (COCA rank 3117), not Basic unit 5. The regression renders Basic and Advanced cards together and checks both labels. Local `npm.cmd run check` passed: typecheck, lint, 157 Vitest tests, build, and 16 gateway tests. Render deployment `dep-dav2m90jo6nc73f7uefg` reports `Deploy succeeded | Live` for the exact source SHA. Production Web `/ready` returned HTTP 200; an authenticated browser showed the level name in Basic and Advanced cards and opened Advanced unit 5 with `satellite` in its 50-entry preview.

## 2026-10-01 — English learning path activated in production

- `gotIt-backend@74eb91d` migrations `1790800006000` and `1790800007000` ran through the existing dedicated `gotit_migrator` credential in an ignored local generated environment. Production readback found 10 topics, the named `en`/`he` path, 3 tracks, 60 packs of exactly 50, and 3,000 entries. Authenticated browser smoke displayed all levels and first/last pack previews; both `/ready` endpoints returned 200. A 50-entry installation on a separate test account remains untested.
- Render Free has no managed backup. Before the additive migration, local schema and full product/migration-metadata dumps were created and checked with `pg_restore --list`; normalization audit and runtime preflight passed. See [rollout evidence](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — English path deployments; initial data gap

- Render Backend `dep-dav2078473hc73d6n53g` deployed `74eb91d`; Web `dep-dav20jo473hc73d6okp0` deployed `4da3411`. Both `/ready` endpoints returned 200; live navigation and `/english-learning` were observed.
- The first live check found 9 `word_topics` and an empty path. The dedicated credential was subsequently found in the ignored local provisioning file and the catalog was migrated; see the activation entry above.

## 2026-10-01 — Free removed from selectable billing offers

- `gotIt-front@196cf9593cda52360160d620d02091071b421ce5` keeps Core-assigned Free in the current-plan summary and removes its offer card. Paid subscriptions and the one-time minutes pack remain selectable; no API or data contract changes.
- Local `npm run check` passed: typecheck, lint, 157 Vitest tests including Free and paid status regression, build, and 16 gateway tests. Render deployment `dep-dav2137pn0mc739o6l30` reported `Deploy succeeded | Live` for the exact Web SHA. Production `/ready` and the new `BillingPage-CkcRmmd0.js` asset returned 200; the served asset retains the current-plan marker and omits the Free-offer marker. Authenticated billing UI smoke was unavailable because the test tab had no session.

## 2026-10-01 — Dedicated English learning path in Web source

- `gotIt-front@4da34116f8b5c6242d5e7ace61f63493ebf185af` adds `/english-learning` with three levels, ordered 50-item units, progress, next unit, preview, and direct practice. The general word-pack screen links to the path and no longer lists these course units as generic packs.
- Web typecheck, lint, 155/155 Vitest tests, build, and 16/16 gateway tests passed. Production deployment, authenticated path smoke, and database migration remain unverified. See [English path](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — English learning path catalog correction

- `gotIt-backend@74eb91d5691b357cbbe60e8262135977a5d2921f` adds a versioned follow-up migration to rename the catalog "מסלול לימוד אנגלית" and correct 72 Hebrew catalog meanings while preserving installed learning items.
- Local backend typecheck, 204 fast tests, build, and 26 PostgreSQL integration subtests passed. Production migration and smoke are pending; see [path handoff](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Initial English catalog in source

- `gotIt-backend@ba9ab573749d7a2705f44738c40b45d4d30c777a` adds a Hebrew-to-English catalog of three 1,000-entry tracks, 60 units of 50, and migration `1790800006000_daily-english-catalog.js`.
- Source commit and regression test are present. Production migration, catalog availability, and exact-commit smoke are unverified. The dedicated course screen and course-oriented label requested afterward remain to be implemented. See [English learning path handoff](docs/23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Smart review matching rotation

- `gotIt-backend@d659b274397421685ff840c9013437a366ab1718` makes successful drag-board words rotate across days using the last current-revision matching success. Eligible words without a matching success come first; the learning algorithm version is `gotit-v1.3`. No schema or API payload change.
- The reported account has persisted matching successes for the pictured words, confirming the repeat was a queue-order issue rather than a missing attempt write. The two-day PostgreSQL regression passed, as did 203 fast tests. Full integration and global quality gates have unrelated existing failures.
- Deployment follow-up: Render `dep-daup51s9v7es73aeastg` reported `Deploy succeeded | Live` for the exact source SHA. `/health`, `/ready`, and `/api/v1` returned 200. Read-only evaluation of the committed queue service against the reported account's production data returned `gotit-v1.3-e531b7086602` and selected `maintenance`, `sanction`, `mediation` instead of the three words in the screenshot. An authenticated HTTP queue request was unavailable in this session; this verification does not claim an end-to-end browser review submission.

## 2026-10-01 — Reading guide alignment

- `gotIt-front@adb2011869d851c3e01dc0dfa247e06084604dbe` keeps the
  English expression and Hebrew reading guide together in RTL layouts.
- Local Web check passed: typecheck, lint, 154 Vitest, build, 16 gateway.
  Render deployment `dep-dauormu0tbcc73c43lkg` was observed Live and the
  corrected alignment was confirmed in the live vocabulary browser.

## 2026-10-01 — Web vocabulary reading guides

- `gotIt-front@c585b8860756e739859137d6e391643c321c5282` displays
  stored learner-script guides below source expressions in the live list and
  detail. It tolerates older API responses and omits unrelated phonetic schemes.
- Local Web check passed: typecheck, lint, 154 Vitest tests, build and
  16 gateway tests. The initial Web deployment was observed Live, followed
  by the alignment correction and live browser smoke.

## 2026-10-01 — Backend vocabulary reading guides

- `gotIt-backend@c138f5464de818552a54ca584c43ccdaee980da0` exposes
  existing phonetic text and scheme on owner-scoped library list items.
- The requested account's 84 active English words received Hebrew-script
  reading guides in production data; scoped readback confirmed 84/84.
- Local verification: backend typecheck, 201 fast tests, 26 PostgreSQL
  integration tests and build passed. Backend deployment
  `dep-dauope8jo6nc73e0n2dg` was observed Live; `/ready` returned HTTP 200.
- Follow-up: the same account's 12 active Arabic-to-Hebrew items received
  Hebrew-script reading guides in production data. Scoped readback confirmed
  12/12 and live vocabulary list/detail smoke showed the guides. New captures
  still require an automatic generation path.

## 2026-09-30

- תיקון איכות שיעור פרטי לפי דיווח משתמש: שפת יעד בפתיחה, הסבר לפני תרגול,
  מניעת לולאות חזרה והמשך מונחה אחרי שתיקה. כל הוראת Realtime יזומה שומרת את
  ההקשר הפדגוגי המלא. נוספו בקר השמעה/דיבור ובדיקות רגרסיה ב־Backend/Web;
  [PLQ-01–05, סעיף 9](docs/22_PERSONAL_COURSES_IMPLEMENTATION.md). אין טענת פריסה או קבלה קולית חיה.

- מימוש מקומי של [קורס אישי ושיעורי בית](docs/22_PERSONAL_COURSES_IMPLEMENTATION.md):
  שיחת AI בכתב/קול, העדפות שמורות ושני אישורים, תוכנית מלאה וגרסאות, רצף שיעורים,
  סיכום תמציתי ותרגול אחד בכל פעם עם שמירה, רמז ומשוב. נוספו API, מיגרציה ושמונה תרגומי UI.
  נבדקו Backend, Web, PostgreSQL disposable ומסכי Edge; אין טענת פריסה או אימות ספק חי.
  תוקנו גם ספירות קטלוג API וטבלאות ובדיקות integration שהתיישנו. פירוט ראיות ב־docs/11.

- הרחבת [אפיון הקורס האישי](docs/21_PERSONAL_COURSES_AND_HOMEWORK_PROPOSAL.md) לפי בקשת המשתמש:
  סשן היכרות אינטגרלי עם מורה AI בכתב ובקול, שמירת העדפות והצגתן לאישור לפני יצירת מפת הדרכים,
  ולאחריה אישור התוכנית או בקשת שינויים. נוספו PC-19–PC-28 ומסכי SCR-PC-00A–00B.
  תיעוד בלבד; ההמחשה הקודמת וקוד המוצר לא הורחבו בסבב זה.

- הוספת [אפיון מוצע לקורס אישי ושיעורי בית](docs/21_PERSONAL_COURSES_AND_HOMEWORK_PROPOSAL.md):
  כל היחידות ותוכנן גלויות בעת היצירה, תוכנית בעלת גרסה, חבילת תרגול מקושרת לכל שיעור,
  שמירה והמשך, משוב וקשר לשיעור הבא. כולל PC-01–PC-18; שינוי תיעוד בלבד, ללא טענת מימוש או פריסה.

- הרחבת האפיון לרמת תעשייה וניהול: Project Charter, בעלי עניין, CTQ, שרשרת ערך,
  SIPOC, קטלוג תהליכים, Service Blueprint, RACI, KPI Dictionary, FMEA ו־governance.
- הוספת קטלוג As-Built מפורט של היכולות הנוכחיות בכל ארבעת הרכיבים.
- הוספת קטלוג מסכים עם routes, wireframes, מקורות נתונים, פעולות, הרשאות,
  מצבי loading/error/empty/locked וקריטריוני קבלה.
- הוספת קטלוג דרישות פורמלי עם מזהי BR/FR/NFR, עדיפויות, acceptance וסטטוס,
  וכן קטלוג Use Cases מפורט לתהליכים המרכזיים.
- הוספת 11 UML Sequence Diagrams בפורמט PlantUML עבור Auth, refresh, capture,
  practice, semantic edit, reading, private lesson, billing, word packs, transfer ו־deployment.
- החלפת `AGENTS.md` במדריך AI מלא הכולל source-of-truth hierarchy, invariants,
  סטטוס working tree, workflow, impact checklists, quality gates ו־handoff format.
- תיעוד מפורש של המעבר הלא־שמור מ־Anthropic ל־OpenAI עבור AI Reading כ־WIP
  בבעלות המשתמש, ללא הצגתו כ־baseline יציב או deployment.

## 2026-09-29

- יצירת פרויקט האפיון המאוחד.
- מיפוי ארבעת מאגרי הקוד לפי ה־commits המופיעים ב־README.
- תיעוד ארכיטקטורת Core + Product Backend + Web + Chrome.
- תיעוד חוזי API, 13 טבלאות Core ו־37 טבלאות `product_gotit`.
- הוספת מודל אבטחה, תפעול, בדיקות, roadmap ומטריצת עקיבות.
- זיהוי פער: קטלוג `GET /api/v1` ב־GotIt מפרסם 49 נתיבים, בעוד שבקוד קיימים
  56 handlers מוצריים; שבעת נתיבי ניהול השיעור הפרטי החדשים חסרים בקטלוג.

2026-10-06 ? Backend `ae2ae7f358a9d0b01fa6dcdcb4141b25431a96f1`: prevent premature repeated words across matching boards; red/green regression, 209 fast and 63 PostgreSQL tests passed. Deployment pending. [Evidence](docs/29_MEANING_MATCHING_ROUNDS.md#backend-follow-up-unseen-words-across-standalone-rounds).

2026-10-06 ? Matching repair deployed: production Web `ffcebc8`, DEV Web `ffd766e`, both Backend services `ae2ae7f`. Exact SHA/Live, readiness and delivered assets verified; DEV ten-word three-board smoke passed with distinct vocabulary after the server fix. Production full gameplay remains limited by an empty account. Main fix `600aafd` is retained; unrelated gated auth code was excluded from the production release. [Release evidence and limits](docs/29_MEANING_MATCHING_ROUNDS.md#deployment-and-acceptance-evidence--2026-10-06).

## 2026-10-06 — DEV unit sequencing source checkpoint

Backend `b3c1b737ea1385644bc114366dc2e46b0dd51146` requires word evidence before teacher entry and exposes owned cached word images. 232 fast / 68 PostgreSQL tests pass. DEV deployment pending, production excluded. [Contract and evidence](docs/31_LEARNING_PATH_FIDELITY_DEV.md).

## 2026-10-06 — DEV program UI source checkpoint

Web `914aa06b9e7220cda0cdc45140a49b7a395f701d` implements map navigation, word/activity detail, level browsing, new-program language selection and centered memorization. Full check and focused regressions pass; full browser sweep and Web deploy pending. Backend `b3c1b73` is exact-SHA Live/ready in DEV. [Evidence](docs/31_LEARNING_PATH_FIDELITY_DEV.md).

## 2026-10-06 — Native reading-guide source checkpoint

Backend 061b1b6 adds owner-scoped, cached native-alphabet guides without a migration. PostgreSQL/targeted provider verification passes; final catalog-count unit assertion and deployment are pending. [Exact evidence](docs/32_PRACTICE_CLARITY.md).

Backend fc9279c resolves the catalog regression: final 239/239 unit tests pass; 32/32 PostgreSQL evidence remains valid for unchanged runtime code. [Evidence](docs/32_PRACTICE_CLARITY.md#backend-final-local-gate).

## 2026-10-06 - Practice clarity Web source checkpoint

Web `47d80b612e4280f199e8571e5426d6a73e709ce6` implements centered meanings, ordered colored ratings, readable pronunciation/autoplay/replay, phrase-aware large tiles, visible level choices, distinct typed recall, and native vocabulary guides. Final 225 unit/20 gateway/type/lint/build/format gates and 39 focused browser scenarios pass (two retries); broad-run limitations and pending source publication/deployment are explicit. [Exact evidence](docs/32_PRACTICE_CLARITY.md#web-source-and-final-local-gates).

## 2026-10-06 - Complete reading guides for large unit lists

Web `0015e1feffeeb30126665d5d676bdace598268ad` continues bounded guide batches through every missing unit word and preserves earlier results if a later provider call fails. Two new unit/two repeated browser checks and type/lint/build/format pass. Publication/deployment remain pending. [Exact evidence](docs/32_PRACTICE_CLARITY.md#large-unit-list-follow-up).

## 2026-10-06 - Resume practice clarity DEV release

Backend `19ca338` preserves concurrent DEV unit study and integrates native guides; 43 focused tests and build pass. Owner confirms DEV target. [Rollout evidence](docs/32_PRACTICE_CLARITY.md#dev-rollout-resumed---backend-integration).

## 2026-10-07 ? Temporary DEV practice hub restoration

Restore `/learn` to the current production layout pending new specification; preserve DEV scoped navigation and the existing learning/lesson implementations. [Scope and verification](docs/34_PRACTICE_HUB_RESTORATION_DEV.md).

## 2026-10-11 — Dashboard design for DEV

Implement both approved dashboard variants with the existing learning, XP and article APIs. Gifts and future onboarding remain deferred. Follow-up Web `778b3be` was pushed to main and deployed to DEV with an immediate four-choice quiz, an RTL account control, separated gift/XP and the animated reference mascot. Render reports Live and authenticated desktop/mobile/readiness checks passed. [Canonical behavior, verification limits and deployment evidence](docs/35_DASHBOARD_DESIGN_DEV.md).

## 2026-10-11 ? Approved practice artboard in DEV

Web `6740e16` reproduces the selected Claude practice screen with ten original illustrations, real progress/history, eight locales and an exact DEV-only rollout gate. Local checks passed. [Canonical behavior and deployment acceptance](docs/36_PRACTICE_DESIGN_DEV.md).

## 2026-10-11 - Focus games in DEV

Implemented approved DEV focus games, generalized transitions and original animated completion using unchanged authoritative practice/speech contracts. [Contract and evidence](docs/37_FOCUS_GAMES_DEV.md).

2026-10-11: Corrected DEV focus-game entry for library languages omitted from profile capabilities, preserved disabled skills, and exposed the five approved games directly. Web source `5d9d3fe`; acceptance and deployment evidence in [37](docs/37_FOCUS_GAMES_DEV.md#dev-entry-regression-and-correction-2026-10-11).

## 2026-10-11 — Local game-design corrections

Restored the original compact exit dialog/copy and flashcard rating/deck motion; matching now previews a dashed pointer/selection/pending connection; final mascot/gift/summary opens as a modal over the retained inert game. Local Web check passed 287 unit and 20 gateway/security tests, typecheck/lint/build, with RTL/LTR and 320/390px Chrome fixture inspection. No publication/deployment or live learning/provider write. [Canonical evidence and release boundary](docs/37_FOCUS_GAMES_DEV.md#owner-game-design-corrections--2026-10-11-local-unreleased).

2026-10-11: Published game-design corrections to DEV at Web `b942ff4`, preserving latest dashboard fixes. Render `dep-db5s9vnlk1mc73b2mkdg` Live; full combined check passed 289 unit and 20 gateway/security tests. Real DEV flashcard/exit/completion-dialog acceptance passed without console errors/warnings; published focus CSS matches the local build. [Deployment evidence](docs/37_FOCUS_GAMES_DEV.md#owner-corrections-dev-deployment--2026-10-11).

### DEV practice alignment — 2026-10-12

Implemented the owner plan-versus-DEV alignment in the DEV-only Web design; preserved server metrics/scoring and existing unrelated work. See [canonical scope and evidence](docs/37_FOCUS_GAMES_DEV.md#owner-plan-versus-dev-alignment--2026-10-12).

### Session-end video correction ? 2026-10-12

2026-10-12: DEV session-end video correction and removal of cloze audio answer leak; server authority and production untouched. [Canonical behavior, scope and evidence](docs/37_FOCUS_GAMES_DEV.md#session-end-reference-video-and-cloze-audio--2026-10-12).

## 2026-10-12 — My Words design in DEV

Approved vocabulary screen with complete card/drawer metadata, real category counts, compound server filtering and retained practice return state. Additive read projection; no migration/Core/production rollout. [Canonical contract and release evidence](docs/38_MY_WORDS_DESIGN_DEV.md).

## 2026-10-12 - My Programs design and dynamic AI artwork (DEV)

Implemented the owner-supplied illustrated programs design, actual course/path progress, localized mascot/flags/greetings, durable owner-scoped cover cache, explicit failure/retry, eight locales and mobile RTL/LTR. [Contracts, verification and exact DEV release](docs/39_PROGRAMS_DESIGN_DEV.md).

2026-10-13: Correct repeated loading of My Programs and My Words through scoped memory snapshots, request coalescing, read-only data/artwork warmup and route module preload. [Canonical implementation and release evidence](docs/39_PROGRAMS_DESIGN_DEV.md#navigation-loading-correction---2026-10-13).

## 2026-10-13 - DEV program chooser

The screenshot-based, dynamic new-program chooser is implemented and locally verified in Web. Final desktop/mobile/browser QA passed after reconnection; the new chooser is now deployed and authenticated navigation is verified in DEV. See [canonical behavior and evidence](docs/40_PROGRAM_CHOOSER_DEV.md).

## 2026-10-13 - Dynamic program map in DEV

Screenshot-based prepared-unit map with real server steps/progress/locks, static
compressed mascot artwork, localized accessible timeline/sidebar and existing
navigation/review scope. Local Web checks and visual QA passed.
[Canonical scope, source and release evidence](docs/41_PROGRAM_MAP_DESIGN_DEV.md).

## 2026-10-14 - Settings reference design in DEV

SCR-11 now has the approved category navigation and profile layout in Web DEV,
with existing supported settings, isolated category saves, eight locales and
320px RTL/LTR. Unsupported account actions remain explicitly unavailable per
owner selection. No API/schema/Core/Backend/Chrome change. Local validation and
exact deployment status are owned by the [canonical settings contract](docs/42_SETTINGS_DESIGN_DEV.md).

## 2026-10-14 - Independent Admin Console foundation

Created a separate React-admin/Node administration foundation with Core-authenticated access, eight explicit module connection states, read-only gateway, CI and a Render Web Service Blueprint. Owner-service management APIs and writes remain deferred. Local checks include 23 tests, build, clean dependency audit, official Blueprint schema validation and isolated desktop/mobile browser QA. [Canonical scope and evidence](docs/43_ADMIN_CONSOLE_FOUNDATION.md).

## 2026-10-16 - Admin Google sign-in, locally verified

Added Google Identity Services login through the existing Core contract with independent active/verified administrator authorization. TypeScript, 31 tests, build, Blueprint validation and mocked local browser login/rejection/retry passed. Published final commit `5aa468c`; CI passed and Render served the new build/configuration/referrer policy. After the owner registered the origin, real Google button loading and opening the official sign-in page passed. No Core/account/role changes; full account login/Core admin-role acceptance remains owner acceptance. [Canonical publication evidence](docs/43_ADMIN_CONSOLE_FOUNDATION.md#google-publication-and-live-check-2026-10-16).

## 2026-10-16 - Operational Admin implementation prepared

Completed the owner-requested Core/Product/Admin implementation for user edits,
subscriptions/access grants, token/reading usage, prompt/policy activation, real
program creation/assignment/learner draft editing, support and audit. Added explicit
staff permissions and authenticator step-up. Core 32 tests; Backend 227 fast and
85 disposable PostgreSQL tests; Admin 39 tests, build, Blueprint and local browser
flows passed. Published review branches/PRs; operational production rollout is
pending Render account connection and ordered migrations. Backend CI currently
stops on pre-existing unrelated formatting. [Canonical evidence](docs/43_ADMIN_CONSOLE_FOUNDATION.md#operational-administration-02-2026-10-16).

## Admin user details — 2026-10-16

2026-10-16 — Added the Admin user card across Core/Product/Admin: scoped histories, recorded learning statistics, course roadmaps and audited profile/notification/lesson preference editing. Local implementation; no production rollout. [Canonical contract](docs/44_ADMIN_USER_DETAILS.md).

Release follow-up: Core, Backend and Admin learner-details sources are pushed to
main and observed Live. Full local integration passed; Backend remote integration
requires the existing missing Core read credential. Exact SHAs, deployment IDs,
acceptance limits and evidence are in [Admin user details](docs/44_ADMIN_USER_DETAILS.md).

## Staff permission provisioning repair ? 2026-10-16

Added the missing `staff.write` to the existing verified GotIt owner through Core's
scoped audited operator bootstrap. Independent production readback confirmed the
grant and audit record; no code/deploy change. [Evidence and acceptance limits](docs/43_ADMIN_CONSOLE_FOUNDATION.md#production-staff-permission-repair--2026-10-16).

## 2026-10-16 - All-user vocabulary and shared stock/AI image replacement

Add the complete application-scoped learner word browser and reviewed multilingual concepts, with atomic provider replacement, persistent retries, MFA and audit. [Canonical contract and release evidence](docs/44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md).

## Quick word-card images and automatic backfill - follow-up 2026-10-16

FR-CON-07/08 removes manual setup from image replacement: cards offer an inline Pixabay gallery and one-click GPT with editable prompt. Migration 1792192000000 derives exact bilingual image identities and reuses existing pictures; learning state is preserved. New unlinked words are prepared within the authorized action. [Current contract, process and production evidence](docs/44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#quick-card-actions-and-automatic-historical-linking-follow-up-2026-10-16).

## 2026-10-16 — AI prompt management

Implemented modular prompt revisions and Realtime configuration in Backend/Admin, with a synthetic preview using the actual live-call composer. Canonical scope, checks and rollout boundary: [44](docs/44_AI_PROMPT_MANAGEMENT.md). No deployment or live provider call.

## 2026-10-16 - Program content administration

Added scoped shared/personal unit editing, authored reading/practice/teacher guidance,
course revision with retained historical evidence, published template discovery,
Realtime previews and credential-free snapshots, and measured lesson statistics.
[Canonical contracts, verification and rollout](docs/45_ADMIN_PROGRAM_EDITOR.md).

## 2026-10-16 - Automatic lexical meaning assignment

Implemented local AI classification, durable versioned queue/bindings, historical backfill and Admin status. New migration 1792194000000; live rollout pending. [Contract](docs/44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-assignment---2026-10-16).


## 2026-10-17 - Inline interview preference correction

- Added inline editing to every course interview preference group, including empty
  lists; retained failed drafts, explicit Save/Cancel and pending-edit approval guards.
- Allowed correcting target language before the first plan while retaining the lock
  for existing plans. No migration/configuration change or deployment.
- [Contract and verification](docs/22_PERSONAL_COURSES_IMPLEMENTATION.md#inline-interview-preference-editing---2026-10-17).

Follow-up DEV deployment completed: Web `50ca36d` and Backend `7d45042` are Live,
including the matching visibility and course vocabulary overlap corrections.
Health/readiness and authenticated review/editor/cancel acceptance passed. No
production deployment or migration. [Release evidence](docs/22_PERSONAL_COURSES_IMPLEMENTATION.md#completed-inline-review-dev-rollout-and-acceptance---2026-10-17).


## 2026-10-17 - Settings correction (local Web)

Replaced Google/Apple connection placeholders with supported Google/Facebook/email
sign-in availability. Grouped email/Push reminder controls, explained disabled
states and future WhatsApp, preserved drafts/opt-out and changed-field saves,
and avoided repeat Push setup for unrelated edits. See
[canonical scope and verification](docs/42_SETTINGS_DESIGN_DEV.md#owner-correction---2026-10-17).
No deployment or provider-delivery acceptance is claimed.


## 2026-10-18 - Admin curriculum editing

Implemented and locally verified the Admin curriculum workspace and server-owned station settings. No production deployment, migration or production content changes. See [canonical contract and evidence](docs/47_ADMIN_CURRICULUM_WORKSPACE.md).


2026-10-18 ? Admin curriculum workspace deployed to separate DEV Admin (2528312) and existing DEV Backend (4925fad), with verified DEV-only prerequisite migrations, backup/restore rehearsal and live health checks. Production untouched. See docs/47_ADMIN_CURRICULUM_WORKSPACE.md for exact release and acceptance limits.

## 2026-10-21 — Cloze whole words and sentence completion

- Implemented Unicode-aware whole-word/expression redaction and corrected the
  automatic transition that stopped sentence feedback after 1.9 seconds.
- Added regressions for the `no`/`Noa` case, multilingual boundaries, phrases,
  complete sentence playback, final-question progression and speech failure.
- [Canonical scope and local verification](docs/37_FOCUS_GAMES_DEV.md#whole-word-cloze-and-uninterrupted-sentence-feedback--2026-10-21).
  Released to DEV on Web `2c354a1` and Backend `8893bce`, both Live with public
  readiness and delivered-code checks. Production and existing worktrees are preserved.

## 2026-10-21 — Adaptive lessons: DEV release evidence

Final Backend/Web/Admin commits are Live in DEV, the dedicated migration is applied, and one real synthetic provider acceptance passed. The latest status supersedes earlier local-only checkpoints. [Canonical rollout, checks and limits](docs/48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#14-פריסת-dev-ובדיקת-ספק--2026-10-21).

## 2026-10-30 - Administrator PRO access

Fix administrator PRO eligibility in Chrome, remove admin commercial AI/minute quotas, and clarify unlimited access in Web. No account promotion or paid subscription was created. [Canonical contract and release](docs/50_ADMIN_PRO_ACCESS.md).
