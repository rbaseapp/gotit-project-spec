# 20 — קטלוג Use Cases

## 2026-10-30 - UC-01: Chrome session continuation

Reopening Chrome refreshes the saved session. Temporary failures retain the
account for retry; rejected Google refresh tries non-interactive same-user
authentication. Consent or an account mismatch requires an explicit login.
[Canonical flow and acceptance](06_CHROME_EXTENSION.md#2026-10-30---persistent-extension-authentication-146-local).

## 2026-10-26 - Curriculum studio

Authorized administrators prepare/review/try drafts before publishing; learners acknowledge an exact reading version without receiving mastery evidence.
[Canonical contract and evidence](49_CURRICULUM_STUDIO.md).

## 2026-10-21 — Adaptive private lessons (local implementation)

UC-07: resolve current content/duration → prepare and review activity bank → answer/hint/retry with task identity → server-selected next activity → report from actual server turns.
[Approved design, implemented contract, verification and rollout limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#13-החוזה-הממומש-לאחר-אישור-הבעלים--2026-10-21).

## Admin recent activity ? 2026-10-16

UC-ADM-ACT-01: a verified administrator reviews, pages, refreshes and opens recent activity; failed feeds can retry independently and writes retain existing permission/MFA checks. [Canonical use case](46_ADMIN_ACTIVITY_DASHBOARD.md).


## 2026-10-16 ? Multilingual concepts and shared images

UC-CON-01: staff create a reviewed meaning and language forms; UC-CON-02: learners reuse that meaning?s image across languages; UC-CON-03: staff reset an image without changing learning evidence. [44 ? Multilingual concepts and shared images](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md).

## Admin owner feedback 0.3 — 2026-10-16

Staff can inspect a learner, unlock, select role/permissions or plan, provide a reason and review the persisted result; guide/catalog flows require reading access only. [Canonical requirements, contracts, checks and rollout](43_ADMIN_CONSOLE_FOUNDATION.md#owner-feedback-completion-03-2026-10-16).

## 2026-10-12 — Navigate with fixed application chrome

When the next same-language page is loading, the existing goal/streak remain visible. Fresh server data updates them in place; an unknown new language does not inherit old metrics. [Lifecycle correction](05_WEB_FRONTEND.md#persistent-metrics-during-navigation).

An authenticated DEV learner moves between Today, practice, My Words, programs
and other shell pages. The same topbar and status panel remain in the same shell
position with unchanged labels/order/design; active-route highlighting and live
data update. A language change invokes the owning page's scoped behavior and
synchronizes mounted consumers. Add word remains available in the common account
menu through the existing entitlement check. [Canonical behavior and evidence](05_WEB_FRONTEND.md#owner-correction-one-fixed-today-design).

## 2026-10-11 — Fixed daily task rewards and answer Toasts (DEV)

Owner now selected fixed 100/75/50 XP completion bonuses. Server ledger awards once
per scoped profile day; Web displays server amounts/claimed state and persistent
green/red quick-review Toasts with success confetti. Additive dashboard contract;
existing XP tables, no migration, Core/billing or privacy expansion. Completion
criteria, cap separation, sequence, checks and rollout are owned by the
[canonical dashboard follow-up](35_DASHBOARD_DESIGN_DEV.md#fixed-task-rewards-and-answer-toasts--2026-10-11).

## 2026-10-11 — UC-05 dashboard quick-review continuation

Choose an answer -> server receipt -> brief inline feedback and highlighted choices
-> automatic next question or session completion. A failed attempt preserves its
intent; a failed close retries closure without rescoring.
[Canonical flow and verification](35_DASHBOARD_DESIGN_DEV.md#owner-acceptance-corrections--2026-10-11).

## 2026-10-06 - Meaning recognition rounds and touch repair

UC-05: arrange meanings, check the board, inspect feedback and continue to the next round. Smart sessions alternate with ordinary server-selected practice and can return to recognition before summary. Touch cancellation leaves placements unchanged. [Detailed flow](29_MEANING_MATCHING_ROUNDS.md).

## 2026-10-06 - Fullscreen game entry follow-up

Web `9cff6a0f1de1c22da04e6d5ed285171d258457fb` follows the Figma correction. Fullscreen game entry stays contained in RTL; regression now samples the mounted game at animation start/middle/end. 84 viewport cases and local check (207 unit / 20 gateway-security), formatting and zero-finding audit passed. **DEV Live at exact source; delivered CSS and readiness verified; 393/393 local browser cases passed. Linux CI passed 207 unit / 393 browser / 20 gateway-security cases, build/type/lint and zero-finding audit; production excluded.** [Canonical source, behavior and release gate](28_UX_2_1_DEV.md#2026-10-06---game-entry-regression-follow-up).

## 2026-10-06 - Figma fidelity correction, DEV Live

Web `e1948281adabe34d2ff6c4e4dc4f949e90c33436`. UC-UX-02: learner sees the actual recommended lesson and start/warmup first, opens the current-teacher picker or advanced adjustment dialog, then enters a sidebar-free voice conversation with replay/translation/end and expandable real history. UC-UX-04 retains real resumable-activity priority. **DEV Web is Live at this source; authenticated home/program/preparation UI smoke and three DEV readiness endpoints passed. Active voice appearance is fixture-verified; no real provider call was started.** **Historical CI checkpoint: 333 browser passes / 60 initial demo-game overflow failures, resolved and verified by the 9cff6a0 follow-up above.** [Canonical changes and evidence](28_UX_2_1_DEV.md#2026-10-06---figma-fidelity-correction-local-checkpoint).

## 2026-10-05 - UX 2.1 DEV checkpoint

| ID       | Flow                                                               | Alternatives/control                                                                                      |
| -------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| UC-UX-01 | Captured/library/pack words → smart/manual game → same origin      | No program required; selected words and library context retained; server owns queue/scoring.              |
| UC-UX-02 | Program/free lesson preparation → independent warmup → preparation | Teacher/support/topic draft scoped to user/app/language/course; expiry/corruption ignored; no auto-start. |
| UC-UX-03 | AI preview → immediate reader → automatic publication              | Failure retains text and stable publication intent; quiz only after saved reading identity.               |
| UC-UX-04 | Explicit program selection → language-specific home next lesson    | No first-course default; empty-language course stays available; existing active session has priority.     |

[Canonical coverage, local verification and deployment blocker](28_UX_2_1_DEV.md).

## 2026-10-05 - Email verification and recovery

UC-01 registration now requests a code before creating an account; verification chooses a password and returns to login. Recovery requests a code generically, replaces the password and revokes every session after proof. [Alternatives, error states and acceptance](27_EMAIL_AUTH_RECOVERY.md#process-screens-and-compatibility).

## 2026-10-05 - Selected-language practice

UC-05 / P08: learner selects a language; preserve it while languages load, then create practice scoped by exact code and compatible script. Alternatives: retry failed language loading before unscoped start; omit bad legacy items or return no-eligible when all invalid; reject explicit incompatible items and resumed sessions of another selected language before displaying content. [Canonical behavior and production evidence](26_PRACTICE_LANGUAGE_ISOLATION.md).

## UC-02A - Translate with Google without a paid plan

Actor: authenticated free learner, including an expired trial. Trigger: Google translation in SCR-X01 popup or SCR-X02 inline. Submit bounded text with explicit `dictionary` to P04; Backend validates identity/input, invokes configured non-AI translation, stores bounded trace and returns signed candidate meanings. Success ends at showing the translation. A separate save still requires `vocabulary.write`; AI and auto/profile requests retain their existing gates. Invalid auth/input and unavailable provider use existing error/preview states. Maps FR-CAP-008 and SEQ-03; [evidence](10_OPERATIONS.md#2026-10-05---free-google-preview-rollout).

## 2026-10-01 — חיווי המורה ב־UC-07 / UC-11

בהשמעת המורה שנבחר, האווטאר מציג צורות פה לפי מעטפת העוצמה וממצמץ עצמאית;
בהפסקה הוא חוזר למנוחה/האזנה/חשיבה. ב־reduced motion אין תנועת פנים.
החיווי אינו משנה רצף שיעור או זכאות. FR-LESS-006;
[מקור וראיות](25_TUTOR_AVATAR_MOTION.md).

## 2026-10-01 — UC-04B unique unit catalog

The learner opens the English path and sees 60 units of 50 translated words or phrases with no English entry repeated anywhere in the path. Marking one word known changes only that entry's unit progress. During the version-4 catalog migration, prior known declarations follow identical English/Hebrew senses, and prior learning links follow identical senses within the same installed pack; unmatched originals remain archived without assigning progress to replacement words. The existing known toggle, selection and practice flows remain. Backend `10602736bdf5422116eb838e57e9d708318156be` passed local/disposable PostgreSQL checks; live acceptance pending.

## UC-04C - Corrected selected-word flow, 2026-10-01

Actor: authenticated learner with `vocabulary.write`. In the English unit preview, check one or more words and choose Add selected, I already know, or Undo known. Add sends the complete desired linked-ID selection while preserving existing unchecked links. Known/undo sends exactly the checked entry IDs with a boolean to `PUT /word-packs/:id/known`; the server owns known state and any same-sense propagation. Refresh detail/progress and clear checks on success. On API failure, show feedback and keep checks for retry. The former selected-word removal action is absent. Source: `gotIt-front@4512a93c648867af130c973867fdecfb09f96a1e`, locally verified; production smoke pending. The prior UC-04C text below describes the historical UI.

## UC-04C - Manage selected words in an English unit

Actor: authenticated learner with `vocabulary.write`. Trigger: open an English unit preview and check one or more words. Add flow: retain existing linked IDs and include checked IDs in the complete `POST /word-packs/:id/add` selection. Remove flow: omit only checked linked IDs; the empty array clears the last link while the unit remains installed. Refresh server detail/catalog and clear the checks on success. Alternatives: inapplicable action disabled, write in progress, billing restriction, or API error without clearing the selection. This changes pack inclusion, not known state or mastery. Sources: `gotIt-front@623202a3e1f5c51b71baf12bd1c78c4a0967860b` and `gotIt-backend@d8d930a7dfbeb01f8f951359c67a3b837fcc99f7`; local Web/PostgreSQL regressions passed, production smoke pending. Links FR-PACK-006 and SCR-16.

## 2026-10-01 — UC-04B distinct senses

When a learner marks a known word in a named English unit, the server marks matching entries in other units only if the English expression and Hebrew meaning are the same after normalization. A different meaning of the same spelling remains available to learn. `May` as a month and modal `may` are the tested alternative flow in `gotIt-backend@10bf19712bc9831a77dd9672c5f78701577a2966`; local PostgreSQL verification passed, production smoke pending.

## 2026-10-01 — UC-04B Web flow implemented locally

On `/english-learning`, the learner may mark a named unit known directly from its card or inspect its preview and mark one English/Hebrew entry. The card/preview reload server state after each action; an entire known unit is complete, and the next unfinished unit advances. If the learner opens an incomplete unit, the install request contains only unknown IDs. Billing restrictions follow the existing `vocabulary.write` route; API errors use existing feedback. Local source `gotIt-front@cbc5bac2a374e150c3d1ef31e77041cba27f387e` passed flow and responsive regression; production smoke pending.

## UC-04B — Skip a known English word or unit

Actor: authenticated learner in the English/Hebrew path. Trigger: declare one preview entry or a whole 50-entry unit already known. The client sends the selected pack entry IDs to `PUT /word-packs/:id/known`; the server validates pack ownership and write entitlement, records the learner's declaration, propagates repeated English forms within the path, and reports known/completed counts. Subsequent pack practice excludes those words. Alternative: unmark reverses the declaration; wrong-pack IDs fail without partial writes; a billing restriction blocks the write; a pack with pre-existing learning evidence retains that evidence without awarding more. Backend source `gotIt-backend@14012a0c6683dde3659bf9e239a7c016adef9a0b` locally and integration verified; Web/deploy pending. Links FR-PACK-005 and SCR-16.

## UC-13 — Read a source expression with a familiar script (pilot)

Actor: authenticated learner viewing owned vocabulary. Trigger: open SCR-05
or SCR-06. The client reads the owner-scoped library response and places a
stored `transliteration:<language>` guide below the source expression when
present. The primary translation remains a separate line. Without a guide,
or for `hebrew_niqqud`, the reading-guide line is omitted. The learner
may still use the existing reference audio separately. Current pilot data:
84 active English expressions in the requested account have Hebrew guides;
new words do not receive guides automatically. Requirement: FR-LIB-008.
Backend `c138f5464de818552a54ca584c43ccdaee980da0`; Web
`c585b8860756e739859137d6e391643c321c5282`. Locally tested; live
screen verification pending.

## תיקון רצף השיעור — 2026-09-30

חלופה ב־Private Lesson: המשתמש שותק אחרי תום ההשמעה; ה־Web ממתין לזמן חשיבה
ומבקש מהמורה רמז או משימה הבאה. ללא השתתפות חוזרת מופיע כפתור המשך במקום
פניות בלתי מוגבלות. דיבור, השתקה, offline וסיום משהים את המסלול. פרטים: [22, סעיף 9](22_PERSONAL_COURSES_IMPLEMENTATION.md).

## UC-11 — בניית קורס עם המורה

Actor: לומד בעל זכאות. Preconditions: כניסה, זוג שפות ויכולת AI זמינה.
Flow: שאלה אחת בכל פעם → תשובות טקסט/קול → העדפות שמורות וניתנות לתיקון →
אישור העדפות → יצירת תוכנית מלאה → עיון ושינויים → אישור גרסה → שיעור ראשון.
Alternatives: אין מיקרופון → הקלדה; כשל ספק → retry; העדפות השתנו → אישור מחדש;
הקורס הקודם נשמר בזמן השינוי. Postcondition: רק גרסה שאושרה זמינה להתחלת קורס.
Mapping: FR-PC-001/002; SCR-PC-00A–02; SEQ-12.

## UC-12 — שיעור והמשך תרגול באפליקציה

Actor: לומד. Flow: יעד השיעור הבא → הוראה/תרגול → סיכום קצר → כפתור בית →
משימה אחת בכל פעם, משוב והמשך → חזרה לקורס. רמז, דילוג, קול/טקסט ושמירה להמשך
זמינים. אין יצירת בית ללא פעילות לימודית; כשל ספק אינו תשובה שגויה. תוצאות הבית
מועברות לפתיחת השיעור הבא; אי־ביצוע אינו חסם. Mapping: FR-PC-003–005; SCR-10,
SCR-PC-03–04; SEQ-07/12. [פרטי המימוש והחריגים ב־22](22_PERSONAL_COURSES_IMPLEMENTATION.md).

## UC-01 — יצירת session משתמש

Web continuation (`gotIt-front@9fb80b2`): on reopening the browser, the client reads its saved rotating refresh token, exchanges it with Core, and hydrates the live account. A legacy tab token is migrated when read. An expired/revoked token leads to signed-out state and local credential cleanup; explicit logout clears both browser stores. A transient Core/network error leaves the saved token for a later retry. Core's default 30-day absolute expiry still bounds this flow. Locally verified and deployed; production restart smoke pending. Maps FR-AUTH-011 / SCR-01.

| שדה                 | ערך                                                       |
| ------------------- | --------------------------------------------------------- |
| Actor ראשי          | משתמש לא מזוהה                                            |
| מערכות              | Web/Chrome, Core, OAuth provider                          |
| Preconditions       | application `gotit` פעילה; provider configured לפי המסלול |
| Trigger             | בחירת Register/Login/Google/Facebook                      |
| Postcondition הצלחה | user פעיל + auth session + tokens בלקוח                   |
| Postcondition כשל   | אין session חדש; אין מידע עודף על החשבון                  |

Main flow: המשתמש מספק credential → Core מאמת application/input → מאמת credential
או provider identity → יוצר/מחדש user identity → יוצר refresh session → חותם JWT
→ הלקוח שומר tokens לפי המדיניות וטוען identity/profile.

Alternate flows: user קיים, סיסמה שגויה, provider email חסר/לא verified, wrong audience,
user disabled, provider/Core/network unavailable, Google popup canceled.

קישורים: FR-AUTH-001–008; SCR-01; SEQ-01/02.

Facebook SDK alternate flow (`gotIt-front@af299153dde90879aafa0aa3a42e1ae8a8d2469d`): when the Meta popup never invokes its callback, Web ends the busy state after 60 seconds, displays a localized retry instruction and accepts a new attempt. A late callback from the old attempt is ignored. No credential is sent to Core for that expired attempt. Locally verified with `test/facebook.test.tsx` and deployed with a passing public asset smoke; the production UI timeout and live provider acceptance are pending.

## UC-02 — לכידת מילה ושמירת משמעות

| שדה           | ערך                                                   |
| ------------- | ----------------------------------------------------- |
| Actor ראשי    | משתמש מזוהה עם `vocabulary.write`                     |
| Trigger       | selection/double-click/context menu/manual input      |
| Preconditions | session תקף; טקסט 1–500; target language ניתנת לפתרון |
| הצלחה         | item חדש/סנס חדש/occurrence ממוזג + receipt           |

Main flow:

1. הלקוח אוסף טקסט והקשר bounded.
2. Preview פותר שפות ושיטת תרגום.
3. השרת מפעיל provider אם configured, מאמת תוצאה, שומר trace וחותם candidates.
4. הלקוח מציג candidates וסנסים קיימים.
5. המשתמש בוחר translation ו־sense decision.
6. save עם UUID יציב מאמת provenance, locks ו־scope.
7. השרת יוצר/ממזג ומחזיר receipt.

Alternate: אין target/source language, provider unavailable, manual translation,
existing senses require choice, stale merge, invalid/expired token, retry/replay,
same key different payload, subscription required.

קישורים: FR-CAP-001–007; SCR-07/X01/X02; SEQ-03.

## UC-03 — עריכת פריט לימוד

Actor: owner עם write entitlement.  
Preconditions: item קיים ולא שייך למשתמש אחר; detail כולל `updatedAt`.  
Trigger: edit בפרטי item.

Main flow: המשתמש משנה source/languages/translation/type → UI מזהה semantic change
ומזהיר → PATCH עם `expectedUpdatedAt` → השרת נועל, מאמת ומגדיל revision → שומר
history, מאפס evidence עדכני ו־study image → מחזיר detail חדש.

Alternate: concurrent update → 409; same-base languages → validation; lost entitlement;
item deleted/not found; non-semantic status/priority update ללא revision reset.

קישורים: FR-LIB-002–005; SCR-05/06; SEQ-05.

## UC-04 — התקנת חבילת מילים

Actor: משתמש עם write access.  
Preconditions: profile language pair תואם; pack/track/topic פעילים.  
Trigger: בחירת entries ולחיצה Add.

Main flow: list/detail → בחירת 1–100 entries → lock pack/user → upsert membership →
לכל entry חיפוש item same-sense → link/reuse/restore או create → exclude unselected →
receipt totals → CTA לתרגול.

Alternate: entry אינו ב־pack, pack לא תואם/לא קיים, reinstallation, remove keep words,
remove archive exclusive תוך שמירת item עם occurrence/pack אחר/user keep.

קישורים: FR-PACK-001–003; SCR-08; SEQ-09.

## UC-05 — תרגול וניקוד

Actor: משתמש עם `practice.play`.  
Preconditions: active current-revision items; capability נדרש זמין.  
Trigger: smart/manual game.

Main flow: create idempotent session → optional study cards → issue private exercises
→ render prompt → submit exactly one answer mode with stable UUID → server verifies
exercise → scores → atomic attempt/effects/projections/review/XP/activity/receipt → UI
מציג feedback וממשיך → session completed/abandoned.

Alternate: empty scope, skill disabled, provider unavailable, exercise expired/consumed,
stale revision, network timeout/replay, skip, pronunciation permission denied.

קישורים: FR-PRAC-001–004, FR-LEARN-001–004, FR-GAME-001; SCR-03/04; SEQ-04.

## UC-06 — יצירת ופתיחת קריאה

Actor: משתמש עם `reading.ai`.  
Preconditions: quota זמין, provider configured, target language/items תקינים.  
Trigger: Generate במסך Reading.

Main flow: quota check/reserve → resolve targets → provider structured generation →
validate/bind exact targets → optional one repair → signed publication token → preview
לא שמור → user opens → idempotent publication → history/detail → optional article quiz.

Alternate: quota exhausted, provider auth/billing/permission/rate/timeout, missing targets,
invalid response, quota release on failure, expired/tampered publication token.

קישורים: FR-READ-001–005; SCR-09; SEQ-06. ספק הקריאה נמצא ב־WIP מקומי;
בדוק working tree לפני שינוי.

## UC-07 — שיעור פרטי והערכת רמה

Actor: משתמש עם practice access ודפדפן WebRTC נתמך; מיקרופון נדרש רק למענה בקול.
Preconditions: Realtime provider configured; absolute beginner כולל support language.  
Trigger: Start lesson.

Main flow: load setup → preferences/roadmap → create short-lived Realtime session →
WebRTC audio/data → voice or typed answer → timer/mute/translate → wrap-up/goodbye → complete with bounded turns
→ structured report → save continuity/evidence/skill profiles/roadmap → report/level display.

Alternate: permission denied, WebRTC/codec/provider failure, disconnect, user stop, report
timeout/failure/retry, insufficient evidence (range/provisional, no global overclaim).

קישורים: FR-LESS-001–005; SCR-10; SEQ-07.

## UC-08 — רכישת מנוי ועדכון גישה

Actor: משתמש free/trial; Paddle.  
Preconditions: paid plan ו־Paddle config קיימים.  
Trigger: Upgrade.

On the billing screen, a Core-assigned Free plan appears in the current-plan summary.
The offer grid contains purchasable plans only; Free cannot be selected from it.

Main flow: checkout UUID → Core creates/replays hosted transaction → Web opens Paddle →
Paddle sends signed event → Core verifies raw body/idempotency/staleness and updates
projections → billing status derives paid entitlements → clients refresh access.

Alternate: duplicate/failed/stale webhook, past_due grace, cancel scheduled, paused/canceled,
portal unavailable, plan/provider misconfiguration, admin bypass.

קישורים: FR-BILL-001–005; SCR-13/14; SEQ-08.

## UC-09 — Export ו־Import

Actor: משתמש מזוהה.  
Export: הלקוח אוסף עמודים עד `nextCursor=null`, מאמת ומוריד
`learning_library_v1`.  
Import: file local parse ל־`capture_requests_v1`, עד 100 entries, כל entry מקבל
event UUID, השרת מפעיל save/replay ומחזיר 200/207; UI מציג result ומאפשר retry
רק לנכשלים.

Alternate: file גדול/JSON/format לא תקין, entry invalid, deadline partial, lost write
entitlement. אין import ל־score/attempt/XP/mastery.

קישורים: FR-TRN-001/002; SCR-12; SEQ-10.

## UC-10 — שחרור גרסה

Actor: Release Owner/Ops.  
Preconditions: commits מדויקים, approvals, test plan, backup ו־rollback/forward-fix.

Main flow: CI gates → backup → read-only audit/preflight → dedicated migration → deploy
compatible Core/Backend/Web → package Extension candidate → readiness/smoke/metrics →
record evidence and status.

Alternate: dirty/unapproved tree, test failure, migration failure, readiness failure,
provider config mismatch, smoke regression; stop/rollback compatible images/forward-fix.
אין destructive production down אוטומטי.

קישורים: NFR-OPS-001/002, NFR-COMP-001; P16; SEQ-11.

## UC-04A — Follow the English learning path

Actor: authenticated English-source/Hebrew-translation learner. Preconditions: the two English catalog migrations have run and compatible packs are returned by the existing API. Trigger: open `/english-learning` from navigation or SCR-08. Main flow: view three ordered levels and server progress, open the next 50-entry unit, inspect English/Hebrew pairs, install those 50 IDs through the existing add operation, then enter pack-scoped smart practice; revisit the path to see authoritative mastery. Alternatives: catalog unavailable, different profile language pair, API failure/retry, missing vocabulary write entitlement, existing installed unit, or incomplete practice. No progress is inferred from viewing or installing. Source `gotIt-front@4da34116f8b5c6242d5e7ace61f63493ebf185af`; local Web gates passed, production smoke pending. Links FR-PACK-004 and SCR-16.

# Guided learning use cases — 2026-10-06

UC-GUIDED-01 joins owned unit preparation to learn/try/chat, replay, corrected transcript review and atomic report completion. UC-UX-05 connects explicit owned unit meanings to scoped smart/manual practice. UC-UX-06 saves and reapplies account interface preferences. [Main/alternative flows, failures and billing-pause limitation](30_FIGMA_FULL_DEV.md#processuse-cases-and-sequence).

## 2026-10-06 - Complete learning/account Web

Web `2559d5bb22a928add4a56e53e74e9d514d0167fd` implements UC-GUIDED-01 and UC-UX-05/06 from the [canonical sequence and state contract](30_FIGMA_FULL_DEV.md#processuse-cases-and-sequence), including text start without microphone, scope-preserving warmup, stable command retry, review, automatic report after guided closure, and per-account interface save/retry. Independent extension-word games, explicit missing/sense capture and Core minutes remain supported. Full browser/live provider acceptance pending.

## 2026-10-06 — DEV learning-path correction

UC-PATH-01 study then teacher; UC-PATH-02 inspect owned word illustration. See [canonical contract and exact source](31_LEARNING_PATH_FIDELITY_DEV.md).

## 2026-10-06 — Practice clarity / native reading guides

[Canonical behavior, exact source commits, API/provider/data bounds and verification evidence](32_PRACTICE_CLARITY.md). Backend and Web are implemented and locally verified; source publication and deployment remain pending release-target clarification. No new deployment verified.

## 2026-10-06 — Unit study source checkpoint

UC-UNIT-01: select a unit word, load/retry image/example. UC-UNIT-02: choose a game, practise only the unit's unknown words, return to unit words. [Contract, source and verification](32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-07 - Private lesson conversation room

UC-07 supports text start without microphone. Voice permission denial preserves the draft and returns to writing; explicit finish-and-save completes the actual report. [Contract and evidence](33_PRIVATE_LESSON_CONVERSATION_DEV.md).

## 2026-10-11 - Focus games in DEV

UC-05: scoped launch, answer/assess, acknowledge receipt, continue/replay/repair, close and view totals. Alternatives: skip, unavailable speech, save/resume and expired/failed attempt recovery. [Canonical contract and evidence](37_FOCUS_GAMES_DEV.md).

## 2026-10-11 - Owner game-design corrections (local)

UC-05: selecting or dragging a matching pair previews its connection before assessment; acknowledgement shows its result. On completion the final game remains beneath the mascot/gift/summary modal; exit/cancel restores the active game. [Canonical behavior and verification](37_FOCUS_GAMES_DEV.md#owner-game-design-corrections--2026-10-11-local-unreleased).

### DEV practice alignment — 2026-10-12

UC-05: wrong pairs/cloze answers retry the same item; listening reveal queues one repeat; microphone refusal pauses speech stages; only acknowledged operations advance. See [canonical scope and evidence](37_FOCUS_GAMES_DEV.md#owner-plan-versus-dev-alignment--2026-10-12).

### Session-end video correction ? 2026-10-12

UC-05: wrong cloze choices retry without revealing answer audio; successful completion follows the owner video with cumulative gift taps and measured XP arrival. [Canonical behavior, scope and evidence](37_FOCUS_GAMES_DEV.md#session-end-reference-video-and-cloze-audio--2026-10-12).

## 2026-10-12 — UC-03 My Words detail and selected practice

Find/filter words, inspect actual source/evidence in the side drawer, change tags/status through existing guarded endpoints, practice exact selected IDs, and return to the library context. Failed writes retain actionable feedback. [Canonical behavior, API, validation and DEV release evidence](38_MY_WORDS_DESIGN_DEV.md).

## 2026-10-12 - Illustrated My Programs (DEV)

DEV programs now derive card content/progress from existing resources, generate scoped AI covers and language-specific Mohi, and preserve the fixed shared header. API, cache/privacy invariants, responsive QA, checks and rollout are owned by [39 - Programs design DEV](39_PROGRAMS_DESIGN_DEV.md).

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

Admin user inspection: a verified administrator selects a user, inspects independent account/product histories and current access, unlocks editing when permitted, and saves an explicit target/revision/reason. Missing data, owner outage, absent permission, expired MFA and stale state remain visible. [Full contract](44_ADMIN_USER_DETAILS.md).

## All-user vocabulary and quick image replacement - 2026-10-16

UC-ADM-CON: find/filter a learner word, inspect its reviewed meaning or prefill concept creation, then replace the shared image through stock or an edited AI prompt. On ambiguous matching, review mappings; on failure, retain old image and retry the same operation. [Canonical contract and verification](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#all-user-vocabulary-and-quick-image-replacement--2026-10-16).

## Quick word-card images and automatic backfill - follow-up 2026-10-16

FR-CON-07/08 removes manual setup from image replacement: cards offer an inline Pixabay gallery and one-click GPT with editable prompt. Migration 1792192000000 derives exact bilingual image identities and reuses existing pictures; learning state is preserved. New unlinked words are prepared within the authorized action. [Current contract, process and production evidence](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#quick-card-actions-and-automatic-historical-linking-follow-up-2026-10-16).

## Admin program and lesson editor - 2026-10-16

Application-scoped shared and personal unit content, full course revision,
published learner templates, Realtime previews/snapshots and measured lesson
statistics are owned by [45 - Admin program editor](45_ADMIN_PROGRAM_EDITOR.md).
This is local/integration implementation evidence; shared-environment migration
and deployment remain separate.

## Automatic concept assignment - 2026-10-16

UC-CON-04: new-language word resolves to an existing meaning or a new one; UC-CON-05: provider failure resumes from a durable job; UC-CON-06: old saved words are classified by bounded backfill. [Canonical contract](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-assignment---2026-10-16).


## UC-11 inline review alternative - 2026-10-17

After the interview, choose a preference row, edit it, then Save or Cancel. A failed
save keeps the draft for retry; a conflict refresh closes the obsolete editor. Review
and approve the saved preferences before plan generation. [Canonical flow](22_PERSONAL_COURSES_IMPLEMENTATION.md#inline-interview-preference-editing---2026-10-17).


## 2026-10-17 - Settings sign-in and reminder correction

FR-SETTINGS-DEV-004/005 / UC-SETTINGS-DEV-002 / SCR-11 / P03: supported
Google/Facebook/email methods, no Apple placeholder, grouped reminder channels,
explicit availability reasons and isolated changed-field saves are locally
implemented in Web. [Canonical contract, tests and rollout limits](42_SETTINGS_DESIGN_DEV.md#owner-correction---2026-10-17).


## 2026-10-18 - Admin curriculum workspace

FR-ADMIN-CURRICULUM-WORKSPACE / SCR-ADMIN-PROGRAMS / P-ADMIN-CURRICULUM: searchable program/unit navigation, inline words, selected lesson/material/practice editors, explicit content origins and server-owned editable station thresholds/durations. [Canonical behavior, API, local tests and rollout limits](47_ADMIN_CURRICULUM_WORKSPACE.md).

## 2026-10-30 - Administrator PRO access

Existing admin opens Chrome or Web -> current role verified -> full PRO features/unlimited usage displayed -> owning service independently authorizes the operation. Demotion removes the exemption. [Canonical contract and release](50_ADMIN_PRO_ACCESS.md).
