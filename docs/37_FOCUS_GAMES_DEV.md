# Focus practice games in DEV — 2026-10-11

## Whole-word cloze and uninterrupted sentence feedback — 2026-10-21

FR-FOCUS-DEV-002/008 / SCR-04 / UC-05 / P08: a cloze gap replaces a complete
word or expression. `no` must not create `_____a` inside `Noa`. Backend answer
redaction now checks Unicode word boundaries, keeps contractions and combining
marks intact, and handles accepted expressions longest first in one pass. A
context without a whole matching expression has no cloze gap; the existing Web
translation-prompt alternative applies. Opaque choices and server grading remain
unchanged.

Web also rejects partial-word gaps in previously issued exercises and restored
checkpoints, using the existing translation prompt until a fresh exercise is
issued. This preserves existing sessions without displaying malformed cloze text.

After a committed successful answer, sentence feedback plays to completion before
the normal 1.9-second automatic transition delay starts. This also applies to the
last question and replay. Browser speech end/error releases the transition;
unavailable speech retains the existing explicit error and allows continuation.
Exit/unmount still cancels playback. Playback callbacks are version-bound so a
cancelled utterance cannot release a newer playback. Unanswered and incorrect
exercises remain silent.

Implementation is isolated in Web `gotIt-front-cloze-fix-20261021` (initial base `e4aa25c`)
and Backend `gotIt-backend-cloze-fix-20261021` (base `ca2f360`); existing dirty
main worktrees are preserved. No API shape, scoring, migration, provider or
configuration change. Local verification and release status are recorded below;
no deployment or physical audible-output acceptance is claimed.

Local evidence: Backend typecheck/build, 297 fast tests, all 35 practice lifecycle
tests on disposable PostgreSQL, and formatting of all three changed files passed.
The broad format check reports 261 pre-existing checkout files; they were not
reformatted. The generated admin reference needed the existing build generator
before its source-consistency fast test passed; it has no substantive source diff.
Web passed the full 392-test suite before the legacy-context guard, followed by
all 38 final focus/speech cases including initial and restored malformed prompts.
Typecheck, ESLint, build and 21 gateway/source-map tests passed again after the
guard. Existing large-chunk and
dependency-annotation build warnings remain.

Local Chrome fixtures verified the full utterance text, no automatic speech
interruption beyond the former timer, replay, advancement after end, and release
of the final-question transition after error. Desktop English LTR and 390px
Hebrew RTL/mobile fallback were inspected. Screenshots are under the isolated
Web checkout's `output/playwright/`. Speech events were controlled fakes; these
checks do not establish physical audio quality, external-provider behavior or
hosted rollout. No live learning data was changed.

### DEV release — 2026-10-21

Owner explicitly authorized DEV deployment. Backend source
`8893bce22ed5ebc16b8a0e445de8a129f6f060ac` was published to
`fix/cloze-whole-words-20261021` and deployed on the current live baseline `ca2f360`.
Web source `2c354a1d295d940decfa13cf51afa6c85f20de3a` was published to
`fix/cloze-words-audio-20261021`, rebased cleanly onto the newer live `481631a`
to preserve both intervening lesson-routing commits. After rebasing, typecheck,
ESLint, 68 focus/speech/private-lesson tests in four files, build, and all 21
gateway/source-map tests passed.

