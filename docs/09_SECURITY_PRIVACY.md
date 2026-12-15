# 09 — אבטחה ופרטיות

## 2026-10-30 - Durable Chrome Google authentication

Tokens remain restricted to trusted extension storage; no new permissions or
provider secrets. Silent recovery verifies the original Core user ID and respects
Core status checks; account mismatch is rejected. Logout fences late credential
writes. Offline account display cannot grant a cached admin role. Existing token
lifetimes are unchanged. [Threat controls and limitations](06_CHROME_EXTENSION.md#2026-10-30---persistent-extension-authentication-146-local).

## 2026-10-26 - Curriculum studio

Editing verification moves to an HttpOnly browser cookie with independent owner authorization. Admin rehearsal is isolated from learner evidence; public units omit authored private answers.
[Canonical contract and evidence](49_CURRICULUM_STUDIO.md).

## 2026-10-21 — Adaptive private lessons (local implementation)

Private criteria remain server-side; owner/revision/deadline checks, authoritative report evidence, atomic purge and seven-day cleanup eligibility apply.
[Approved design, implemented contract, verification and rollout limits](48_ADAPTIVE_PRIVATE_LESSONS_PROPOSAL.md#13-החוזה-הממומש-לאחר-אישור-הבעלים--2026-10-21).

## 2026-10-16 ? Multilingual concepts and shared images

Concept management requires independently verified admin identity, content.write, MFA, reasons, receipts and audit. Shared media uses reviewed descriptions and drops private captured context. [44 ? Multilingual concepts and shared images](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md).

## Admin owner feedback 0.3 — 2026-10-16

Staff promotion requires a separate permission, MFA and verified scoped target; self changes are blocked, target sessions revoked and audit/replay retained. Plan overrides do not mutate provider charges. [Canonical requirements, contracts, checks and rollout](43_ADMIN_CONSOLE_FOUNDATION.md#owner-feedback-completion-03-2026-10-16).

## 2026-10-11 — Fixed daily task rewards and answer Toasts (DEV)

Owner now selected fixed 100/75/50 XP completion bonuses. Server ledger awards once
per scoped profile day; Web displays server amounts/claimed state and persistent
green/red quick-review Toasts with success confetti. Additive dashboard contract;
existing XP tables, no migration, Core/billing or privacy expansion. Completion
criteria, cap separation, sequence, checks and rollout are owned by the
[canonical dashboard follow-up](35_DASHBOARD_DESIGN_DEV.md#fixed-task-rewards-and-answer-toasts--2026-10-11).

## 2026-10-05 - UX 2.1 DEV checkpoint

Return destinations use an internal allowlist; route context cannot authorize resource access. Drafts are owner-scoped/validated/expired; alphabet metadata never renders expected answers. Optional transcript replay uses browser/platform TTS (voice availability varies), not stored teacher audio; no new recording is persisted. Product writes against DEV are blocked operationally because its Backend still points at production; credential change requires owner handoff. [Canonical coverage, local verification and deployment blocker](28_UX_2_1_DEV.md).

## 2026-10-05 - Email verification and recovery

Mailbox proof gates password identity; recovery revokes both token types, and verified OAuth removes pre-verification passwords. Resend receives only recipient/security-email content. Response-body anonymity is implemented; constant-time anonymity is not claimed. [Threat controls and provider boundary](27_EMAIL_AUTH_RECOVERY.md#data-and-security).

## 2026-10-05 - Free Google preview boundary

Explicit `dictionary` preview no longer requires vocabulary-write billing access. Core authentication, user scope, input validation, rate limits and signed provenance remain; the registry rejects AI providers in dictionary routes. Auto/profile routing and paid AI remain gated, and a preview token never authorizes save. No new provider/data category/storage field is introduced. Free users may consume ordinary Google translation under existing rate limits. [Source and negative tests](10_OPERATIONS.md#2026-10-05---free-google-preview-rollout).

## 2026-10-01 — Product-only migrator boundary for known state

The first migration attempt failed because the dedicated GotIt migrator correctly lacks Core schema privileges. `gotIt-backend@8db500a5594fbc99c1d3e104701b31bd37c372b0` uses the existing scoped GotIt profile FK instead of widening the migrator's Core grants. A first known action inserts only standard profile defaults for its Core-authenticated owner; compound ownership and cascade deletion remain. A fresh-user PostgreSQL regression passed; production retry pending.

## 2026-10-01 — Declared known-word ownership

The new known-entry write is authorized with the existing Core-authenticated application/user scope and `vocabulary.write`; clients cannot submit owner IDs. Requested entry IDs must belong to the selected accessible pack before any insert/delete. Repeated English words propagate only within the same learning-path topic and owner scope. Known rows store catalog IDs and a timestamp, not a new source of user text or inferred mastery. The integration suite checked a second user's known count stays zero and rejects unrelated entry IDs. Source: `gotIt-backend@14012a0c6683dde3659bf9e239a7c016adef9a0b`; production rollout pending.

## תיקון רצף השיעור — 2026-09-30

תורות Realtime יזומים כוללים כעת את הקשר השיעור המלא של המשתמש; אין לשלוח
או לתעד מפתח ספק שרתי. שתיקה ופניות המורה אינן מוסיפות ראיות למידה. אין שמירת
אודיו חדשה או הרשאה נוספת. הגבולות והצמצום: [22, סעיף 9](22_PERSONAL_COURSES_IMPLEMENTATION.md).

## עדכון קורסים — 2026-09-30

בעלות נגזרת מ־Core, זכאות `practice.play`, סכמה strict, CAS, receipts ומפתחות תשובות
פרטיים מגינים על כתיבות הקורס והבית. קלטי שיחה הם תוכן בלתי מהימן להנחיות הספק.
נוספו שמירת העדפות ושיחת היכרות מוגבלת, מקטעי לימוד, תשובות ו־snapshots של receipts;
אין שמירת קול גולמי או תמליל שיעור מלא במודול. טיוטת בית מקומית ב־sessionStorage
מסומנת כלא מסונכרנת. [רשימת מידע, מגבלות מחיקה ו־retention ב־22](22_PERSONAL_COURSES_IMPLEMENTATION.md).

## 1. נכסים רגישים

- סיסמאות ו־password hashes.
- JWT, refresh tokens ו־OAuth tokens.
- Paddle API/webhook secrets ונתוני subscription.
- OpenAI/Anthropic/Google/Azure/Pixabay credentials.
- תוכן לכידה: מילה, משפט, URL וכותרת.
- היסטוריית למידה, attempts, רמה ודו״חות שיעור.
- audio transient ומיקרופון.

## 2. Trust Boundaries

```text
Untrusted: browser UI, extension popup/content script, page DOM, user input
Boundary: Web gateway / extension service worker / API validation
Trusted service: Core and GotIt Backend
Privileged: migrator/admin job
External: OAuth, Paddle, AI, Translation, Speech, Image providers
```

כל נתון מהלקוח, provider או DB JSON receipt מאומת לפני שימוש. client-provided
IDs נבדקים מול scope; אין trust ב־application user, role, tier, score או XP מהלקוח.

## 3. Identity ו־Authorization

- Core מאמת audience + application ID בכל access token.
- GotIt מקבל זהות דרך Core `/auth/me` ולא מ־claims שהלקוח מספק.
- כל query משתמש ב־application + user scope.
- role נטען מהמסד; admin אינו claim סמכותי ב־JWT.
- entitlement guard לפני write/practice/reading/speech.
- 404 מועדף על חשיפת קיום משאב של משתמש אחר.

## 4. Session Security

- access token קצר; refresh token random ומסובב.
- במסד נשמר רק hash של refresh secret.
- Web: access token in memory; rotating refresh token in `localStorage` with legacy `sessionStorage` migration; no auth cookies. Explicit logout removes both values.
- Extension: access ב־session storage, refresh ב־local trusted context.
- logout/revocation idempotent.
- אין להדפיס Authorization, Cookie, Set-Cookie, tokens או request bodies ללוג.

Residual Web risk: XSS can read the persistent refresh token from `localStorage`, including across browser restarts. Mitigations: CSP, no inline
scripts ככל האפשר, runtime validation, dependency audit, same-origin gateway ו־
React escaping. מעבר עתידי ל־HttpOnly cookie דורש CSRF design ואינו שינוי נקודתי.

## 5. Input ו־Output Controls

- Zod strict objects: שדות עודפים נדחים בגבולות קריטיים.
- Unicode NFKC ו־whitespace normalization; control chars נדחים.
- BCP-47 canonicalization; IANA timezone validation.
- URL רק HTTP/HTTPS, ללא credentials.
- length/count caps לכל text/array.
- SQL parameterized; dynamic sort/filter מתוך allowlist.
- response parsers strict ב־Web וב־Extension.

## 6. Idempotency ו־Integrity

- key הוא UUID ולא מספר רציף.
- request hash מונע reuse עם payload שונה.
- receipt DB הוא מקור replay; לא recompute לאחר semantic edit.
- exercise כולל private expected answer, scope, expiry, revision ו־consumed state.
- XP ledger unique keys מונעים farming/replay.
- provider selection token חתום, bounded וקשור לשפות/run/candidate.

## 7. Provider Security

- keys ב־server environment בלבד.
- data minimization: רק טקסט/הקשר נדרש נשלח.
- context נחשב untrusted prompt data, לא instruction.
- provider errors מסווגים; auth/billing/permission אינם retryable.
- deadlines ו־response schema מגינים מתגובה תלויה/גדולה/שגויה.
- OpenAI Realtime מקבל short-lived client secret ולא server API key.
- redirect/provider URL אינם נפתחים אוטומטית ללא allowlist/validation.

## 8. Web Gateway Controls

- canonical HTTPS origin ב־Production.
- origin check למוטציות API.
- Core route allowlist.
- path decoding/traversal/backslash/dot-segment rejection.
- body size/type limits ו־rate limiting.
- CSP, HSTS, X-Frame-Options, nosniff, referrer ו־permissions policy.
- microphone מותר ל־self; camera/geolocation חסומים.
- upstream redirect נדחה כדי למנוע credential forwarding.

## 9. Extension Controls

- MV3, no `eval`, no remote code.
- content script מקבל רק feature flags ו־bounded context.
- background message allowlist ו־shape validation.
- storage access `TRUSTED_CONTEXTS`.
- `activeTab` ו־temporary injection לאחר user gesture.
- build verification בודק manifest identity/package contents.

## 10. פרטיות ו־Retention

| מידע                     | ברירת מחדל                                |
| ------------------------ | ----------------------------------------- |
| selected text + sentence | נשמר ב־occurrence אחרי save               |
| paragraph                | נתמך bounded; יש לבחון אם נדרש ברירת מחדל |
| page URL/title           | נשמרים כי המשתמש יזם capture              |
| full HTML/page           | לא נאסף                                   |
| user pronunciation audio | transient, לא נשמר                        |
| lesson raw audio         | לא נשמר על ידי GotIt                      |
| lesson turns/report      | נשמרים בעת complete לפי journal contract  |
| unseen reading preview   | לא נשמר כתוכן פתוח                        |
| provider traces          | metadata bounded; לא secret/token         |
| soft-deleted item        | נשמר עד מדיניות מחיקה קבועה               |

לפני launch יש להגדיר: retention לפי סוג נתון, permanent deletion SLA, account
deletion/export, lawful basis/consent, provider subprocessors, age policy ו־DPA.

## 11. Threat Checklist

| איום                       | הגנה נוכחית                        | פעולה נוספת                     |
| -------------------------- | ---------------------------------- | ------------------------------- |
| IDOR                       | compound scope + ownership         | integration tests לכל route חדש |
| token theft                | short access, rotation, CSP        | incident revocation tooling     |
| brute force                | rate limit + generic login error   | account/email throttling מלא    |
| replay mutation            | UUID + hash + receipt              | metrics על conflicts            |
| XP tampering               | server scoring                     | anomaly detection עתידי         |
| prompt injection           | bounded data + prompt separation   | adversarial provider evals      |
| malicious page → extension | message validation/trusted storage | permission review בכל release   |
| webhook forgery            | raw signature verification         | alert על failures               |
| migration credential abuse | role separation                    | secret rotation ו־job isolation |
| sensitive logs             | redaction/no body                  | centralized scanning/retention  |

## 12. Security Release Gate

- dependency audit ללא high production finding לא מאושר;
- secret scan ו־artifact inspection;
- auth/ownership/entitlement negative tests;
- CSP ו־OAuth origins מול domain סופי;
- Paddle webhook simulation;
- backup/restore ו־migration rollback review;
- privacy/legal review;
- incident owner, rotation runbook ו־contact מוגדרים.

## 2026-10-06 — DEV UX release security follow-up

Web `0e88da53f679a142bf040a51b4c428b6652e0a72` locks the patched source-map-js
1.2.2 after a reproduced high-severity dependency audit failure. Failure-first
offset regressions and a zero-finding production dependency audit passed locally.
The existing DEV product-only runtime role received a new password at the owner's
request without expanded privileges; its corrected connection requires TLS with
full certificate verification. Secret files remain outside Git in a user-only
local directory, and Render credential submission is handed to the owner.
No production credential or privilege was changed. [Evidence and limits](28_UX_2_1_DEV.md).

# Guided activity privacy boundary — 2026-10-06

Owner-scoped bounded temporary text supports active lesson retries/review and is purged with successful report completion or lesson deletion. Audio stays transient. Voice preview sends only fixed public English AI-teacher text, using server-side credentials, timeout/byte limits and existing quota; no learner text/identity is supplied. Client scope, expired status, mixed IDs and stale revisions fail closed. [Contracts and threat controls](30_FIGMA_FULL_DEV.md#data-model-and-privacy). Live provider acceptance remains pending.

# DEV audit follow-up — 2026-10-06

Backend `43a429ceeed3a2cd4715724a4d78568f846ef4d0` patches proxy-addr to 2.0.8 and tests malformed mapped-IPv6 subnet isolation. Numeric trusted-hop policy is unchanged; no production release is implied. [Canonical security/backup evidence](30_FIGMA_FULL_DEV.md#backend-security-release-gate-follow-up).

## 2026-10-06 — DEV learning-path correction

Cached images remain owner-scoped/current-revision; locked meetings reject before provider/wallet work. See [canonical contract and exact source](31_LEARNING_PATH_FIDELITY_DEV.md).

## 2026-10-06 — Practice clarity / native reading guides

[Canonical behavior, exact source commits, API/provider/data bounds and verification evidence](32_PRACTICE_CLARITY.md). Backend and Web are implemented and locally verified; source publication and deployment remain pending release-target clarification. No new deployment verified.

## 2026-10-06 — Unit study source checkpoint

Unit study verifies visible pack/entry before provider or cache access, sends public catalog text only, and retains existing quotas and auth/entitlements. [Contract, source and verification](32_UNIT_STUDY_AND_GAME_SCOPE.md).

## 2026-10-07 - Private lesson conversation room

Text start does not request a microphone; text mode mutes the real track. Drafts remain in memory, provider credentials/identity and temporary retention remain unchanged. [Contract and evidence](33_PRIVATE_LESSON_CONVERSATION_DEV.md).

### DEV practice alignment — 2026-10-12

Microphone consent precedes capture; raw audio remains transient and outside tab checkpoints. Optional translations use the existing signed-preview pipeline without capture creation. See [canonical scope and evidence](37_FOCUS_GAMES_DEV.md#owner-plan-versus-dev-alignment--2026-10-12).

## 2026-10-12 - Illustrated My Programs (DEV)

DEV programs now derive card content/progress from existing resources, generate scoped AI covers and language-specific Mohi, and preserve the fixed shared header. API, cache/privacy invariants, responsive QA, checks and rollout are owned by [39 - Programs design DEV](39_PROGRAMS_DESIGN_DEV.md).

## Operational administration, 2026-10-16

The owner requested completing all eight Admin capabilities, including editing and
program creation. The cross-service implementation, requirements, API/data/security
boundaries, browser states and rollout evidence are maintained in
[the canonical Admin release](43_ADMIN_CONSOLE_FOUNDATION.md#operational-administration-02-2026-10-16).
This records local implementation and verification; production deployment is a
separate explicitly recorded release step. Existing learner Web/Chrome contracts
remain compatible.

## Admin user details — 2026-10-16

Admin user inspection exposes existing scoped data through explicit projections without passwords, hashes, OAuth subjects, audio or expected practice answers. Settings writes retain users.write, MFA, reason, revision, audit and receipt; notification opt-in requires the target verified address. No new collection/retention is introduced. [Contract](44_ADMIN_USER_DETAILS.md).

## All-user vocabulary and quick image replacement - 2026-10-16

All-user reads stay within trusted application scope. Replacement independently requires content.write and MFA; private capture context never enters shared image prompts. [Canonical contract and verification](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#all-user-vocabulary-and-quick-image-replacement--2026-10-16).

## Quick word-card images and automatic backfill - follow-up 2026-10-16

FR-CON-07/08 removes manual setup from image replacement: cards offer an inline Pixabay gallery and one-click GPT with editable prompt. Migration 1792192000000 derives exact bilingual image identities and reuses existing pictures; learning state is preserved. New unlinked words are prepared within the authorized action. [Current contract, process and production evidence](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#quick-card-actions-and-automatic-historical-linking-follow-up-2026-10-16).

## 2026-10-16 — Modular prompt and Realtime management

FR-ADMIN-PROMPT-001–004: editable instructions/modules, live-lesson sections/stages, supported session parameters and synthetic browser → Backend → OpenAI previews. Existing version/audit/permission boundaries remain authoritative. API, data, privacy, acceptance and exact validation evidence are owned by [44 — AI prompt management](44_AI_PROMPT_MANAGEMENT.md). No live rollout is claimed.

## Admin program and lesson editor - 2026-10-16

Application-scoped shared and personal unit content, full course revision,
published learner templates, Realtime previews/snapshots and measured lesson
statistics are owned by [45 - Admin program editor](45_ADMIN_PROGRAM_EDITOR.md).
This is local/integration implementation evidence; shared-environment migration
and deployment remain separate.

## Automatic concept assignment - 2026-10-16

AI assignment accepts only candidate UUIDs from the trusted application. Saved context is bounded/untrusted input; shared concepts retain generic lexical output, not raw source sentences. Worker usage is owner-scoped and quota bounded. [Canonical contract](44_MULTILINGUAL_CONCEPTS_AND_IMAGES.md#automatic-assignment---2026-10-16).

## 2026-10-30 - Administrator PRO access

Only the current server-authenticated application role grants administrator access; cached Chrome roles and client input never grant server authority. [Canonical contract and release](50_ADMIN_PRO_ACCESS.md).
