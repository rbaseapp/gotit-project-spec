# 18 — קטלוג יכולות נוכחי (As-Built)

## 2026-10-30 - Persistent Chrome login (local)

Chrome 1.4.6 retains sessions through transient refresh failures and silently
recovers Google sessions only for the original Core user. Local production/DEV
verification passed; real OAuth and Store rollout remain pending.
[Canonical behavior and evidence](06_CHROME_EXTENSION.md#2026-10-30---persistent-extension-authentication-146-local).

## 2026-10-26 - Curriculum studio

Curriculum studio and monthly browser editing verification are implemented and locally verified; provider and hosted acceptance remain separate.
[Canonical contract and evidence](49_CURRICULUM_STUDIO.md).

## 2026-10-21 — Summary and curriculum continuation correction (local)

Subsequently deployed to DEV with owner approval: Backend `f56a85b`, Web `6ef43ba`;
both Live and readiness 200. [Exact evidence and limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#151-פריסה-מאושרת-לdev--2026-10-21).

Responsive report preparation follows shared chrome; naturally finished adaptive
beginner lessons use actual server participation to open follow-up regardless of
the global CEFR text threshold. Summary continues through the unit map.
[Behavior, checks and deployment limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#15-תיקון-סיכום-והמשך-מסלול--2026-10-21-מקומי).

## 2026-10-21 — Adaptive private lessons (local implementation)

Adaptive private lessons are implemented locally in Backend/Web/Admin for current and future content; no hosted or live-provider acceptance is claimed.
[Approved design, implemented contract, verification and rollout limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#13-החוזה-הממומש-לאחר-אישור-הבעלים--2026-10-21).

## 2026-10-17 — DEV matching source words

Web correction keeps words visible on the final matching board and after resume,
with audio playback retained. Two reproduced-before/passed-after locale
regressions and full Web check passed (360 unit and 21 gateway/security cases);
exact-source DEV rollout and same-session authenticated before/after acceptance
passed. The final board now displays words with progress preserved.
[Current release evidence](37_FOCUS_GAMES_DEV.md#matching-source-word-visibility-correction--2026-10-17).

## 2026-10-17 — DEV email verification activated

DEV email registration now has configured transactional OTP delivery and requires
the valid code before creating a password account/session. Live negative and
successful verification checks passed; Resend reports delivered, with independent
mailbox receipt unverified. Production was not changed by this task.
[Current DEV configuration, tests and release evidence](27_EMAIL_AUTH_RECOVERY.md#dev-activation-and-acceptance--2026-10-17).

## 2026-10-17 - Homework source-schema correction

Homework generation now keeps free-form saved quotes in request data and uses safe source IDs in strict provider schemas. Implemented, locally verified and deployed to DEV at f0233a3. Live preparation returns 200 and authenticated saved homework resume passes. [Contract and evidence](22_PERSONAL_COURSES_IMPLEMENTATION.md#homework-source-identifiers-and-safe-provider-diagnostics---2026-10-17).


## 2026-10-17 — Automatic multilingual word meanings

Automatic meaning assignment supports new and historical words across accepted languages, scripts and regional tags, including existing automatic image meanings. Live and backfill quotas are isolated and retries resume automatically. Backend/Admin are released and Live; historical reconciliation and the name incident are verified in production. Release evidence is maintained in the [canonical contract](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-multilingual-reconciliation-and-workload-isolation--2026-10-17).

## Admin recent activity ? 2026-10-16

Admin homepage activity feeds and owner-side cancellation/failure filters are published, deployed and verified in the authenticated live Admin. [Scope, boundaries and evidence](46_ADMIN_ACTIVITY_DASHBOARD.md).


## 2026-10-16 ? Multilingual concepts and shared images

Cross-language concepts and shared images are implemented and verified locally; only curated mappings share images. Production unchanged. [44 ? Multilingual concepts and shared images](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md).

## Admin editing visibility 0.3.1 — 2026-10-16

Admin 0.3.1 explains locked editing actions instead of hiding them. Existing deployed 0.3 enables granted edits after Unlock editing; only the UI follow-up requires deployment. [Canonical behavior, verification and rollout](43_ADMIN_CONSOLE_FOUNDATION.md#editing-visibility-correction-031-2026-10-16).

## Admin owner feedback 0.3 — 2026-10-16

Owner accepted operational 0.2. Follow-up 0.3 adds role/access management, real base prompt visibility, prepared English curriculum and Hebrew help; its production rollout is tracked separately. [Canonical requirements, contracts, checks and rollout](43_ADMIN_CONSOLE_FOUNDATION.md#owner-feedback-completion-03-2026-10-16).

## 2026-10-12 — Shared header components (DEV)

Web `03aa2ab` replaces page portals with a persistent shell-owned status display and retains same-language server metrics during loading. Local 317 unit, 20 gateway and delayed browser acceptance passed. DEV `dep-db6jf10n74is73aa107g` is serving this correction; live pending practice/My Words retain metrics. [Canonical lifecycle correction](05_WEB_FRONTEND.md#persistent-metrics-during-navigation).

Owner correction `a3a3065`: one fixed Today design for all DEV shell screens;
page-specific header variants/CSS removed. Local 314 unit / 20 gateway checks and
12 browser comparisons passed. [Canonical correction and release](05_WEB_FRONTEND.md#owner-correction-one-fixed-today-design).

Web `a3a3065` is Live in DEV (`dep-db6hg2om7kps73dulqjg`). Authenticated
acceptance passed on dashboard, practice, My Words and programs with identical
header geometry and styles. This supersedes the initial `bf55d86` visual variants.
Production is unchanged. [Release evidence](evidence/2026-10-12-uniform-header/release.json).

## 2026-10-11 — Fixed daily task rewards and answer Toasts (DEV)

Owner now selected fixed 100/75/50 XP completion bonuses. Server ledger awards once
per scoped profile day; Web displays server amounts/claimed state and persistent
green/red quick-review Toasts with success confetti. Additive dashboard contract;
existing XP tables, no migration, Core/billing or privacy expansion. Completion
criteria, cap separation, sequence, checks and rollout are owned by the
[canonical dashboard follow-up](35_DASHBOARD_DESIGN_DEV.md#fixed-task-rewards-and-answer-toasts--2026-10-11).

## 2026-10-11 — Dashboard acceptance corrections

Web `e5760cc` implements viewport-edge headers, automatic inline review progression
and activity-based task XP badges. [Canonical behavior and verification](35_DASHBOARD_DESIGN_DEV.md#owner-acceptance-corrections--2026-10-11).

## 2026-10-07 — New-program pair discovery

Backend/Web working trees implement explicit catalog-pair discovery and distinct
loading/error/unavailable states for new accounts. Release remains pending.
[Canonical scope and evidence](31_LEARNING_PATH_FIDELITY_DEV.md#2026-10-07--new-program-language-pair-discovery).

## 2026-10-06 - Meaning recognition rounds and touch repair

Production and DEV Web/Backend releases are Live, with full authenticated DEV acceptance and an empty-account production gameplay limitation. Server-backed drag practice now has a named recognition objective, recurring boards, shared green styling and viewport-aligned touch dragging. [Behavior, source and rollout](29_MEANING_MATCHING_ROUNDS.md).

## 2026-10-06 - Fullscreen game entry follow-up

Web `9cff6a0f1de1c22da04e6d5ed285171d258457fb` follows the Figma correction. Fullscreen game entry stays contained in RTL; regression now samples the mounted game at animation start/middle/end. 84 viewport cases and local check (207 unit / 20 gateway-security), formatting and zero-finding audit passed. **DEV Live at exact source; delivered CSS and readiness verified; 393/393 local browser cases passed. Linux CI passed 207 unit / 393 browser / 20 gateway-security cases, build/type/lint and zero-finding audit; production excluded.** [Canonical source, behavior and release gate](28_UX_2_1_DEV.md#2026-10-06---game-entry-regression-follow-up).

## 2026-10-06 - Figma fidelity correction, DEV Live

Web `e1948281adabe34d2ff6c4e4dc4f949e90c33436`. Figma fidelity correction is deployed to DEV; home, programs and lesson preparation have authenticated UI smoke, while active-lesson appearance has deterministic provider-event fixture verification. This supersedes the previous visual-acceptance assumption, not the existing learning/provider contracts. **DEV Web is Live at this source; authenticated home/program/preparation UI smoke and three DEV readiness endpoints passed. Active voice appearance is fixture-verified; no real provider call was started.** **Historical CI checkpoint: 333 browser passes / 60 initial demo-game overflow failures, resolved and verified by the 9cff6a0 follow-up above.** [Canonical changes and evidence](28_UX_2_1_DEV.md#2026-10-06---figma-fidelity-correction-local-checkpoint).

## 2026-10-06 - UX 2.1 active in DEV

UX release `gotIt-front@0e88da53f679a142bf040a51b4c428b6652e0a72` is Live in DEV with authenticated responsive navigation/screen and writing acceptance. Earlier local-only checkpoints below are historical. This is not a production rollout or acceptance of proposed voice/reward protocols. [Canonical DEV release and acceptance](28_UX_2_1_DEV.md#dev-web-release-and-authenticated-smoke-2026-10-06).

## 2026-10-05 - UX 2.1 DEV checkpoint

Web `a535a880c3ee8746ebb49d65ce714ed0fcfd8a70`: UX 2.1 navigation/screens, answer-language letter input, article retry and return contexts are implemented/local-only. No deployment, original-audio replay, durable voice resume, new badges/gifts/ranks, teacher-station readiness or text AI teacher is claimed. [Canonical coverage, local verification and deployment blocker](28_UX_2_1_DEV.md).

## 2026-10-05 - Email verification and recovery

Email verification and password reset are locally/integration verified in Core; Web is locally verified at `da913168f85baddc844978412058cf888117e85c`; Chrome 1.4.5 is locally verified at `46dff89bbc974d932abc7228f09ce23198954a34`; production activation and Store publication remain pending. This supersedes historical missing-feature entries without claiming deployment. [Current source/evidence](27_EMAIL_AUTH_RECOVERY.md).

## 2026-10-05 - Selected-language practice

Backend `e5f4817b8544b95da739ce4f462e95f50b99689c` excludes incompatible source-script items from selected-language practice, including old sessions. Web `e3cab2ef89ed2424c71ae961b6a6cbd44399c1e0` preserves selection through loading/failure and rejects incompatible resumes before cards/exercises. Locally, integration and production verified; live English/Arabic smart smoke passed on 2026-10-05. [Canonical behavior and production evidence](26_PRACTICE_LANGUAGE_ISOLATION.md).

## 2026-10-05 - Google translation for free accounts

Explicit Google (`dictionary`) preview is implemented and locally verified for authenticated free accounts, including expired trials, in the existing Chrome popup and inline API. Saving still requires `vocabulary.write`; AI and auto/profile routing retain their existing gates. [Source SHA, tests and deployment status](10_OPERATIONS.md#2026-10-05---free-google-preview-rollout).

## 2026-10-01 — אווטארים, נפרסו ונבדקו בנכסי Production

`gotIt-front@67034504f698e0c928ea1b703f5c35a116e5d0dd` משפר תנועת פה ומצמוץ
עם פריים מעוגל נוסף לכל דמות. Web check ו־10 בדיקות דפדפן עברו; Render
`dep-davbpls9v7es73f6nk7g` הוא Live ב־SHA המדויק. readiness ונכסים עברו,
וכן smoke פונקציות הרכיב המוגש. שיחה קולית חיה לא אומתה עקב timeout
בחלון Google. [ראיות וגבולות](25_TUTOR_AVATAR_MOTION.md).

## 2026-10-01 — Unique English path in production

Backend `10602736bdf5422116eb838e57e9d708318156be` is Live in Render deployment `dep-davb9j9srm7s73bb3p70` after the dedicated version-4 catalog migration. Production readback confirms 60 packs, 50 entries each and 3,000 distinct English entries, the title **לימוד שפה מאפס**, archived prior known/link rows and exact-sense restoration. Restricted preflight and three public endpoints passed. A signed-in `ori` browser opened Basic unit 3 with 50 words and its existing 48 known declarations. Editorial review of the new model-drafted Hebrew translations remains open. See [path handoff](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Unique English path source

Backend `10602736bdf5422116eb838e57e9d708318156be` is committed and locally/integration verified for the learner-supplied 3,000 unique English entries in 60 units and the title **לימוד שפה מאפס**. The forward migration archives old known/link rows before changing catalog entries and restores only identical source/meaning matches. The previous production catalog and Web release observations below are historical until the new migration and exact Backend deployment are verified. New model-drafted Hebrew meanings still require editorial review.

## 2026-10-01 - Bulk known and undo in production

The current Web release `gotIt-front@5bb3f95e7bd16c252d5b57f1d8ec537c2217d99c` is Live in Render `dep-davaakflot8c73cu3sig`. English unit previews retain multiword checkboxes and Add selected, and offer bulk I already know and Undo known without a Remove selected button. Authenticated smoke confirmed the final Hebrew two-row footer with two selected words, then cleared the checks; the unit remained at 2/50 known. The immediately preceding `e519242` Live release passed reversible bulk known/undo server smoke on two initially unknown words and restored the original count. Web and Backend readiness and the public path returned 200.

## 2026-10-01 - Bulk known verified live; footer layout source verified

Web `e5192422075850a7db6c64134a13565d3c3acf58` was Live in Render deployment `dep-dava57ghfsis73c06h0g`. Authenticated smoke on the English unit preview selected `illegal` and `regulation`, bulk-marked both known, then bulk-unmarked both; the original 2/50 known count returned. Public Web and Backend readiness and `/english-learning` were 200. Web `gotIt-front@5bb3f95e7bd16c252d5b57f1d8ec537c2217d99c` improves the five-button footer width and passed local check/responsive regression, but its own production deploy is pending at this source checkpoint.

## 2026-10-01 - Corrected bulk known controls (source verified)

Web `gotIt-front@4512a93c648867af130c973867fdecfb09f96a1e` replaces the previously deployed Remove selected button in `/english-learning` with bulk mark-known and undo-known for checked words. Add selected and the checkboxes remain. The existing `PUT /word-packs/:id/known` updates learner declarations, without changing pack inclusion or awarding mastery/XP. Local Web check (164 Vitest, 16 gateway, typecheck, lint, build) and targeted responsive Playwright passed. This commit's production deployment and authenticated smoke are pending at this source checkpoint; the older add/remove deployment below is historical.

## 2026-10-01 — Persistent Web authentication

`gotIt-front@9fb80b2` keeps the rotating Core refresh token across browser restarts and hydrates the live account at the next visit. Existing tab sessions migrate when used. Explicit logout and invalid refresh clear the saved token; transient Core/network failure leaves it available for retry. The access token remains memory-only. Core refresh sessions currently expire 30 days after issue by default, even if refreshed. Locally verified and deployed on Render `dep-dav9obaj9qps73e5j320`; public readiness and served-bundle checks passed. Authenticated browser restart smoke pending.

## 2026-10-01 - Multiword English unit actions in production

Backend `d8d930a7dfbeb01f8f951359c67a3b837fcc99f7` and Web `623202a3e1f5c51b71baf12bd1c78c4a0967860b` are Live on Render (deploys `dep-dav9ef1srm7s73eegcng` and `dep-dav9f0lg1s2s73couufg`). In `/english-learning`, the unit preview allows multiple checked words, select all/clear, add selected and remove selected. The existing pack endpoint accepts an empty complete selection so the last link can be excluded without deleting the unit. Both readiness endpoints and the path returned 200. Authenticated smoke verified selection and a reversible remove/re-add of a linked word; zero-link behavior was verified in disposable PostgreSQL, not mutated in production.

## 2026-10-01 — English path final deployment state

Backend `10bf197` and Web `3834823` are Live on Render. The contextual meanings and known-state separation had an authenticated production smoke before the Web layout release; the Web layout release has public route, health and served CSS/JS verification, with 375 local responsive checks. Signed-in visual inspection of the final button layout remains unverified because the earlier authenticated browser tab was unavailable after deployment. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Live English senses and preview source

Backend `10bf19712bc9831a77dd9672c5f78701577a2966` and migration `1790800010000` are production verified by Render exact-SHA Live status, database readback and authenticated month/modal smoke. Web source `383482331ca895c1491123643138bd0973fd7395` fixes wrapping of the single-word known control and passed local UI checks; its deploy is pending at this checkpoint. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — English path sense refinement

Backend source `gotIt-backend@10bf19712bc9831a77dd9672c5f78701577a2966` corrects 213 context-sensitive Hebrew catalog meanings and keeps known-word propagation within a shared English/Hebrew sense. Local and PostgreSQL verification passed; the production correction migration/deploy remains pending at this source checkpoint. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — English prior-knowledge controls in Web source

`gotIt-front@cbc5bac2a374e150c3d1ef31e77041cba27f387e` locally verifies named unit cards, a one-click whole-unit known action, per-word known actions in the preview, reversal, and skipping known entries during installation. It consumes the backend known/completed fields from `gotIt-backend@14012a0`. `npm.cmd run check` passed (160 Vitest, 16 gateway), and 374 Playwright responsive checks passed. Production deployment and authenticated smoke pending. See [SCR-16](17_SCREEN_CATALOG.md).

## 2026-10-01 — Named English units and known-word backend source

`gotIt-backend@14012a0c6683dde3659bf9e239a7c016adef9a0b` locally verifies 60 supplied themed English/Hebrew units and a learner-declared known state. A protected single request can mark an entry or all 50 entries; repeated English words across units share that state. Pack practice skips known entries; completion counts known ∪ mastered without granting mastery/XP. Disposable PostgreSQL tests passed. Production still serves the previous version until the guarded migration and deployment are verified. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 - Shell assessment and notice placement

`gotIt-front@d2d59437d57580ba3e9db5b8cdc933baf798b2db` keeps the latest private-lesson assessment shortcut in the top bar and removes its duplicate sidebar card. The generic live-account notice is removed; Free read-only and demo notices remain. Local Web check and responsive suite passed. See [SCR-00](17_SCREEN_CATALOG.md).

Render deployment `dep-dav3tlnpn0mc73a0fp90` reports `Deploy succeeded | Live` for the exact source SHA. Production Web `/ready` returned HTTP 200. An authenticated `/dashboard` browser reload showed the English A2-B2 assessment in the top bar, no sidebar assessment card, and no generic live-account notice.

## 2026-10-01 — English path card clarity (source)

`gotIt-front@66767de` shows each unit's level name inside its card, so Basic unit 5 and Advanced unit 5 can be distinguished after scrolling. Production catalog inspection confirmed `satellite` in Advanced unit 5. Local Web checks passed. Render deployment `dep-dav2m90jo6nc73f7uefg` is Live for the exact SHA; Web `/ready` returned 200 and an authenticated browser verified both card labels and the Advanced unit 5 preview. See [SCR-16](17_SCREEN_CATALOG.md).

## 2026-10-01 — English path live state

Backend `74eb91d` and Web `4da3411` are deployed on Render. Migrations `6000` and `7000` have run with the dedicated migrator. Production has 10 topics, including the named English learning path with 3 levels, 60 units, and 3,000 entries; each unit has 50. `/ready` returned 200 on both services, and an authenticated browser showed all levels and first/last unit previews. A separate test-account installation was not executed. Evidence: [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Dedicated English learning path Web source

`gotIt-front@4da34116f8b5c6242d5e7ace61f63493ebf185af` implements `/english-learning` with three ordered levels, 50-item units, server-reported mastery, next-unit guidance, preview, and practice. Generic word packs link to it but do not duplicate its units. Local Web check passed (155 Vitest, 16 gateway). The required catalog migrations and live availability have not been verified. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Named English learning catalog

`gotIt-backend@74eb91d5691b357cbbe60e8262135977a5d2921f` locally verifies a follow-up migration that renames the English catalog as a learning path and corrects 72 catalog meanings. The source migration preserves installed learning items. Production migration and availability have not been verified. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — English catalog source, rollout unverified

`gotIt-backend@ba9ab573749d7a2705f44738c40b45d4d30c777a` contains a three-level Hebrew-to-English catalog with 60 units of 50 entries. It is currently implemented through the generic word-pack data model and screen. The dedicated language-learning path requested afterward is not present in this source commit. Migration execution and production availability have not been verified. See [23_ENGLISH_LEARNING_PATH](23_ENGLISH_LEARNING_PATH.md).

## 2026-10-01 — Initial vocabulary reading-guide pilot

Backend `c138f5464de818552a54ca584c43ccdaee980da0` exposes the existing
phonetic fields on owner-scoped library lists. Web
`c585b8860756e739859137d6e391643c321c5282` displays saved
`transliteration:<language>` guides below expressions in the live library and
detail; `adb2011869d851c3e01dc0dfa247e06084604dbe` aligns the guide with
the source expression in RTL layouts. All three code commits passed their
local tests and were observed Live on Render on 2026-10-01. The requested
account has a production-data pilot: 84/84 active English items and 12/12
active Arabic-to-Hebrew items have Hebrew-script guides. The Arabic additions
were verified in the live vocabulary list and item detail. These are one-time
data backfills, not automatic generation for new items.

## תיקון רצף השיעור — 2026-09-30

תיקון נוסף מקומי: פתיחת שיעור בשפה הנלמדת, הוראה לפני תרגול, דוגמאות מתקדמות
ומנגנון המשך אחרי שתיקה ב־Web. כל תור יזום משמר הקשר מלא. מימוש אינו אישור
לאיכות פדגוגית חיה או לפריסה. המקור: [22, סעיף 9](22_PERSONAL_COURSES_IMPLEMENTATION.md).

## תוספת מקומית — 2026-09-30

קורס אישי ושיעורי בית ממומשים ב־Backend/Web: שיחת AI בכתב וקול, שני אישורים,
העדפות וגרסאות, כל היחידות מראש, המשך שיעור, סיכום קצר ותרגול עם שמירה ומשוב.
המקור הקובע לתוספת זו הוא [22](22_PERSONAL_COURSES_IMPLEMENTATION.md). אין שינוי Core/Chrome.
תוכן AI וקול הם Conditional; השינוי טרם נפרס. שימור קורס לאחר זמן וכיול פדגוגי אינם
מסומנים כמושלמים. הספירות הנוכחיות לאחר המיגרציה: 39 טבלאות מוצר ו־68 נתיבי API.

## 1. כללי קריאה

המסמך מפריד בין שלוש שכבות אמת:

- **Stable baseline** — קיים ב־commit האחרון שנבדק ב־2026-09-29.
- **Working-tree change** — קיים מקומית אך אינו commit/verified baseline.
- **Planned/Open** — מתועד אך אינו יכולת קיימת.

אין להציג Working-tree כ־Production. מקור הסטטוס המדויק הוא Git + tests +
deployment evidence, לא תאריך מסמך בלבד.

## 2. Identity ו־Account

| Feature                          | Core | Web | Chrome | מצב        | הערות                   |
| -------------------------------- | ---: | --: | -----: | ---------- | ----------------------- |
| Email registration/login         |    ✓ |   ✓ |      ✓ | Stable     | password 12–128         |
| Google login Web ID token        |    ✓ |   ✓ |      — | Stable     | client per application  |
| Google login Chrome access token |    ✓ |   — |      ✓ | Stable     | `chrome.identity`       |
| Facebook login                   |    ✓ |   ✓ |      — | Stable     | email scope נדרש        |
| Access JWT + rotating refresh    |    ✓ |   ✓ |      ✓ | Stable     | storage שונה לכל client |
| Logout/revocation                |    ✓ |   ✓ |      ✓ | Stable     | idempotent              |
| Application role user/admin      |    ✓ |   ✓ |   חלקי | Stable     | admin loaded from DB    |
| Email verification               |    — |   — |      — | Planned P0 | UI אינו מבטיח           |
| Password reset                   |    — |   — |      — | Planned P0 | ספק email חסר           |

Production activation status for Facebook Login on 2026-10-01: Meta `email`, SDK/domain settings and icon are saved, and Core's provider row points to App ID `2207127606520765`. The owner-reported replacement Core configuration deployment and negative verifier smoke passed. Web `gotIt-front@7c956aa2e517aed331d98ce9228860bb1afb8f3c` is Live, opens the production consent popup and exits an unanswered attempt with retry. Meta's portfolio remains Unverified; only business verification is exposed for this app and the owner has no registered business. Public publication and real-account acceptance remain pending. See [rollout evidence](24_FACEBOOK_LOGIN_ROLLOUT.md).

2026-10-02 live configuration repair and owner-account acceptance: the current Meta App Secret replaced Core's mismatched secret configuration. Environment deployment `dep-davots49v7es738kolqg` is Live at `core-platform@6f4098dcbeb868441a4ed0b9787af1fa84dd5bd6`; Meta app-credential validation and public readiness returned 200. Real Facebook exchange succeeded twice with HTTP 200, authenticated Core session and GotIt profile returned 200, and logout/repeat login passed. The owner's authenticated learning page was observed. Public Meta verification/publication and non-role-account acceptance remain pending. No source/API/schema changed. See [canonical evidence](24_FACEBOOK_LOGIN_ROLLOUT.md).

## 3. Profile ו־Preferences

| Feature                       | מצב    | פרטים                                      |
| ----------------------------- | ------ | ------------------------------------------ |
| source/translation default    | Stable | nullable source enables provider detection |
| timezone                      | Stable | IANA; משפיע calendar day/streak            |
| daily goal                    | Stable | items/minutes/attempts                     |
| new items/day                 | Stable | configurable                               |
| translation method            | Stable | auto/dictionary/ai                         |
| enabled skills                | Stable | 1–5 skills                                 |
| language CEFR self-assessment | Stable | A1–C2                                      |
| system level/range/confidence | Stable | updated from lesson evidence               |
| interests                     | Stable | reading personalization                    |
| UI locale                     | Stable | 8 locales ב־Web/Extension                  |

## 4. Capture ו־Vocabulary

| Feature                         |    Web |      Chrome | Backend | מצב                                 |
| ------------------------------- | -----: | ----------: | ------: | ----------------------------------- |
| Manual capture                  |      ✓ |           ✓ |       ✓ | Stable                              |
| selection/context menu          |      — |           ✓ |       ✓ | Stable                              |
| double-click inline translation |      — |           ✓ |       ✓ | Stable                              |
| floating selection action       |      — |           ✓ |       ✓ | Stable                              |
| contextual preview              |      ✓ |           ✓ |       ✓ | Stable                              |
| auto/dictionary/AI choice       |      ✓ |           ✓ |       ✓ | Stable; availability by config/tier |
| candidate provenance/signature  | parsed |      parsed |       ✓ | Stable                              |
| existing-sense detection        |      ✓ |           ✓ |       ✓ | Stable                              |
| merge/new sense                 |      ✓ |           ✓ |       ✓ | Stable                              |
| save idempotency                |      ✓ |           ✓ |       ✓ | Stable                              |
| edit semantic fields            |      ✓ |   ✓ limited |       ✓ | Stable                              |
| search/filter/sort/page         |      ✓ |           — |       ✓ | Stable                              |
| bulk actions                    |      ✓ |           — |       ✓ | Stable                              |
| tags/examples/occurrences       |      ✓ |           — |       ✓ | Stable                              |
| soft delete/restore             |      ✓ | delete only |       ✓ | Stable                              |
| permanent deletion              |      — |           — |       — | Open                                |

## 5. Word Packs

- Topic/track/CEFR/pack catalog.
- פרטי pack ו־entry preview.
- בחירת 1–100 entries בהתקנה.
- reuse של item קיים עם אותה משמעות.
- progress per pack: linked/new/learning/reviewing/mastered/due.
- remove with `archive_exclusive` או `keep_words`.
- filtering practice/library לפי pack/track/topic.

מצב: Stable ב־Backend וב־Web live; לא מוצג ב־demo/Chrome.

## 6. Practice ו־Learning

| Capability                   | מצב                | מקור סמכות                     |
| ---------------------------- | ------------------ | ------------------------------ |
| smart review                 | Stable             | Backend queue/policy           |
| manual session               | Stable             | Backend                        |
| flashcards                   | Stable             | self-rating scored server-side |
| typed recall                 | Stable             | accepted forms/server scoring  |
| multiple choice              | Stable             | opaque choice IDs              |
| listening + spelling         | Stable             | server exercise + TTS          |
| matching                     | Stable             | server answer mapping          |
| pronunciation                | Stable conditional | configured speech provider     |
| article quiz                 | Stable             | reading-bound exercises        |
| study cards before scoring   | Stable             | no evidence/XP                 |
| study images                 | Stable conditional | Pixabay/OpenAI provider        |
| five-skill projections       | Stable             | attempts/effects               |
| learned/established stages   | Stable             | policy v1.3                    |
| manual mastery override      | Stable             | source=user, no fake evidence  |
| demotion after failures      | Stable             | active recall policy           |
| XP, daily cap, level, streak | Stable             | Backend ledger/projections     |

Smart review queue rotation (`gotIt-backend@d659b274397421685ff840c9013437a366ab1718`): among eligible words, a current-revision word with no successful matching attempt precedes one already solved in matching. Previously solved words rotate from oldest to newest matching success across calendar days. Due status, mastery gaps and active-recall requirements remain in the server policy. Render deployment `dep-daup51s9v7es73aeastg` is Live; production-data queue evaluation selected three different English words from the reported board.

## 7. Dashboard

Stable live capabilities:

- due/new/active/mastered/paused counts.
- daily goal and current progress.
- total XP, level, streak.
- five-skill aggregates.
- weekly activity/time and recent sessions.
- items needing strengthening.
- installed pack progress.
- latest private-lesson assessment shortcut in shell.

Demo dashboard uses local seed/reducer and must not be treated as server truth.

## 8. AI Reading

Stable committed baseline:

- topic, language, CEFR, content type, length and optional item selection.
- smart target selection.
- preview → signed publication token → open/persist.
- target occurrence binding and bounded repair.
- history/detail/delete and article quiz.
- trial/paid quota.
- committed provider: Anthropic adapter.

Working-tree change on 2026-09-30:

- Anthropic adapter/config removed locally.
- `OpenAiReadingGenerator` added locally.
- proposed default `AI_READING_MODEL=gpt-6-luna` using `OPENAI_API_KEY`.
- tests/config/README being adapted.
- all eight Web locale catalogs have local provider-error wording changed from
  Anthropic to OpenAI; Chrome README has a matching local edit.

סטטוס המעבר: **Work in progress, user-owned changes, not baseline** עד commit,
quality gates ו־deployment evidence. אין לערוך או לבטל שינויים אלה בלי בקשה מפורשת.

## 9. Speech ו־Images

- Google TTS/STT adapter עם locale/voice/model mappings.
- Azure TTS/native pronunciation adapter.
- WAV validation ו־transient user audio.
- pronunciation equivalence/homophone handling.
- Pixabay safe/relevant image search.
- OpenAI generated image fallback.
- shared image asset/cache/attribution.

היכולות conditional: route קיים אך `capabilities` עשוי להחזיר unavailable כאשר
credential/provider חסר.

## 10. Private Lesson

Stable:

- setup per target language.
- standard/absolute beginner mode.
- support language, CEFR, duration 1/5/10/15.
- female/male voice וחמש מהירויות.
- focus areas/custom focus.
- correction mode ו־vocabulary mode.
- roadmap recommended/communication/grammar.
- Realtime WebRTC session עם short-lived secret.
- microphone mute, timer, translation of latest tutor sentence.
- opening/wrap-up/finish lifecycle.
- completion report: strengths, corrections, grammar, vocabulary, suggestions.
- lesson history/detail/delete.
- skill evidence, level range/confidence ו־roadmap milestone progress.

מגבלה: איכות, latency, device microphone ו־model availability דורשים live/device
acceptance; test מקומי אינו הוכחה לחוויה חיה.

## 11. Billing ו־Entitlements

- Core plans, free/trial/paid status.
- product trial ממועד יצירת user.
- monthly/yearly plans לפי catalog.
- Paddle hosted checkout ו־customer portal.
- signed webhook fulfillment ו־idempotency.
- grace ל־past_due.
- Web subscription banner ו־billing screen.
- Web billing מציג Free רק כתוכנית נוכחית לפי Core, ולא כהצעה לבחירה בקטלוג.
- Backend guards ל־vocabulary write, practice, reading ו־speech.
- admin bypass לפי role מהמסד.

Production finance/legal/reconciliation נשארים rollout work עד ראיה מתועדת.

## 12. Transfer, Help ו־Legal

- paginated `learning_library_v1` export.
- `capture_requests_v1` import עד 100 entries ו־partial result.
- Help center קיים.
- Terms, Privacy ו־Refund pages קיימים עם route aliases.
- account permanent deletion ו־full portability process עדיין אינם שלמים.

## 13. Platform/Operations

- health/readiness לכל services.
- graceful shutdown ל־GotIt/Gateway.
- structured/redacted logging.
- CORS/origin/security headers/rate limits.
- explicit GotIt migrations ו־preflight scripts.
- Docker/Render manifests.
- automated test suites בכל repo.
- Chrome MV3 build/package verification.

פערים: monitoring/alerting, restore drill, generated API contract, Core migrator
separation ו־cross-repo compatibility CI.

2026-10-02: `gotIt-front@3fa4da4f31023682c9308d686fb04dbb0676b590` slows avatar lip response for FR-LESS-006; locally verified (173 Vitest, 16 gateway, 2 avatar Playwright). Exact SHA is Live on Render; production delivered-code/readiness smoke passed. See [canonical behavior and regression evidence](25_TUTOR_AVATAR_MOTION.md).

2026-10-02 follow-up: `gotIt-front@3ec2d2899e4cf6504e65aba01f19e425c9a87942` further slows FR-LESS-006 avatar lips; 173 Vitest, 16 gateway and 2 avatar browser tests passed. Exact SHA is Live; production readiness and delivered-code smoke passed. [Current thresholds and evidence](25_TUTOR_AVATAR_MOTION.md).

# Guided learning/account DEV checkpoint — 2026-10-06

Backend `468357129d919b1dcacd15a409ec78d77e69bf68` and Web `7c68ca16a7b6ef2633bfe0424207fea301ff6dea` are Live in DEV. Canonical learning/account families, owned guided activities/replay/report/words/history, scoped independent smart/manual games, reading and saved UI preferences are implemented. Actual provider lesson stages/replay/report/cleanup, teacher sample, reading generation/save/quiz and clickable-letter server grading were accepted. Final Web CI passes 224 unit/406 browser/20 gateway/type/lint/build/audit. DEV reading now uses the available repository default `gpt-6-luna`, replacing leftover Anthropic model configuration. This is not production/physical-device/all-494-frame acceptance; parent/child accounts, deletion and native Play remain deferred. [Exact releases, tests, limits and screenshots](30_FIGMA_FULL_DEV.md#final-deployment-and-authenticated-smoke--2026-10-06).

## 2026-10-06 — DEV learning-path correction

Backend path eligibility and Web program/map/words/activities/levels are deployed and authenticated-smoke verified in DEV only. Final Web 51b92b3 also fixes live-discovered memorization compression and clipped replay; desktop/mobile deployed measurements pass. See [canonical contract and exact source](31_LEARNING_PATH_FIDELITY_DEV.md).

## 2026-10-06 — Practice clarity / native reading guides

[Canonical behavior, exact source commits, API/provider/data bounds and verification evidence](32_PRACTICE_CLARITY.md). Backend and Web are implemented and locally verified; source publication and deployment remain pending release-target clarification. No new deployment verified.

## 2026-10-06 — Unit study source checkpoint

Unit study media before installation is Backend locally/integration verified; scoped Web game selection is in progress; release pending. [Contract, source and verification](32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-07 - Private lesson conversation room

Approved conversation room, inline writing and legacy text entry are implemented in an isolated DEV Web feature branch. [Contract and evidence](33_PRIVATE_LESSON_CONVERSATION_DEV.md).

## 2026-10-07 ? Production practice hub restored in DEV

SCR-03 `/learn` restores the production page at Web `006482d`; local check and responsive scope regressions passed, and exact DEV release/read-only authenticated acceptance are verified. [Canonical behavior and evidence](34_PRACTICE_HUB_RESTORATION_DEV.md).

## 2026-10-11 ? DEV practice design

The selected practice screen is implemented, locally verified and deployed/accepted read-only in DEV at Web `6740e16`; exact release evidence is in the [canonical feature document](36_PRACTICE_DESIGN_DEV.md). Existing practice contracts remain authoritative.

## 2026-10-11 - Focus games in DEV

SCR-04 implements five approved focus games, all transitions and authoritative completion in DEV only. [Canonical contract and evidence](37_FOCUS_GAMES_DEV.md).

## 2026-10-11 - Owner game-design corrections (local)

DEV game visual corrections are implemented and locally verified in the games working tree; deployed acceptance for these corrections is pending. [Canonical behavior and verification](37_FOCUS_GAMES_DEV.md#owner-game-design-corrections--2026-10-11-local-unreleased).

### DEV practice alignment — 2026-10-12

DEV focus practice implements the owner alignment checklist with server authority retained. See [canonical scope and evidence](37_FOCUS_GAMES_DEV.md#owner-plan-versus-dev-alignment--2026-10-12).

### Session-end video correction ? 2026-10-12

DEV-only focus games: session-end video and cloze audio correction locally verified; exact release evidence belongs to document 37. [Canonical behavior, scope and evidence](37_FOCUS_GAMES_DEV.md#session-end-reference-video-and-cloze-audio--2026-10-12).

## 2026-10-12 — My Words DEV implementation

Approved vocabulary design connects search, compound filters, paging, tags, capture, selected practice and reversible library actions to existing APIs. Production is outside release scope. [Canonical behavior, API, validation and DEV release evidence](38_MY_WORDS_DESIGN_DEV.md).

## 2026-10-12 - Illustrated My Programs (DEV)

DEV programs now derive card content/progress from existing resources, generate scoped AI covers and language-specific Mohi, and preserve the fixed shared header. API, cache/privacy invariants, responsive QA, checks and rollout are owned by [39 - Programs design DEV](39_PROGRAMS_DESIGN_DEV.md).

## 2026-10-13 - My Programs / My Words navigation latency

Authenticated DEV navigation now preloads both route modules and read-only data. Owner/query-scoped memory snapshots coalesce requests, stay fresh for 30 seconds, and retain visible content during background refresh. Successful mutations/profile changes invalidate reads; logout/session expiry removes private snapshots and discards late responses. Artwork warmup performs lookup only, with generation remaining on screen demand. No API, database or learning-authority change. [Implementation and measured release evidence](39_PROGRAMS_DESIGN_DEV.md#navigation-loading-correction---2026-10-13).

## 2026-10-13 - Prepared program map design (DEV)

The supplied screenshot is implemented as a dynamic, modular prepared-unit map
under the existing DEV gate. Server progression/locks and the canonical shared
header are retained. Behavior, acceptance, source and exact release evidence are
owned by [41 - Program map DEV](41_PROGRAM_MAP_DESIGN_DEV.md).

## 2026-10-14 - Settings reference design in DEV

SCR-11 now has the approved category navigation and profile layout in Web DEV,
with existing supported settings, isolated category saves, eight locales and
320px RTL/LTR. Unsupported account actions remain explicitly unavailable per
owner selection. No API/schema/Core/Backend/Chrome change. Local validation and
exact deployment status are owned by the [canonical settings contract](42_SETTINGS_DESIGN_DEV.md).

## Operational administration, 2026-10-16

The owner requested completing all eight Admin capabilities, including editing and
program creation. The cross-service implementation, requirements, API/data/security
boundaries, browser states and rollout evidence are maintained in
[the canonical Admin release](43_ADMIN_CONSOLE_FOUNDATION.md#operational-administration-02-2026-10-16).
This records local implementation and verification; production deployment is a
separate explicitly recorded release step. Existing learner Web/Chrome contracts
remain compatible.

## Admin user details — 2026-10-16

Admin user details are locally implemented: account/emails/billing/auth histories, recorded daily learning/game/XP/lesson/program/token data and audited preference editing. Historical unmeasured time/tokens and payment amounts remain explicitly unknown. Production rollout is not included. [Contract and evidence](44_ADMIN_USER_DETAILS.md).

## All-user vocabulary and quick image replacement - 2026-10-16

All-user vocabulary and explicit Pixabay/AI shared-image replacement are released to main and deployed. Paid-provider quality verification remains separate; see the exact production evidence. [Canonical contract and verification](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#all-user-vocabulary-and-quick-image-replacement--2026-10-16).

## Quick word-card images and automatic backfill - follow-up 2026-10-16

FR-CON-07/08 removes manual setup from image replacement: cards offer an inline Pixabay gallery and one-click GPT with editable prompt. Migration 1792192000000 derives exact bilingual image identities and reuses existing pictures; learning state is preserved. New unlinked words are prepared within the authorized action. [Current contract, process and production evidence](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#quick-card-actions-and-automatic-historical-linking-follow-up-2026-10-16).

2026-10-16: new-language shared image linking is production verified for Southern / Arabic through the common recorded Hebrew translation. Backend 6db6db6; [priority rules, tests and live evidence](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#new-language-translation-linking-correction-2026-10-16).

## 2026-10-16 — Modular prompt and Realtime management

FR-ADMIN-PROMPT-001–004: editable instructions/modules, live-lesson sections/stages, supported session parameters and synthetic browser → Backend → OpenAI previews. Existing version/audit/permission boundaries remain authoritative. API, data, privacy, acceptance and exact validation evidence are owned by [44 — AI prompt management](44_AI_PROMPT_MANAGEMENT.md). No live rollout is claimed.

## Admin program and lesson editor - 2026-10-16

Application-scoped shared and personal unit content, full course revision,
published learner templates, Realtime previews/snapshots and measured lesson
statistics are owned by [45 - Admin program editor](45_ADMIN_PROGRAM_EDITOR.md).
This is local/integration implementation evidence; shared-environment migration
and deployment remain separate.

## Automatic concept assignment - 2026-10-16

Automatic AI meaning assignment and historical-word backfill are locally implemented and verified; rollout remains pending. [Canonical contract](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-assignment---2026-10-16).


## Personal course inline preferences - 2026-10-17

Implemented in the local Web/Backend working trees: all interview preference groups
can be edited inline, with Save/Cancel and retained failed input; target language can
be corrected before the first plan. No deployment performed for this change.
[Behavior and verification](22_PERSONAL_COURSES_IMPLEMENTATION.md#inline-interview-preference-editing---2026-10-17).

### DEV rollout completed

Inline preference editing is Live in DEV at Web `50ca36d` and Backend `7d45042`.
The Web release also preserves the matching visibility fix and includes the course
vocabulary overlap correction. Readiness and authenticated editor/cancel acceptance
passed; production was not changed. [Exact release evidence](22_PERSONAL_COURSES_IMPLEMENTATION.md#completed-inline-review-dev-rollout-and-acceptance---2026-10-17).


## 2026-10-17 - Settings sign-in and reminder correction

FR-SETTINGS-DEV-004/005 / UC-SETTINGS-DEV-002 / SCR-11 / P03: supported
Google/Facebook/email methods, no Apple placeholder, grouped reminder channels,
explicit availability reasons and isolated changed-field saves are locally
implemented in Web. [Canonical contract, tests and rollout limits](42_SETTINGS_DESIGN_DEV.md#owner-correction---2026-10-17).


## 2026-10-18 - Admin curriculum workspace

FR-ADMIN-CURRICULUM-WORKSPACE / SCR-ADMIN-PROGRAMS / P-ADMIN-CURRICULUM: searchable program/unit navigation, inline words, selected lesson/material/practice editors, explicit content origins and server-owned editable station thresholds/durations. [Canonical behavior, API, local tests and rollout limits](47_ADMIN_CURRICULUM_WORKSPACE.md).

## Cloze word boundaries and sentence playback — 2026-10-21

Deployed to DEV from isolated Web/Backend correction branches: whole-word or
expression gaps and speech-completion-based automatic progression, including the
final question. Both exact-source Render deployments are Live, with public health
and delivered-code acceptance. Physical audible-output acceptance remains unverified.
[Canonical behavior and verification](37_FOCUS_GAMES_DEV.md#whole-word-cloze-and-uninterrupted-sentence-feedback--2026-10-21).

## 2026-10-21 — Adaptive lessons: DEV release evidence

Final Backend/Web/Admin commits are Live in DEV, the dedicated migration is applied, and one real synthetic provider acceptance passed. The latest status supersedes earlier local-only checkpoints. [Canonical rollout, checks and limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#14-פריסת-dev-ובדיקת-ספק--2026-10-21).

## 2026-10-30 - Administrator PRO access

Administrator PRO access is implemented and verified; backend/frontend production release evidence and Chrome installation limits are recorded separately. [Canonical contract and release](50_ADMIN_PRO_ACCESS.md).