| DEV service | Exact deployment | Observed result |
| --- | --- | --- |
| Backend `srv-dar6ei7f3r2c73balbp0` | [dep-dbcafhafngtc739iou9g](https://dashboard.render.com/web/srv-dar6ei7f3r2c73balbp0/deploys/dep-dbcafhafngtc739iou9g) | Deploy succeeded / Live; started 14:53:41 Asia/Jerusalem, 59.5s |
| Web `srv-dar6dng473hc73a0ns1g` | [dep-dbcagh7avr4c73fcpamg](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-dbcagh7avr4c73fcpamg) | Deploy succeeded / Live; started 14:55:48 Asia/Jerusalem, 59.5s |

Public acceptance at 14:57:39 Asia/Jerusalem returned HTTP 200 for Web root and
readiness, Backend health/readiness, entry `index-CwlFscMt.js`, game chunk
`DevFocusGamePage-DPNCbI-3.js` and shared `focusPractice-CTXTJmY7.js`. The delivered
game contains the speech-completion guard, and the shared helper contains the
Unicode whole-word guard. [Acceptance JSON](evidence/2026-10-21-cloze-dev/public-acceptance.json),
[Backend Live](evidence/2026-10-21-cloze-dev/backend-live.png),
[Web Live](evidence/2026-10-21-cloze-dev/frontend-live.png).

Both existing service branches and disabled Auto-Deploy settings were preserved.
No production service, main branch, database, migration, credential or environment
configuration changed. Main refs remain Web `c2ac476` and Backend `8a09d8b`.
Existing learner tabs and their in-progress games were preserved; no fresh live
answer, physical audio test or paid provider call was made. Hosted CI and the full
responsive browser suite were not verified for this deployment.

## Matching source-word visibility correction — 2026-10-17

FR-FOCUS-DEV-001/007 / SCR-04 / UC-05 / P08: matching always displays source
words, including the final board and a restored checkpoint. This supersedes the
optional final audio-board behavior recorded in the 2026-10-12 alignment below.
Per-word playback remains available; matching no longer offers a switch that
replaces words with row numbers. The separate listening game is unchanged.

Root cause: `MatchingGame` automatically initialized `audioBoard` when the board
was last, was not first, and any study card had audio. The prompt still contained
the correct source text. Web `38a46f4e5dfe7b09cd0b9c181d8b73af51eb2126` removes
that display mode and its toggle on actual DEV baseline `71dba25`; server choice
IDs, scoring, hints and XP stay authoritative. No API/schema/provider change.

Two regression cases in `test/focus-games.test.tsx` reproduced the missing words
before the fix and passed after it, in Hebrew and English. Each advances a
five-card matching session to its final three-word board, verifies source labels,
plays audio without another answer, restores the checkpoint, and submits a
correct server-scored match. Full `npm.cmd run check` passed: typecheck, ESLint,
360 unit tests in 59 files, production build and 21 gateway/source-map cases.
The entire 29-case focus suite also passed separately. The full responsive suite,
physical audio and external-provider quality were not rerun for this display fix.
Exact-source [DEV deployment `dep-db9se2mq1p3s739e8790`](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-db9se2mq1p3s739e8790)
reached **Deploy succeeded | Live**, started **2026-10-17 22:05:46
Asia/Jerusalem**, duration **53.9s**, at Web `38a46f4`. `/ready`, entry
`index-_bYGjG1v.js` and focus chunk `DevFocusGamePage-DqDY71xy.js` returned 200;
the delivered focus chunk no longer contains `focusGames.audioBoard`.

Authenticated live acceptance created one five-item matching session, answered
its first two pairs, and reproduced the numbered final board on the old source.
After deployment, reloading that exact session showed `kneads`, `supremacy` and
`bound`, with the same 20 XP and progress 3/5. No additional attempt was submitted
after reload; cold-load browser error/warning logs were empty. [Before](evidence/2026-10-17-matching-words/dev-before.png),
[after](evidence/2026-10-17-matching-words/dev-after.png),
[Render Live](evidence/2026-10-17-matching-words/render-live.png).
Tracked service branch and disabled Auto-Deploy setting are unchanged. Rollback
source is `71dba25`. No production deployment or database/schema change.

The fix is also merged into shared Web `dev` via [PR #15](https://github.com/rbaseapp/gotIt-front/pull/15),
merge `1397841b036767d72809ce6b9f1baf2954c3feda`. Its tree matches the locally
checked patch plus the pre-existing settings release documentation. Hosted CI was
still running when observed; this is not a claim of completed hosted CI or a full
responsive-suite pass. Production main remains `c2ac476`.

Implementation: isolated `gotIt-front-matching-words-dev`, branch
`fix/matching-words-dev-20261017`; existing unrelated working trees are preserved.

## Scope and rollout

The owner requested five working games, every transition and session completion from the approved [Claude artifact](https://claude.ai/artifact/QxCJLacpzBzSSFVDuaotRV), in DEV only. Canonical scope: SCR-04 / UC-05 / P08 / SEQ-17. Web implementation is isolated in `gotIt-front-games-dev`, branch `feat/practice-games-dev-20261011`, based on `6740e16`. The initial release changed only Web. The corrective DEV release below also fixes Backend distractor selection; Core, Chrome and migrations remain unchanged.

The existing `practiceDesignEnabled` gate enables the route only at exact hostname `gotit-dev.rbaseapp.com`; loopback additionally requires the local flag. Production and demo retain their existing implementations. Legacy active sessions without a valid new checkpoint retain the legacy session UI.

## Requirements and acceptance

- FR-FOCUS-DEV-001: Flashcards reveal actual translations and submit explicit again/hard/good ratings. Keyboard 1/2/3 works only after reveal; previous cards are read-only. Matching accepts taps and pointer connections using server-issued IDs. Receipts lock pairs and expose corrections. Duplicate meanings are excluded; mixed practice omits matching with fewer than two distinct meanings.
- FR-FOCUS-DEV-002: Drag submits a server choice ID as `recall / multiple_choice / translation_to_source`, using actual backend-redacted context or a translation prompt if unavailable. Four tiles are shown when the canonical answer is identifiable among authorized study data; every displayed ID remains server-issued. Pointer, touch, click and keyboard share authoritative grading.
- FR-FOCUS-DEV-003: Listening uses actual item audio, slower playback, letter tiles and native input. The complete word is graded by the server, with up to two fresh attempts. Pronunciation records a bounded WAV through the existing assessment endpoint. Permission/provider failures are explicit and skip remains available. Raw audio is never checkpointed.
- FR-FOCUS-DEV-004: One smart-review session retains scoped item IDs through flashcards, matching, drag, listening and pronunciation, subject to existing skills and speech availability. All modes have receipt-based transitions, replay and completion. Optional repair issues fresh recall/flashcard exercises; failures clear on correction of the relevant skill or explicit repair.
- FR-FOCUS-DEV-005: Stable UUIDs preserve creation/attempt intent on ambiguous retry. Owner/session-bound sessionStorage checkpoints retain stage, draft, hints, receipts and authorized study cards within the tab. Server attempt history reconciles interrupted receipts and aggregate XP is rebased to avoid duplication. Expired/consumed exercises recover explicitly. Idempotent completion returns actual aggregate totals/bonus. Cached completed summaries reopen without an invalid active-study read.

## Design and actual-data constraints

Artboard IDs: flashcards `c2ba01cd99c0`, matching `0bd2bff5054f`, listening `94af0f0754d3`, pronunciation `c197ba0bb297`, drag `5233eb7fe040`, end `79da4f5226d7`; transitions `753783791a38`, `0c67d0b9609e`, `a35c865e17dd`, `90672bdc7c20`. Supplied `49f4d980cab5` resolves to another drag-to-listening transition. Generalized transitions cover missing modes.

The 22 raster assets are unchanged originals from exported Claude HTML ZIPs; transition confetti is copied from original SVG. Exported vendor runtimes are not shipped. Web `docs/focus-games-dev/asset-provenance.json` records SHA-256 provenance. Rubik/Nunito, original composition, imagery and completion animation are retained with eight locales, RTL/LTR, keyboard focus and reduced motion.

Sample words, XP, streak and rewards use actual server data. IPA/POS appear only when returned; unavailable stress, syllables, sentence translations and accessory awards are not invented. Matching board content/count depend on the server contract. Listening submits a complete word explicitly because there is no per-letter assessment endpoint. Completion celebrates practice without asserting durable memorization.

## Contracts and process control

Uses unchanged capabilities, session/detail/study, exercises, attempts, item audio/detail, pronunciation assessment and dashboard routes. Scores, semantic revision checks, XP, close bonus, scheduling and streak remain server-owned. Hints and skips are explicit. Exercises are issued only for a visible question or bounded matching board to avoid premature expiry. Issuance has no documented idempotency contract: a lost issuance response can leave an unused exercise; scoring retries remain stable and idempotent.

No new table, provider credential, gateway route or entitlement. Study/cache data are owner-scoped. Save-and-exit preserves the active session. P08 distinguishes self-rating, recognition, recall, spelling and provider assessment without changing mastery/XP thresholds.

## Verification and release

Full `npm run check` passed typecheck, ESLint, 271 unit tests in 50 files, production build, and 20 gateway/source-map security tests. Post-visual-change checks and rendered evidence are maintained in Web `design-qa.md` and `docs/focus-games-dev/README.md`.

Local fixtures verify the complete five-mode flow, pointer drag, native typing, skips, transitions, exit modal and gift/summary. Narrow frames use actual 320/390 CSS-pixel viewports in RTL/LTR. Regression tests cover ambiguous committed-answer retry, lost close response, expiry recovery, fresh listening retry, duplicate meanings, keyboard reveal/rating, repair and checkpoint isolation.

No database command, live learning write, real microphone recording or paid speech assessment was performed. External audio/provider acceptance remains unverified; mocks do not establish it. Read-only deployment acceptance does not start live games until database isolation is confirmed.

Implementation `bf31ffede37ec4c7e0e41761a1849f2b4588d4eb` and final hub-copy alignment `67b6ea209bbcb38cf810f99c60821a51f6d4bc33` published by fast-forward to remote `dev`. Final focused suite: 11 passed, including creation response recovery across reload; lint/build passed. Remote production `main` remains `778b3be97cd40b13283bcd446ff0697901945120`. Initial implementation deployed successfully as `dep-db5q7mbl550s73b1k3a0`. Final copy-alignment deployment `dep-db5qa5qvcj2c738ti0vg` is Live (2026-10-11, 18:03:40 Asia/Jerusalem), verified at the exact source commit. `/ready` and both published focus-game chunks return 200; focus CSS matches the local build byte-for-byte. Authenticated DEV hub shows the corrected listening/drag copy and the more-games dialog exposes matching/pronunciation links. No new live session was started; cold-load error/warning count is zero. Hub listening and drag descriptions now reflect their actual mechanics in all eight locales; 23 focused practice/i18n/game tests and production build passed after this copy change. Rollback source `6740e16`.

Release evidence: [acceptance JSON](evidence/2026-10-11-focus-games/deployment-acceptance.json), [Render Live](evidence/2026-10-11-focus-games/render-live.png), [DEV hub](evidence/2026-10-11-focus-games/dev-live-hub.png), [game entry points](evidence/2026-10-11-focus-games/dev-game-entry-points.png). The DEV service retains its pre-existing tracked branch and disabled automatic deployment setting; exact-commit manual deployment was used.

## DEV entry regression and correction (2026-10-11)

Owner acceptance found the first deployment did not start games. The earlier acceptance checked the hub and published assets only; it did not establish real session entry. A fresh authenticated DEV reproduction of flashcards returned the settings-unavailable alert before session creation. The capability endpoint lists only profile languages, while the hub language selector also includes library languages. The game incorrectly interpreted an absent language entry as zero skills.

Web fix `5d9d3fe5fe183f459b58400d7f36856a9ee70f81` uses shared skill resolution in the DEV hub and engine. Existing language capability entries, including empty lists, remain authoritative. For a missing entry the engine fetches actual profile preferences and uses the same existing defaults as the server only when preferences are absent. No preference is written or enabled automatically. Listening entry now consistently requires listening, spelling and configured speech. All five approved modes have direct hub cards; three unfinished placeholder cards were replaced with matching/pronunciation, leaving seven available game choices including writing and mixed practice.

Local verification: full `npm run check` passed typecheck, lint, 284 unit tests / 50 files, production build and 20 gateway/security tests. Twelve new regressions cover all six entry flows with missing language metadata, disabled preferences and all five hub destinations. Original CSS minification and bundle-size warnings remain non-fatal. Before live learning acceptance the actual DEV Backend environment was inspected: isolated DEV host, database `gotit_dev`, runtime role `gotit_runtime`; Backend source `76cee7df1a336362fd5a638eec936550c09f1192` was Live. No database credential/configuration was changed. Corrective Web deployment `dep-db5qn1jl550s73b31fo0` / source `5d9d3fe` is Live. Real authenticated DEV acceptance opened flashcards (including reveal), matching, listening and pronunciation. Matching accepted both server-graded pairs, displayed its transition and closed into the real session-end gift flow. One playback control was invoked without a visible error; microphone/voice assessment was not exercised.

### Manual drag distractor correction

Live acceptance additionally found that direct drag failed with `INSUFFICIENT_DISTRACTORS`. The client correctly issues one visible recall question with an explicit target ID. Backend used that target-only list as its complete manual choice pool. Backend fix `22ac2cbba694d7dd3da6bd4bdb6c69f071023426`, based on the actual deployed `76cee7d`, obtains distractors from the selected session item pool for manual multiple-choice recall. It retains owner, active-item, semantic/language-pair and scope filtering, preserves the requested question ID and leaves other smart-review behavior unchanged. A one-item session still fails explicitly rather than taking unrelated words outside its selection. No API shape, scoring rule, database migration, environment variable or credential changes.

Backend verification after installing its exact lockfile: 257 fast tests, 33 real disposable-PostgreSQL practice integration tests, typecheck, build and focused formatting passed. The initial shared dependency junction used an older `proxy-addr` and failed its security regression; exact-lockfile `npm ci` resolved it without a source/lock change. The new integration case initially changed shared fixture counts; it was isolated at the end with fresh items, and the full file then passed. Corrective Backend deployment `dep-db5qtc67bikc73doig5g` is Live at exact source `22ac2cb` (2026-10-11 18:44:27 Asia/Jerusalem); readiness returns 200. The failed direct drag request was retried with the same tab creation intent and now issues real choices from its two-word session. An assisted answer returned a server receipt, the next question issued successfully, and the unassisted second answer returned a correct receipt. The two-question drag round reached its transition and was closed. Browser error/warning log count remained zero. Both remote production main branches retain their previous commits. No production deployment occurred.

Corrective live evidence: [acceptance](evidence/2026-10-11-focus-games/availability-fix-acceptance.json), [before](evidence/2026-10-11-focus-games/dev-availability-before.png), [flashcards](evidence/2026-10-11-focus-games/dev-flashcards-live.png), [matching](evidence/2026-10-11-focus-games/dev-matching-live.png), [matching end](evidence/2026-10-11-focus-games/dev-matching-end-live.png), [listening](evidence/2026-10-11-focus-games/dev-listening-live.png), [pronunciation](evidence/2026-10-11-focus-games/dev-pronunciation-live.png), [drag](evidence/2026-10-11-focus-games/dev-drag-live.png), [Backend Live](evidence/2026-10-11-focus-games/render-drag-backend-live.png). Rollback uses Web `67b6ea2` and Backend `76cee7d`; no migration rollback is needed.

## Owner game-design corrections — 2026-10-11 (local, unreleased)

FR-FOCUS-DEV-006 / SCR-04 / UC-05 / P08: the mid-game exit uses the original mint mascot band, centered “לצאת באמצע?”, actual stage/card position, primary continuation and secondary underlined exit link. Eight localized catalogs preserve tab-scoped progress copy. Flashcards connect the original 380ms outgoing rating/stamp, 420ms incoming deck and previous-card motion to actual receipts, with reduced-motion bypass and visible error/retry recovery. The referenced video was unavailable; the original exported source was used.

Matching renders a dashed selection/drag/pending connection immediately, using measured endpoints in RTL/LTR, and replaces it with authoritative receipt feedback without an added client timeout. The deployed API's round-trip latency is unchanged; no provisional correctness, XP or learning result is fabricated. Touch cancellation and locked pairs preserve their current semantics. Narrow coach/help content wraps within 320px.

Session completion retains the final game as an inert background, opens mascot/gift/summary in a bounded scrollable modal and keeps its close control available while scrolling. Shared modal portals explicitly inherit the UI locale's direction. Completion/resume/checkpoint APIs, scoring, XP and existing DEV gates are unchanged. Backend/Core/Chrome and migrations are unchanged.

Verification in `gotIt-front-games-dev`, branch `feat/practice-games-dev-20261011`, working tree based on `5d9d3fe`: `npm run check` passed typecheck, warning-free lint, 287 unit tests / 50 files, build and 20 gateway/security tests. Final motion/RTL and narrow CSS adjustments additionally passed focused checks, formatting, lint/build and browser fixture inspection. Chrome verified tap/drag, correct/wrong feedback, keyboard/focus return, exit/cancel, gift/skip/summary, 320/390px RTL and English LTR; final cold-load console had zero errors/warnings. Existing original CSS minification and bundle-size warnings remain non-fatal.

Evidence and detailed behavior: [Web correction notes](../../gotIt-front-games-dev/docs/focus-games-dev/README.md#owner-visual-corrections--2026-10-11-local-working-tree), [visual QA](../../gotIt-front-games-dev/design-qa.md), [captures](../../gotIt-front-games-dev/docs/focus-games-dev/corrections-20261011/). No live learning/database/provider write, microphone call, publication or deployment was performed for this correction. DEV release and real network/provider acceptance remain pending. Earlier release evidence above remains historical evidence for its exact sources.

## Owner corrections DEV deployment — 2026-10-11

Following the owner's publication request, Web correction commit `b942ff40c0c4c1dfd5e64cfbb063f4c0a159e3f6` was rebased onto the latest DEV source `ccfd2aa` (preserving both intervening dashboard fixes) and fast-forward pushed to remote `dev`. The combined source passed full `npm run check`: typecheck, lint, 289 unit tests / 50 files, production build and 20 gateway/security tests. Exact-commit manual Render deployment `dep-db5s9vnlk1mc73b2mkdg` reached **Deploy succeeded | Live** at 20:20:02 Asia/Jerusalem. The service's tracked branch and disabled automatic deployment were retained. Rollback source is `ccfd2aa`.

Published `/ready`, `/learn`, entry JS and both focus chunks return 200. Focus CSS is byte-identical to the verified local build; deployed JS contains the corrected exit/completion modals and matching preview. Authenticated DEV acceptance created one bounded ten-card flashcard session against the previously verified isolated DEV backend, opened/cancelled the new exit dialog, revealed/rated all cards and advanced through real receipts, closed the session, and verified gift/summary as a dialog over the retained inert game. The summary close returned to the hub. Browser console error/warning count was zero. This acceptance did not exercise real matching gestures, microphone or paid assessment; matching gestures/results were verified by the earlier local fixture checks. Backend and database configuration were unchanged. Remote Web production `main` remains `778b3be97cd40b13283bcd446ff0697901945120`; production was not deployed.

Current evidence: [acceptance](evidence/2026-10-11-focus-games/corrections-deploy-acceptance.json), [Render Live](evidence/2026-10-11-focus-games/corrections-render-live.png), [exit dialog](evidence/2026-10-11-focus-games/corrections-live-exit.png), [end gift](evidence/2026-10-11-focus-games/corrections-live-end-gift.png), [end summary](evidence/2026-10-11-focus-games/corrections-live-end-summary.png). This deployment supersedes the local-only release status above.

## Primary button text correction — 2026-10-11

SCR-04 / FR-FOCUS-DEV-004: Continue and Finish session use white text (#fff) on the green primary button, as requested by the owner. The imported per-game button resets had higher specificity than the shared primary style. Web correction `586db24` changes the selector to `.fg button.fg-primary`; release source `8f1cbd38f8c641d3d41307dc18a121a9d166cdf9` includes the documentation cleanup and retains all changes from DEV `b942ff4`.

Production build and all 21 focused game tests passed. Local Chrome confirmed computed rgb(255, 255, 255) for both Hebrew labels. [Continue capture](evidence/2026-10-11-focus-games/button-continue-white-local.png), [Finish capture](evidence/2026-10-11-focus-games/button-finish-white-local.png). This cosmetic correction changes no API, scoring, migration or configuration. Full application/backend/provider suites were not repeated for the selector change. Existing user-owned specification changes are preserved.

DEV exact-source deployment [dep-db5ub17lk1mc73b8vpkg](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-db5ub17lk1mc73b8vpkg) reached Deploy succeeded | Live (started 2026-10-11 22:37:40 Asia/Jerusalem, 57.2s). Authenticated DEV acceptance used a bounded two-card flashcard session: before reload the Finish label was rgb(36, 48, 44); after the deployment and checkpoint-preserving reload it was rgb(255, 255, 255) on rgb(29, 106, 82). The session closed successfully; the retained game's Continue label also computed white. `/ready` returned 200. [DEV Finish button](evidence/2026-10-11-focus-games/button-finish-white-dev.png), [Render Live](evidence/2026-10-11-focus-games/button-white-render-live.png). Tracked service branch/Auto-Deploy settings were preserved. Production main and production deployment remain unchanged; rollback source is `b942ff4`.

## Owner plan-versus-DEV alignment — 2026-10-12

FR-FOCUS-DEV-007 / SCR-04 / UC-05 / P08: the owner approved retaining server counts, XP and daily goals while implementing the new-design checklist. Transition is an overlay over the retained inert game, with one active modal; real-receipt feedback/XP and automatic progression replace lower Continue panels. Matching/cloze errors permit fresh-question retries, preserving actual evidence and opaque IDs; matching adds one real owned extra meaning when possible and optional final audio board. Listening guides per letter, persists assistance/errors, reveals on the third error and appends one end-of-queue retry. Silent mode writes from translation. Flashcard ratings/metadata/context and five-stage fullscreen gift/summary are aligned, with real XP/streak, LTR ratio, truthful practice counts and resettable animation. Microphone consent, five-second timer, three tries and 15-minute speech pause retain real assessment and explicit unassessed/no-XP fallback. Conditional metadata and provider output are never manufactured.

Web-only implementation in isolated `gotIt-front-alignment-dev`, branch `fix/practice-alignment-dev-20261011`, based on DEV `8f1cbd3`. No Backend/Core/Chrome, API-shape, database or migration change. Hostname/feature gates retain DEV-only availability. Canonical detailed checklist: [Web alignment](../../gotIt-front-alignment-dev/docs/focus-games-dev/alignment-20261012.md). Full `npm run check` passed 293 tests / 50 files, typecheck/lint/build and 20 gateway/security tests; final shared input/presentation polish gets targeted reruns. Local CSS viewport checks are fixture-only and do not establish live provider acceptance. Release source/deployment and live evidence follow after deployment.

Release source `62597664d6ceddc49736f2bd844ad9e0b9bdfa00` was pushed to Web `dev`; Render exact-source deployment `dep-db605ejbc2fs73abclcg` started 2026-10-12 00:42:18 Asia/Jerusalem. Final focused game suite passed 25 tests, typecheck/lint and build after the complete 293-test gate. Narrow listening: 320?700 RTL page/action fit; LTR action bottom y=690 (704px including trailing padding). Sequence source block structure checked; no PlantUML visual render. Live status is recorded below after completion.

Exact-source [deployment dep-db605ejbc2fs73abclcg](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-db605ejbc2fs73abclcg) reached **Deploy succeeded | Live**, 55.4 seconds. Tracked branch and disabled Auto-Deploy remained unchanged. `/ready`, `/learn`, published focus JS/CSS return 200; focus CSS is byte-identical to the final local build. Production Web main remains `778b3be97cd40b13283bcd446ff0697901945120`.

Authenticated DEV acceptance created a two-item drag session against the previously verified isolated DEV backend (no environment/database changes). Incorrect `get` for `like` was rejected, the same item reissued, the rejected tile stayed disabled, and corrected `like` advanced automatically. The second correct answer advanced into the 820px transition: **1/2 first attempt**, **1 difficult word**, performance-dependent encouragement, autofocus on Summary and no close X. Idempotent close reached gift; three taps opened the fullscreen summary with actual **1/3** server accuracy, **2** practiced words, **0** earned XP (no `+0 XP`), real level/streak, and hardest word `like`. Returned to the practice hub successfully. Browser error/warning logs were empty. [Live transition](evidence/2026-10-12-focus-alignment/dev-transition.png), [Live summary](evidence/2026-10-12-focus-alignment/dev-summary.png).

Physical microphone recording, audible output, provider pronunciation quality and network-latency SLA were not verified. Server metadata/rules remain authoritative. The server has no pronunciation self-rating XP contract; provider failure is explicitly unassessed/skipped. No production deployment, backend change, direct database operation or migration was performed by this alignment release.

Real DEV listening acceptance: two selected words, rejected `z` three times; immediate first/second feedback, third-error reveal of `like`, queue grew **2?3** exactly once. `get` submitted from translation mode and advanced to queued `like`; mode persisted, receipt XP increased by **3**. The queued word was answered and round completed. Final text-only polish changes the empty silent-mode mascot bubble to writing guidance.

Final application source: **`0d572dbe2f1e68ed5514ac2d442811886ed0ef3d`**, [deployment dep-db6087ijnfac73bv0t90](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-db6087ijnfac73bv0t90), **Deploy succeeded | Live**, 54.6s, started 2026-10-12 00:48:14 Asia/Jerusalem. Final 25 game regressions, typecheck/lint/build passed. Readiness and published JS/CSS returned 200, CSS identical to local. Authenticated final DEV check switched a fresh listening card into silent mode and immediately displayed **??? ???? ???**, with translation and native keyboard; [final silent-mode screen](evidence/2026-10-12-focus-alignment/dev-listening-silent-final.png). The preceding completed listening session awarded actual **6 XP**, 2/3 server accuracy and a single difficult item. [Listening summary](evidence/2026-10-12-focus-alignment/dev-listening-summary.png). Local preview servers were stopped; temporary harness/output were excluded from commits. All pre-existing dirty worktrees/specification changes were preserved.

Final fresh two-item listening run answered both cards in silent mode, reached the correct **2/2** first-attempt / zero-review / **?? ?????!** transition, and closed the session. This complements the preceding deliberately incorrect 1/2 transition and queue acceptance.


## Session-end reference video and cloze audio ? 2026-10-12

FR-FOCUS-DEV-008 / SCR-04 / UC-05 / P08. Owner reference: `WhatsApp Video 2026-10-12 at 01.06.22.mp4`, 474?850, 16.79 seconds, showing the specification animation. Scope remains the new DEV design only.

Words now fly to a normalized mouth anchor inside Mohi's original sprite, inheriting its scale and chewing movement. The mouth stays open during each flight; receipt-independent decorative chewing follows each 500ms arrival, then the original jump pose plays. Cinematic stage sizing and mascot sizing share the same responsive geometry.

Gift taps leave cumulative visible fractures (first/second tap), then open on the third. Coins burst from the gift into the measured center of the actual header XP icon. The common root coordinate system and ResizeObserver handle viewport, RTL/LTR, wrapped headers and counter-width changes. Displayed XP counts follow the coin arrivals and terminate at the real close receipt total. Original sunglasses/crown assets drop after the burst and remain proportional to the mascot in the summary. Existing server-derived perfect/bonus conditions, XP/streak rules and reduced-motion/skip/replay behavior remain intact.

Drag/cloze automatically speaking its source word before a choice was the answer leak. Auto-play is now limited to flashcards/listening/pronunciation; the hook also blocks both cloze word and sentence playback without a committed successful receipt for the active exercise. Wrong receipts and reissued exercises leave playback disabled. A solved sentence remains available and is spoken as feedback.

Local evidence: full `npm run check` passed 295 tests / 50 files and 20 gateway/security tests. Final geometry/count polish passed typecheck, zero-warning lint, 27 focused tests and build. Regression tests spy on actual Audio.play and sentence speech before answering and after a wrong retry, and cover each gift fracture, coin burst, original sunglasses and authoritative final totals. Chrome fixtures at 1366?700 English LTR and 390?700 Hebrew RTL confirm the mouth anchor, gift state, original accessory fit and coin destination measurements. Fixtures do not establish live speech-provider quality. Existing bundle/dependency annotation warnings remain non-fatal.

No backend/Core/Chrome, API, database, migration or environment change. Release/live acceptance is recorded below when observed. Prior user-owned dirty specification edits are preserved.


DEV release: application source **`7c874748408cac8254e8771b378bf45f6f57fc39`**, pushed to Web `dev`. [Render deployment `dep-db60s6p42hec73agf4f0`](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-db60s6p42hec73agf4f0) reached **Deploy succeeded | Live**, duration **56.1s**, started **2026-10-12 01:30:51 Asia/Jerusalem**. Tracked branch and disabled Auto-Deploy settings were preserved. DEV readiness and HTML returned 200. Remote Web main remains `778b3be97cd40b13283bcd446ff0697901945120`.

Local evidence: [RTL gift fractures](evidence/2026-10-12-focus-animation/gift-mobile.png), [RTL sunglasses](evidence/2026-10-12-focus-animation/glasses-mobile.png), [LTR sunglasses](evidence/2026-10-12-focus-animation/glasses-local.png), [RTL coin geometry](evidence/2026-10-12-focus-animation/mobile-coin-geometry.json). Measured mobile coin endpoint and actual XP-icon center were both (120.796875, 37), endpoint error (0, 0) CSS pixels.


Authenticated live DEV acceptance created a fresh two-item drag session through the normal library/game picker (`39b1c4b9-86f1-4168-b234-01c4da947173`). Playback stayed disabled before answering and after a rejected choice/reissued question; a successful answer advanced to the next muted question. The round closed into the corrected animation. Both word endpoints were anchored at the sprite mouth with zero end offset. Gift taps left the two fractures and the third opened it. Live coin endpoint and actual XP center were both **(531.296875, 37)** with **(0, 0)** CSS-pixel error. Summary used actual **1 XP**, **1/3** server accuracy, two practiced words and real level/streak. Browser warning/error logs were empty. The session had no close bonus, so sunglasses were verified using the isolated fixture branch rather than fabricated in live DEV.

[Live gift fractures](evidence/2026-10-12-focus-animation/dev-gift-cracked.png), [live word animation](evidence/2026-10-12-focus-animation/dev-words.png), [live retry audio disabled](evidence/2026-10-12-focus-animation/dev-cloze-retry-muted.png), [live coin measurement](evidence/2026-10-12-focus-animation/dev-coin-geometry.json), [live summary](evidence/2026-10-12-focus-animation/dev-summary.png), [release record](evidence/2026-10-12-focus-animation/release.json). Published focus CSS is byte-identical to the local build. Physical audible output, provider quality and real-device Safari were not exercised. No production deployment or direct DB operation. Local fixture server stopped; temporary harness/output excluded from the source commit. The completed live summary remains open for owner replay.


## Central reward coin destination clarification - 2026-10-12

Owner's annotated screenshot corrects FR-FOCUS-DEV-008: coins must flow into the large central XP icon above Mohi (`.xpbig img`), replacing the previously interpreted header XP destination. The measurement ref now belongs to that central icon. Layout/counter resizing and completion of its scale-in entrance refresh its settled endpoint. Receipt totals, gift/accessory timing and other animation behavior are unchanged. The patch is based on current DEV source `8163860f7ebe9d293377a43f2358e15243b4d503`, preserving the newer My Words releases. Local typecheck, zero-warning lint, 27 focus regressions and build passed; merged DEV base also passed typecheck/lint/build. Live release evidence follows when observed.


Clarification release source **`dc48505e2f3eeec2967bee10fac0de37971203c4`** is Live in [DEV deployment `dep-db6819flot8c7397est0`](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-db6819flot8c7397est0), started **2026-10-12 09:39:33 Asia/Jerusalem**, duration **51.3s**, **Deploy succeeded | Live**. Source includes both newer My Words commits. DEV readiness and published focus bundle return 200; production Web main stays `778b3be97cd40b13283bcd446ff0697901945120`. Render tracked branch/Auto-Deploy settings are unchanged.


Final entrance polish: the first live measurement exposed a small destination shift while the reward pill scaled in. The central pill now fades in without changing geometry; the animation-end measurement workaround was removed. Responsive/counter-width observation remains. Final source `85351ec78823e34afef69a8e8bf3df7c1aa88917` passed zero-warning lint and production build/typecheck after this CSS polish. This supersedes the scale-in description above; actual receipt totals and other animation phases are unchanged.


Final source **`85351ec78823e34afef69a8e8bf3df7c1aa88917`** reached **Deploy succeeded | Live** in [DEV deployment `dep-db684g942hec73b959mg`](https://dashboard.render.com/web/srv-dar6dng473hc73a0ns1g/deploys/dep-db684g942hec73b959mg), started **2026-10-12 09:46:25 Asia/Jerusalem**, duration **51.4s**. Readiness returned 200; published focus CSS is byte-identical to the final build and includes the stable reward entrance. Live acceptance reloaded the completed two-item flashcard session `ed02b9a0-7747-4aca-b937-a96c78083023` and replayed the gift animation without creating another learning receipt. The coin path endpoint and central reward icon center both measured **(968.78125, 94)**, **(0, 0)** CSS-pixel error during the actual flight. [Live coins flowing into central XP](evidence/2026-10-12-focus-animation/dev-central-xp.png), [geometry](evidence/2026-10-12-focus-animation/dev-central-xp-geometry.json). Actual XP stayed 10. No production/backend/configuration changes.
