# solfège - Design Documentation

Version 0.5 | 4 December 2026 | Iteration 5 update

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Logical design baseline for the Android/Kotlin + Django plan. No code existed yet. |
| 0.2 | 2026-10-26 | Rewritten from the implemented code: iPad (SwiftUI) client, Django REST + PostgreSQL + grading worker, OpenRouter integration, class and ER diagrams, state machines, API v0.6.0, notation feedback, engraved correct scores, instrument voices. |
| 0.3 | 2026-11-06 | Iteration 3 update. Renamed to solfège. Added accounts (login, sign-up, deletion, rate limits, token rules), Practice/Exam modes with self-assessment, Exam recommendation, Feature v1 score analysis, Memory run and Rhythm puzzle, the classical library, content versions with multiple keys and meters, and gunicorn. API contract v0.13.0. Updated architecture, class, ER, state and sequence diagrams. |
| 0.4 | 2026-11-20 | Iteration 4 update. Practice question bank (1,974 questions, 6,056 immutable versions) with difficulty score `practice-difficulty-2` and nine levels; frozen Practice/Exam pools; Exam rating `exam-rating-1` with three choices (new models `ExamRatingState`, `ExamRatingChange`, migration 0007); grading version `ai-melodic-v3` (no `needs_review`, note indices on the reference score), error marks on the correct score, short coaching from earlier Exams and an optional beta survey on AI feedback (`AIFeedbackRating`, migrations 0008-0009); online content delivery with a bounded client cache and a slim device bundle (API v0.14.0); v5/v6 answer sheets; Daily Training, Drill staircase and Echo Dragon on the client; redesigned playback controls (pause from position, segment jump in Practice) and Practice review playback. Updated architecture, class, ER, state and sequence diagrams. |
| 0.5 | 2026-12-04 | Iteration 5 update, written against the first TestFlight build. Deployment on team server A behind nginx with public policy pages. First-Exam **level test** (migration 0010). Learning goal removed (0011, API v0.15.0). Beta consents: age confirmation, per-account AI sharing consent with a receipt frozen on each job (0012), service consents for terms, privacy and optional telemetry (0014), support messages (0013), server-side monthly history `me/activity/` (API v0.16.0). Explicit Exam result acknowledgement, `exam/progress/` and Practice discard (0014). **Single AI call** for recognition, grading, error locations and coaching (`ai-melodic-v4`). Telemetry: Firebase Analytics/Crashlytics/Performance only after consent, `client_stats` on submissions and Memory run/Echo Dragon plays, report and alert commands, AI grading kill switch (0015, API v0.17.0). Client: fixed stage course `drill-stage-sets-v3` installed in the app, Daily minigame pool and streak, audio lifecycle rules and a separate menu-key sound engine, faster start-up, finger writing toggle. New section 4 (design patterns). |

This document is for the development team. It reflects the **TestFlight build 0.1.0 (1)**, archived on 2026-12-03 from branch `testflight` at commit `fed02e5c`. That branch is `main` (`31aa17c`, after PRs #23-#32) plus the commits of the open PR #34 (`fix/telemetry-and-misc`, head `1949db5`) and `fed02e5c` (source attribution clean-up). The archive also contained these changes that are **not committed yet**: the "손가락으로 쓰기" toggle (`DrawingController.fingerDrawing`, stored in `sori.fingerDrawing`), the privacy policy v2 URL in `service-information.json` and the AI consent sheet, new `PrivacyInfo.xcprivacy` entries (customer support, crash, performance, diagnostics and device ID data), `LSRequiresIPhoneOS`, `-allowProvisioningUpdates` in `scripts/archive_testflight.py` and the local sound bank/Firebase file checks in `scripts/check_beta_release.py`. Story IDs (US-xx, NFR-xx) refer to [Requirements & Specifications](Requirements-and-Specifications). Test plans and results are in the [Testing Documentation](Testing-Documentation). The detailed wire contract is [`docs/solfege-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/API-CONTRACT.md) (v0.17.0 on the build branch) with [`openapi.json`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/openapi.json); section 3.5 lists what it still leaves out.

**About the old name.** The product was called SORI until v0.2. Stored data still depends on that name, so these values stay on purpose: the Django app label and `sori_*` tables, the `SORI` device folder, `sori.*` settings keys, the `org.snuhcs.team13.sori.*` Keychain service, score profiles such as `sori-monophonic-v4`, prompt versions such as `sori-exam-feedback-4-refnotes-1`, the `SORI_FULL_DEMO` build setting, and the Compose project and database name `sori`. Changing them would lose drawings, logins or server data.

## 2. System design

### 2.1 System architecture

solfège is a **client-server** system. The iPad app handles everything time-critical and offline-capable: score parsing, audio synthesis, the playback schedule, handwriting, the mini-games and the Daily Training plan. The server owns accounts and consents, content (questions, difficulty, pools and mini-game catalogs), attempts, submitted answers, learning records, the Exam rating and AI grading. A separate worker process calls the external AI service, so HTTP requests never wait on the model. Since Iteration 5 the server runs on the course's **team server A** behind the school's HTTPS proxy and an nginx container, and the app can report crashes, hangs, feature usage and response times to Firebase, but only for accounts that accepted it.

```mermaid
flowchart LR
  subgraph iPad["iPad app (SwiftUI, iPadOS 17+)"]
    V["Views<br/>Auth + consents · Home · Daily · Minigames stairs · Practice<br/>Level test · Exam selection · Exam · Result · History · Settings · Support"]
    M["AppModel (+DailyTraining, +Telemetry)<br/>accounts, consents, attempts, offers, navigation"]
    G["Game models<br/>MelodyRunModel · RhythmPuzzleModel<br/>EchoIntervalStageModel · DrillStairsModel"]
    API["ExamAPI protocol"]
    H["HTTPExamAPI"]
    D["DemoExamAPI<br/>(offline mock, sample pack)"]
    TC["TrainingContentProvider<br/>+ ImmutableContentCache (100 MiB)"]
    IM["InstalledMinigames<br/>(fixed stage course in the app)"]
    P["PianoPlayback · PracticeReviewPlayback<br/>AVAudioEngine + Sampler + Sequencer"]
    K["MenuKeySound<br/>(own small engine)"]
    C["DrawingController<br/>PencilKit canvas + AnswerExporter"]
    S["LocalStore + TokenVault<br/>(files, Keychain)"]
    N["NetworkStatus<br/>(NWPathMonitor)"]
    T["Telemetry + MinigameUploads<br/>(consent-gated)"]
    X["SolfegeCore<br/>MusicXML · MIDI · rules · game logic<br/>Daily planner · rating (demo) · consents"]
    V --> M
    V --> G
    V --> K
    M --> API
    M --> TC
    M --> T
    G --> TC
    G --> IM
    G --> API
    G --> T
    TC --> API
    API --> H
    API --> D
    M --> P
    M --> C
    M --> S
    M --> N
    G --> S
    P --> X
    G --> X
    H --> X
  end
  subgraph Server["Team server A (Docker Compose)"]
    NG["nginx :80<br/>/api/ · /assets/ · /legal/ only"]
    A["Django 5.2 + DRF on gunicorn<br/>api service :8000"]
    W["Grading worker<br/>run_grading_worker<br/>(+ retention purges)"]
    DB[("PostgreSQL 17")]
    F[("answer_data volume<br/>PNG files")]
    CT[["content/<br/>MXL · templates · catalogs · difficulty<br/>question pools · drill catalogs · manifest"]]
    MON["deploy/monitor.sh (cron)<br/>check_alerts"]
    NG --> A
    A --> DB
    A --> F
    A --> CT
    W --> DB
    W --> F
    W --> CT
    MON --> A
  end
  PX["School HTTPS proxy<br/>team13.swpp-2026-a.snu.ac.kr"]
  OR["OpenRouter API<br/>(vision LLM)"]
  FB["Firebase<br/>Analytics · Crashlytics · Performance"]
  WH["Team chat webhook"]
  H -- "HTTPS/JSON REST /api/v1/<br/>Bearer token" --> PX
  PX -- "HTTP" --> NG
  W -- "HTTPS (isolated child process)" --> OR
  T -. "only if telemetry_enabled" .-> FB
  MON -- "alerts" --> WH
```

**Data flow by feature.**

| Feature | Flow |
| --- | --- |
| Account | Sign-up first loads `GET auth/consent-requirements/` (terms, privacy, optional telemetry, each with a version) and posts `auth/signup/` with `age_over_14` and `consents`. Login posts `auth/login/`. The token is stored in the Keychain, or in memory if "stay logged in" is off. After sign-in the app reads `GET me/consents/`; an account without the current required consents gets a full-screen consent sheet (`PUT me/consents/`). |
| Practice | `GET questions/?collection=practice` (200 per page, Practice pool only) loads after the home screen is shown → pick a question → `POST attempts/` with `mode=practice` → prepare assets → write → upload PNG → `submit/` (with `client_stats` if telemetry is allowed) returns a `PracticeAssessment` → the learner marks measures → `PUT self-assessment/`. Leaving explicitly before the self-assessment is completed discards the attempt with `DELETE attempts/{id}/` (queued offline). No AI is involved. |
| Exam | The first Exam of an account runs the **level test** (`exam/level-test/…`). Afterwards `GET exam/recommendations/` returns the stored three-choice offer, or the active or unacknowledged Exam → `POST attempts/` with `mode=exam` → prepare, write, upload → `submit/` requires the AI sharing consent and creates a `GradingJob` with a frozen consent receipt → the worker makes **one** OpenRouter request for recognition, score, error locations and coaching, and applies the rating change in the same transaction → the app polls `result/` → when the completed result is on screen the app posts `result-viewed/`, and only then does the Exam appear in History. |
| Daily Training | Planned on the device for one local day: one Memory run set (4 questions) and one Rhythm puzzle set (up to 5) from a pool that excludes every question of the Minigames stairs, then two Practice questions. A streak counts consecutive fully finished days on the device. |
| Minigames stairs | 30 stages. The stage course `drill-stage-sets-v3.json` (fixed questions per stage) is installed in the app and also served through the content manifest. Memory run stages have 4 questions, Rhythm puzzle stages 5, Echo Dragon stages 10 with three shared hearts. Progress is on the device. |
| Memory run | Stage questions come from the installed pack; Daily sets and other catalogs (`memory-run-v3.json`, `memory-groove-v2.json`, melody XML) come from `content/manifest/` + `content/assets/{sha256}/`. Finished questions are sent to `POST drills/plays/` when telemetry is allowed. |
| Rhythm puzzle | Stage rounds come from the installed pack (`rhythm-puzzle-installed-v1`); Daily rounds from the served catalogs. Finished plays go to `POST drills/rhythm/plays/` (regraded by the server); without telemetry consent the server answers 403 and the app keeps the play on the device only. |
| Echo Dragon | Interval stages (`echo-interval-stages-1`) are generated on the device. Finished stages are sent to `POST drills/plays/` when telemetry is allowed. |
| History and profile | `GET me/activity/?month=` returns the month's completed Practice and acknowledged Exam records, weekly and monthly counts and the rating (Korean time, weeks start on Monday). |
| Support | `POST support/messages/` stores a title and body, with or without login; staff read them in Django admin. |
| Policies | `/legal/privacy/`, `/legal/privacy-v2/` and `/legal/terms/` are public, login-free pages served by Django through nginx; the app also bundles text copies. |

### 2.2 Major components

| Component | Location | Responsibility |
| --- | --- | --- |
| Views | `frontend/IPadApp/IPadApp/Views/`, `ContentView.swift` | SwiftUI screens. `ContentView` picks onboarding, the consent sheet or the main interface and switches on `AppModel.Screen`. New in v0.5: `LevelTestView`, `ServiceConsentViews` (sign-up checklist, re-consent sheet, policy documents), `SupportMessageView`, the AI sharing consent sheet in `AccountViews`, `TutorialOverlay`/`TutorialDemoScreen` (first-run overlays) and the shared `BackNavigationButton`. No business logic. |
| `AppModel` | `Services/AppModel.swift` | Observable state for accounts, connection, questions, the current session, Exam offer, Practice resume slot, self-assessment, navigation and busy/error state. Orchestrates attempts, recovery, polling, asset preparation and foreground/background handling. |
| `AppModel+DailyTraining` | `Services/AppModel+DailyTraining.swift` | Daily plan state (`DailyTrainingState`), stored in `UserDefaults` per server and user; start, complete, advance and exit items; minigame sets and the streak. |
| `AppModel+Telemetry`, `Telemetry`, `HangDetector` | `Services/AppModel+Telemetry.swift`, `Services/Telemetry.swift` | **New.** Screen, exit and game events, Crashlytics, `app_hang` (main thread blocked ≥ 2 s) and Performance traces. Switched on only while the signed-in account's `telemetry_enabled` is true; Info.plist starts every Firebase collector off. |
| `ClientStats`, `ActiveStopwatch` | `Core/TelemetrySupport.swift` | **New.** Per-attempt counts (pauses, skipped waits, tutorial, background, active writing time, strokes added/removed) sent once with `submit/`. No handwriting, coordinates or text. |
| `MinigameUploads` | `Services/MinigameUploads.swift` | **New.** Per-account outbox (`minigame-outbox-v1.json`) for Memory run and Echo Dragon plays; sent in order to `drills/plays/`, dropped when the account declines telemetry. |
| `LevelTestState`, `LevelTestPhase` | `Core/LevelTest.swift` | **New.** Server-owned level test progress and the screen it maps to; `not_applicable` for the demo and older servers. |
| `SignupConsentState`, `ConsentRequirements`, `AccountConsents` | `Core/SignupConsent.swift` | **New.** Sign-up checklist (age + server items, nothing pre-checked) and the account's current choices. |
| `ServiceInformation` | `Services/ServiceInformation.swift` | **New.** Operator, contact, effective date and policy URLs from `service-information.json` (kept equal to the server copy). |
| `ExamAPI` + `HTTPExamAPI` | `Core/ExamAPI.swift` | Typed REST client: JSON (snake_case), Idempotency-Key, retry with `Retry-After`, no redirects, size limits, content manifest validation. Response bodies are read off the main actor (`collect`), and the Practice list uses 200 questions per page. A protocol extension gives every newer endpoint a default (`unsupported` or `not_applicable`) so older servers and the demo keep working. |
| `AuthenticationState`, `SignupRules` | `Core/AuthenticationState.swift` | A generation guard for each authentication operation, plus pure validation rules for sign-up fields. |
| `DemoExamAPI` | `Services/DemoExamAPI.swift` | Same protocol with a persistent local mock: bundled full bank (simulator/test builds) or the small sample pack (device builds), a local rating ledger, pools and the server's 409 rules. Exam results are always marked as examples. |
| `TrainingContentProvider`, `ImmutableContentCache`, `DemoContent` | `Services/TrainingContentProvider.swift`, `Core/ContentDelivery.swift` | Mini-game content through the server manifest, hash-checked, cached in a bounded LRU cache; demo content selection. |
| `InstalledMinigames` | `Services/InstalledMinigames.swift` | **New.** Reads the fixed Minigames course installed in the app (`installed-minigames-v1.json` index; every file checked by size and SHA-256). |
| `MusicXMLParser`, `MXLContainer`, `MIDIFile` | `Core/MusicScore.swift` | Safe in-memory MXL unzip, restricted MusicXML parser (`sori-parser-7`), segment slicing, MIDI generation. |
| `PianoPlayback` / `PianoAudioGraph` / `PianoSequenceTransport` | `Services/ScorePlaybackEngine.swift`, `PianoAudioGraph.swift`, `PianoSequenceTransport.swift` | Runs the playback plan: pause and resume from the same position, segment jump, skip to the next segment; persists a cursor; recovers from audio interruptions. `PianoSequenceTransport` keeps one sequence per prepared graph and edits stopped tracks instead of rebuilding (section 3.8). |
| `MenuKeySound` | `Services/MenuKeySound.swift` | **New.** Sounds of the four home keys (F4-B4) and the stair keys in the selected voice, from buffers rendered once; its own engine, never shared with question, review or game audio. Can be turned off in Settings. |
| `PracticeReviewPlayback`, `PracticeReview*` | `Services/PracticeReviewPlayback.swift`, `Core/PracticeReview.swift` | Measure and range playback on the Practice result screen. |
| `DrawingController`, `AnswerExporter` | `Services/AnswerCanvas.swift` | PencilKit canvas (Pencil only unless "손가락으로 쓰기" is on; the choice is kept per iPad in `sori.fingerDrawing`, uncommitted in the build), tools, undo/redo availability, freeze, PNG export (2660 × 1692), template validation. |
| `MelodyRunModel`, `MemoryRunSession`, `MemoryRunStore` | `Services/`, `Core/` | Memory run state, set planning with recency, audio and device records. |
| `RhythmPuzzleModel`, `RhythmPuzzle`, `RhythmEngraving`, `RhythmPuzzleStore` | `Services/`, `Core/` | Rhythm puzzle state, placement and grading logic, MuseScore-derived glyphs, device journal and server sync. |
| `EchoIntervalStageModel`, `EchoIntervalStage`, `EchoDragonAudio` | `Services/`, `Core/EchoIntervalStage.swift` | Echo Dragon interval stages (10 questions, 3 shared hearts). The older 72-level `EchoDragonModel` remains in the code but is not reachable. |
| `DrillStairsModel`, `DrillStairsStore`, `DrillStageSession`, `DrillStageCourse`, `DrillStairs` | `Services/DrillStairsModel.swift`, `Services/DrillStageSession.swift`, `Core/DrillStageSets.swift`, `Core/DrillStairs.swift` | The 30-stage staircase: layout, stage-to-game mapping, the validated fixed question course and progress. |
| `DailyPlanner`, `DailyMinigamePool`, `DailyStreak` | `Core/DailyTraining.swift`, `Core/DrillStageSets.swift` | Pure, seeded daily plan; minigame pool without stair questions; streak of finished days (last 400 days). |
| `MiniTutorialSession`, `TutorialProgress` | `Services/`, `Core/` | **New.** First-run overlay tutorials per account for the three minigames and the writing screen; demo input never changes real answers, lives or progress. |
| `QuestionFilter`, `PracticeLevel`, `PracticeQuestionList`, `LearningMode` | `Core/` | Nine levels, grouped key selection, meter filter, sorting, completed toggle, paging. |
| `ExamRatingModel` and related types | `Core/ExamRating.swift` | Exam offer and rating types. The rating formula here is a copy used only by the demo; the server is authoritative. |
| `StaffSignatureLayout`, `MemoryPhraseLayout` | `Core/` | Engraving of the clef, key and meter on intro screens; whole-phrase layout for Memory run. |
| `InstrumentVoice` + `instruments.json` | `Core/InstrumentVoice.swift`, `Resources/` | The four selectable voices; the choice is stored in `UserDefaults`. |
| `LocalStore`, `TokenVault` | `Services/LocalStore.swift` | Per-server, per-user folders for session JSON, drawing, frozen PNG and attempt assets; Exam offer, Practice resume slot and `pending-discards.json` (Practice discards not yet confirmed by the server). Token in the Keychain. |
| `ExamResultView`, `FeedbackRatingView`, `ExamFeedback`, `FeedbackRating` | `Views/`, `Core/` | Exam result with error marks on the correct score, measure playback, score and rating card, short coaching text and the optional beta survey. |
| `NetworkStatus` | `Services/NetworkStatus.swift` | Reachability, because `connected` only means that a login succeeded. |
| `solfege` Django app | `backend/solfege/` | Models, views, auth, consents, error envelope, idempotency, playback policy, grading, difficulty, pools, rating, level test, content delivery, features, drills, telemetry records, support, retention, management commands. |
| Grading worker | `solfege/management/commands/run_grading_worker.py` | Long-running loop that claims queued jobs and executes them; periodically purges stale login throttles, support messages older than 90 days and expired beta accounts. |
| Deployment | `compose.prod.yaml`, `deploy/` | **New.** nginx in front of the API on team server A (`deploy/nginx/sori.conf`), production `.env` template, `backup.sh`, `monitor.sh` (cron alerts to a team webhook) and the operations guide `deploy/README.md`. |
| Content | `backend/content/` | Catalogs, `practice-bank-catalog.json`, versioned MXL per question, staff templates, `sheet-revisions*.json`, `practice-difficulty.json`, `question-pools.json`, `client-content-manifest.json`, `drills/`, `playback-settings.json`, original source XML, `engraving/`. |
| Tooling | `scripts/` | Question import and bank building, difficulty, pools, sheet revisions (`sheet-v5/` renderer), content delivery and bundle policy, reference-image rendering, game data builds, sound-bank downloads, IPA packaging, content checks, `archive_testflight.py` (signed Release archive and export, no upload) and `check_beta_release.py` (policy copies, privacy manifest, bundle contents). |

### 2.3 Architectural decisions and rationale

| Decision | Alternatives considered | Rationale |
| --- | --- | --- |
| **Native iPad (SwiftUI + PencilKit).** | Android tablet + stylus; web app. | PencilKit gives low-latency ink and an exportable drawing model. Handwriting is the core interaction (US-12). |
| **Client-server with grading on the server.** | On-device recognition; calling the AI directly from the app. | The AI key must never be on the device (NFR-07). Server-side jobs survive app closure (NFR-05) and give one place to log prompts, models and costs. |
| **REST + polling** for results. | WebSocket or server-sent events. | The result is a single state change after a long wait. Polling every 2 s is simple, works through LAN/NAT, and lets the learner leave and come back. The server sends `poll_after_ms`, so the interval can change without an app update. |
| **Database-backed job queue + separate worker process.** | Celery/Redis; running the call inside the HTTP request. | PostgreSQL is already required. `SELECT … FOR UPDATE SKIP LOCKED` plus a lease gives safe claiming and crash recovery without another service. |
| **AI call in an isolated child process** (`python -m solfege.provider`). | Calling `urllib` in the worker thread. | A hard OS-level timeout (240 s) can kill a hung request. The API key is passed over stdin, never in arguments or logs. |
| **PostgreSQL**, not SQLite. | SQLite for simplicity. | Idempotency needs advisory locks, job claiming needs `SKIP LOCKED`, and case-insensitive username uniqueness relies on database rules. Migrations use PostgreSQL-specific SQL. |
| **Audio synthesized on the device from MusicXML.** | Streaming recorded audio per segment. | One small score file covers every segment and tempo. Playback starts without buffering and segment boundaries are exact (NFR-02). |
| **Answer = PNG image of the handwriting.** | Structured note entry producing MusicXML. | Matches the paper exam and removes a complex editor. The AI returns `recognized_musicxml`, so structured comparison stays possible. |
| **Two grading paths: self-assessment in Practice, AI in Exam.** | AI for everything. | Practice gives immediate review with no AI cost. Self-reported marks and AI results have different reliability, so they are stored in separate records and never merged. |
| **Rating-based three-choice Exam offer on the server** (`exam/recommendations/`). | Random question; learner picks any question; rating on the device. | The learner keeps some control (challenge, matched, easy) while the server keeps the pool hidden and the rating tamper-proof. The offer is persisted, so leaving and returning cannot be used to reroll questions. |
| **Frozen Practice/Exam split by score families.** | One shared pool; splitting at random. | Exam questions must be unseen. Exact transpositions are kept in the same pool so that a Practice question cannot reveal an Exam question. Stratifying by difficulty gives both pools every level. Membership never moves, so later content cannot leak Exam questions into Practice. |
| **Rating applied in the grading transaction.** | A separate job or client call after the result. | Exactly one rating change per graded Exam, even with retries, worker crashes or repeated result polling (NFR-05). |
| **Versioned difficulty score with fixed level cutoffs.** | Hand-assigned levels; levels from the source collection. | One number orders 1,937 questions from four sources. The version and cutoffs are pinned in `practice-difficulty.json` and checked against the code, and attempts keep the difficulty they were rated with. |
| **Drills graded exactly, without AI.** | Reusing the AI grader. | Rhythm, pitch and interval answers are structured, so exact grading is instant, free and repeatable. The server regrades Rhythm puzzle plays instead of trusting the client. |
| **Online content for device builds, bounded cache, small bundled sample.** | Bundling the full bank in the app. | The bank (1,974 questions, about 8,000 resource files) made the installation package large and required an app update for every content change. Content is versioned and hash-verified, so the cache can be shared and evicted safely (NFR-14). Simulator/test builds keep the full bank so that tests run offline. |
| **Daily Training planned on the device.** | A server-side daily plan. | The plan only needs the question list, the learner's history and the served minigame catalogs, which the app already has; a seeded plan is stable for the day without a new API. The cost is that the plan and the streak are not shared between devices. |
| **Daily minigames never reuse stair questions.** | Reusing the stage questions. | The stairs are a fixed course the learner can replay; using the same questions in Daily Training would let one memorized answer serve twice. The pool is derived from the same hash-checked `drill-stage-sets-v3.json`, so no new content is published, and a missing pool stops the set instead of falling back to stair questions. |
| **Username and password; no email.** | Email sign-up; third-party login. | No email service is needed and less personal data is collected. The cost is that passwords cannot be recovered, so the app warns about it during sign-up. |
| **Reuse DRF tokens: one token per user, no expiry.** | Per-device sessions, refresh tokens. | Simple for the current deployment-test scope. The cost is that logging out on one device logs out every device. |
| **Immutable question versions, published as new versions.** | Editing questions in place. | A new staff layout (v5, v6) or tempo can ship as a new version while earlier attempts keep their exact snapshot. |
| **Pre-rendered correct-score images** (MuseScore Studio 4.6.3), linked by the main MXL's SHA-256. | Rendering on the device or per request. | Engraving quality the app's renderer cannot match. Rendering stays out of the request and AI path. |
| **Third-party sounds:** YDP Grand Piano and GeneralUser GS. | The team's synthesized piano; commercial samples. | More realistic timbre under licences that allow bundling. Files are downloaded at build time from pinned sources and hash-checked, so Git stays small. |
| **Notation rules as versioned prompt text** stored with each job. | Hard-coded rules; no notation feedback. | Musicians can review the rules, and they version independently. Notation advice is separate from the score. |
| **Docker Compose deployment** (db, api, worker) with gunicorn; **nginx** on team server A for production. | Manual installation; Django `runserver`; exposing gunicorn directly. | The same environment runs on team machines and on the server. `boot.py` runs migrations, seeds the questions and starts gunicorn. In production `compose.prod.yaml` adds nginx, which forwards only `/api/`, `/assets/` and the three `/legal/` pages and answers 404 for everything else, including `/admin/` (reachable only through an SSH tunnel). The school proxy terminates HTTPS and cuts requests after 120 s, which is harmless because grading never runs inside a request. |
| **One AI request per grading job** (`ai-melodic-v4`, prompt `exam-single-v4-coach-b3-1`). | Separate grading and coaching requests (v3). | One request halves the paid calls and the waiting time and keeps recognition, error locations and the short coaching on the same reading of the image. A coaching part that fails validation is replaced by a short fallback; only an invalid score fails the job. |
| **Explicit Exam result acknowledgement** (`result-viewed/`). | Treating the first completed poll as "seen". | Polling and background loads happen without the learner looking. An Exam stays "in progress" until its result has actually been on screen, so the learner is always brought back to an unseen result before a new offer, and History shows only seen results. The rating is still applied once, at grading time. |
| **Explicit Practice discard** (`DELETE attempts/{id}/`). | Keeping every unfinished Practice; a resume list. | Beta feedback asked that leaving a Practice means leaving it. Only an explicit exit confirms the discard; backgrounding or a crash reopens the Practice on the next launch. Offline discards are queued so a deleted attempt is never reopened. Exams and completed Practice cannot be discarded. |
| **Per-account consents with versioned receipts.** | A single consent flag; consent implied by login. | Required terms/privacy, optional telemetry and AI answer sharing are separate decisions with separate versions. Every choice, including a refusal, is a new `AccountConsent` row; each grading job freezes the AI consent it was created under, and the worker checks it again before sending anything (`AI_ENFORCE_CONSENT`). |
| **Telemetry off by default, switched by the account.** | Firebase default collection; a device-level switch. | The privacy policy and Apple's rules require opt-in. Info.plist starts Analytics, Crashlytics and Performance off; `Telemetry.allowed` follows the signed-in account's `telemetry_enabled`, nothing is queued while it is off, and reports carry no account IDs, answers or free text. The same flag gates `client_stats` and minigame play uploads on the server. |
| **AI grading kill switch** (`AI_GRADING_ENABLED`). | Stopping the worker; taking the server down. | Lets the team stop paid or failing AI calls in one setting while Practice, mini-games and Daily Training keep working. New Exams get 409 `EXAM_PAUSED` before the learner starts writing; submitted answers wait in `queued` instead of failing. |
| **Fixed Minigames course installed in the app.** | Fetching stage questions online only. | The stairs are small (about 1.04 MiB: 40 Memory excerpts from 29 source XMLs, 50 Rhythm rounds and 106 notation tiles) and are the first thing a new learner plays, so they work offline and start without a download. Practice, Exam and Daily Training keep their server paths (`AGENTS.md`). |

### 2.4 External libraries and services

New in v0.5: the Firebase iOS SDK, nginx and the single-call prompt.

| Side | Library / service | Version | Use |
| --- | --- | --- | --- |
| Server | Django | 5.2.18 | Web framework, ORM, migrations, admin |
| Server | Django REST framework (+ `authtoken`) | 3.18.3 | API views, parsers/renderers, token model |
| Server | gunicorn | 26.2.0 | WSGI server |
| Server | psycopg[binary] | 3.3.6 | PostgreSQL driver |
| Server | Pillow | 13.0.0 | PNG validation |
| Server | python-dotenv | 1.2.4 | `backend/.env` configuration |
| Server | PostgreSQL | 17 (alpine image) | Database |
| Server | Python | 3.14 (slim image) | Runtime |
| Server | nginx (container) | - | Reverse proxy on team server A: path allow-list, 12 MB upload limit, 110 s timeout, forwarded headers |
| External | OpenRouter chat completions API | - | Vision LLM grading with coaching in the same request. Default model `openai/gpt-6.1-sol`, reasoning effort `medium`, prompt `exam-single-v4-coach-b3-1` (`grading-prompt-v4.txt` + `notation-rules-v2.txt`), coaching version `exam-coach-unified-b3-1`. Jobs queued before the change keep `sori-exam-feedback-4-refnotes-1` |
| External | Firebase (Analytics, Crashlytics, Performance) via `firebase-ios-sdk` (Swift Package Manager, ≥ 13.2.0) | - | Crash reports, hangs, feature usage and response times, only with the account's telemetry consent. `GoogleService-Info.plist` is kept out of Git |
| Build tool | MuseScore Studio (Leland font) | 4.6.3 | Offline rendering of correct scores, review images and rhythm pieces; not needed at runtime |
| Client | SwiftUI, PencilKit, Combine, Network | iOS 17 SDK | UI, handwriting, undo state, reachability |
| Client | AVFoundation, AudioToolbox | - | Audio engine, sampler, sequencer |
| Client | FoundationXML, zlib, CryptoKit, Security | - | XML parsing, MXL inflate, SHA-256, Keychain |
| Client asset | FreePats YDP Grand Piano | 2016-08-04 | Default grand piano in dictation and mini-games |
| Client asset | GeneralUser GS | 2.0.3 | The other instrument voices; licence shown in settings |
| Content | The Trained Ear (A. Mount), GTTM Database excerpts | CC BY-SA 4.0, CC BY-NC-SA 4.0 | Question and mini-game source melodies, with credits kept |

The Firebase SDK is the only third-party Swift package, and it is linked only into the app target. `SolfegeCore` (the `Core/` folder) is also built as a Swift package (`frontend/Package.swift`) without Firebase, so its logic and tests run without the app target. The sound banks and `GoogleService-Info.plist` are placed on each build Mac; `check_beta_release.py` refuses an archive without them (uncommitted check in the build).

## 3. Design details

### 3.1 Client structure

The client follows an **MVVM-style** structure. `AppModel` is the view model for accounts, dictation and Daily Training, and each mini-game has its own model. Views observe `@Published` state and call async methods. Protocol seams let implementations be swapped: `ExamAPI` (HTTP or demo), `ScorePlaybackEngine`, `ScoreRenderer`, `EchoIntervalPlaying` and `EchoDragonPlaying`.

```mermaid
classDiagram
  class AppModel {
    +screen: Screen
    +profile: UserProfile?
    +accountConsents: AccountConsents?
    +questions: [QuestionSummary]
    +questionsLoading: Bool
    +practiceFilter: QuestionFilter
    +examOffer: ExamOffer?
    +levelTest: LevelTestState?
    +accountActivity: AccountActivity?
    +daily: DailyTrainingState
    +session: SessionRecord?
    +demo: Bool
    +login()
    +signup(consents)
    +logout()
    +deleteAccount()
    +choose(id, mode)
    +chooseExam(choice)
    +saveConsents(choices)
    +discardCurrentPractice()
    +sendPendingDiscards()
    -acknowledgeResult(id, jobId)
    +recoverPending()
    +submit()
    +finishPracticeAssessment()
    +retryGrading()
    +openDaily()
    +navigate(screen)
  }
  class ExamAPI {
    <<protocol>>
    +login() / signup(consents)
    +consentRequirements()
    +accountConsents() / saveConsents()
    +aiConsent() / acceptAIConsent()
    +accountActivity(month, page)
    +sendSupportMessage()
    +questions(page)
    +examRecommendations()
    +examProgress()
    +levelTest() / levelTestNext()
    +finishLevelTest() / skipLevelTest()
    +createAttempt()
    +start() / upload() / submit(clientStats)
    +result(id)
    +acknowledgeExamResult(id, job)
    +abandonPractice(id)
    +saveSelfAssessment()
    +retryGrading()
    +contentManifest() / contentAsset()
    +saveRhythmPlay() / saveMinigamePlay()
  }
  class HTTPExamAPI
  class DemoExamAPI
  class TrainingContentProvider {
    +data(name) async
  }
  class ImmutableContentCache {
    +read(sha256)
    +store(data, sha256)
  }
  class InstalledMinigames {
    +available$
    +data(name)$
  }
  class Telemetry {
    <<enum, MainActor>>
    +allowed: Bool$
    +apply(enabled)$
    +screen(name)$
    +log(event)$
  }
  class MinigameUploads {
    +enqueue(play, id, game)
    +flush(connection)
    +discard(connection)
  }
  class ScorePlaybackEngine {
    <<protocol>>
    +prepare(main, scale, plan)
    +pause()
    +resume()
  }
  class PianoPlayback {
    +cursor: PlaybackCursor
    +skipWritingWait()
    +jump(to)
  }
  class PianoSequenceTransport {
    +configure(piano, clicks, ticks, bpm)
    +startOutput()
    +stop()
  }
  class MenuKeySound {
    +shared$
    +prepare()
    +play(note)
  }
  class DrawingController {
    +canvas: PKCanvasView
    +fingerDrawing: Bool
    +canUndo: Bool
    +canRedo: Bool
    +freeze(Bool)
  }
  class LocalStore {
    +save(SessionRecord)
    +examOffer()
    +practiceResume
    +pendingDiscards()
    +releaseReproducibleAssets(id)
  }
  class DailyPlanner {
    +plan(day, user, questions, level)$
  }
  class DailyMinigamePool {
    +stageMemorySources
    +stageRhythmQuestions
  }
  class DailyStreak {
    +record(day)
    +current(today)
  }
  class DrillStairsModel {
    +course: DrillStageCourse?
    +prepareCourse()
    +state(stage)
    +clear(n)
  }
  class DrillStageCourse {
    +version
    +stages: [DrillStageSet]
    +validate()
  }
  class MelodyRunModel
  class RhythmPuzzleModel
  class EchoIntervalStageModel
  AppModel --> ExamAPI
  ExamAPI <|.. HTTPExamAPI
  ExamAPI <|.. DemoExamAPI
  AppModel --> PianoPlayback
  ScorePlaybackEngine <|.. PianoPlayback
  PianoPlayback --> PianoSequenceTransport
  AppModel --> DrawingController
  AppModel --> LocalStore
  AppModel ..> DailyPlanner
  AppModel ..> DailyMinigamePool
  AppModel ..> DailyStreak
  AppModel ..> Telemetry
  TrainingContentProvider --> ExamAPI
  TrainingContentProvider --> ImmutableContentCache
  DailyMinigamePool ..> DrillStageCourse
  DrillStairsModel --> DrillStageCourse
  DrillStairsModel ..> InstalledMinigames
  DrillStairsModel ..> TrainingContentProvider
  MelodyRunModel ..> InstalledMinigames
  MelodyRunModel --> TrainingContentProvider
  RhythmPuzzleModel ..> InstalledMinigames
  RhythmPuzzleModel --> TrainingContentProvider
  RhythmPuzzleModel --> ExamAPI
  MelodyRunModel ..> MinigameUploads
  EchoIntervalStageModel ..> MinigameUploads
  MinigameUploads --> ExamAPI
  MinigameUploads ..> Telemetry
  DrillStairsModel ..> EchoIntervalStageModel
  DrillStairsModel ..> MelodyRunModel
  DrillStairsModel ..> RhythmPuzzleModel
```

Member names in the diagram are abbreviated; slashes join related methods. `AppModel.run(_:operation:)` serializes user actions. Only one operation runs at a time, and the busy overlay blocks repeated taps, so attempts cannot be created twice from double taps. `ExamAPI.recommendedQuestion()` is still part of the protocol for older servers, but `AppModel` no longer calls it; `updateGoal` was removed with the learning goal.

**Start-up.** After login, `activateUser` loads the local records, applies the account's consents to `Telemetry`, shows the home screen and only then loads the Practice library (8 pages of 200 instead of 31 of 50). A library failure shows an error but keeps the account signed in, and a Daily set opened in the meantime is completed with its Practice items when the list arrives. Pending Practice discards are sent in the background.

### 3.2 Backend modules

| Module | Responsibility |
| --- | --- |
| `models.py` | Data model (section 3.3). |
| `views.py` | Function-based DRF views for profile, questions, attempts, results, the Exam offer and the level test. Other users' attempts return 404. PNG validation with Pillow. `DELETE attempts/{id}/` is dispatched to `attempt_lifecycle`. |
| `attempt_lifecycle.py` | **New (PR #31).** Practice discard (unfinished Practice only; `EXAM_CANNOT_BE_DISCARDED`, `PRACTICE_ALREADY_COMPLETED`), `result-viewed/` acknowledgement and `exam/progress/`. |
| `level_test.py` | **New (PR #25).** Level test state in `ExamRatingState.level_test`, stage question choice, stage recording and the first rating. |
| `ai_consent.py`, `account_consents.py` | **New.** AI answer sharing consent (`exam-ai-sharing-v1`) and service consents (terms, privacy, telemetry): requirements, sign-up validation, `me/consents/`, withdrawal clean-up. |
| `activity.py` | **New.** Monthly history and weekly/monthly counts for `me/activity/` (Korean time, Monday weeks). |
| `support.py` | **New.** Support messages (anonymous or signed in, rate-limited, idempotent) and the 90-day purge. |
| `public_policy.py`, `retention.py` | **New.** Login-free policy pages (`/legal/…`, served only when `policies_ready`); beta account expiry 90 days after the beta (staff and later accounts excluded). |
| `client_stats.py`, `minigame_records.py`, `minigame_views.py` | **New (PR #34).** Validation of `client_stats`; Memory run and Echo Dragon plays recomputed on the server and stored in `MinigamePlay`. |
| `learning_report.py` | **New (PR #34).** Aggregate weekly CSV reports without names or IDs; cells with fewer than three learners stay empty. |
| `auth_views.py` | Login, sign-up (now with `age_over_14` and `consents`), username check and logout, with PostgreSQL-backed rolling limits (`LoginThrottle`). |
| `accounts.py` | Permanent account deletion, shared by the API and `delete_practice_user`. |
| `authentication.py`, `client_ip.py` | Bearer auth; client IP for limits, trusting forwarding headers only from `TRUSTED_PROXIES`. |
| `password_validation.py` | `LetterAndDigitPasswordValidator`. Together with Django's `MinimumLengthValidator` it forms the whole password policy. |
| `difficulty.py`, `practice_bank.py` | **New.** Difficulty score `practice-difficulty-2` and level cutoffs; annotating questions with the pinned score at their tempo and hiding questions without a record. |
| `question_pools.py` | **New.** Loads the frozen Practice/Exam split (`question-pools-1`). |
| `rating.py`, `exam_rating.py` | **New.** Rating model `exam-rating-1`, three-choice offer, Exam reservation checks, rating application. |
| `recommendation.py` | Current Practice versions; `questions/recommended/` now returns the matched choice of the offer (kept for older clients). |
| `content_delivery.py` | **New.** Content manifest and hash-addressed asset view. |
| `coaching.py`, `reference_marks.py` | Coaching context from at most eight earlier completed Exams (counts of AI error types only since PR #31) and validation of the coach text returned in the single grading call (`attach_single_call_coach`); mapping of AI annotations to verified marks on the reference image (`engraving/exam-note-map-v1.json`, 387 Exam references, 3,096 measures). |
| `feedback_ratings.py` | **New (PR #22).** Optional beta survey on AI feedback, switched by `AI_FEEDBACK_RATINGS_ENABLED`. |
| `self_assessment.py` | Pure validation for self-reported marks. |
| `exam_observations.py` | Keeps AI error evidence per annotation without treating it as a confirmed diagnosis. |
| `features/` | Feature v1: `musicxml.py` (bounded reader), `analysis.py` (facts and evidence), `storage.py` (never overwrites an earlier analysis), `registration.py` (pins a snapshot before an activity starts). |
| `rhythm.py`, `rhythm_records.py`, `rhythm_views.py` | Rhythm puzzle: exact sounding-time grading, bounded client records regraded on the server (including the new `skipped` outcome), and the plays endpoint. |
| `idempotency.py` | `run_idempotent`: advisory lock per (user, method, path, key), replay of the stored response. |
| `playback.py`, `catalogs.py` | Tempo policy and playback plan v4; catalog loading that keeps existing versions intact (now including the practice bank and sheet revisions v5 and v6). |
| `assessment.py`, `grading.py`, `provider.py`, `engraving.py` | Result validation (per grading version), job execution and `finish_job` with the rating write, AI call, reference image lookup. |
| `errors.py`, `exception_filters.py` | Uniform error envelope and `X-Request-ID`; credentials kept out of exception reports; immutable content may be cached. |
| `renderers.py`, `presentation.py` | Binary renderers and JSON shaping. |
| `management/commands/` | `seed_questions`, `create_practice_user`, `delete_practice_user`, `issue_dev_token`, `run_grading_worker`, `analyze_question_features`, `export_rhythm_calibration`, `export_feedback_ratings`, and new: `purge_beta_data`, `learning_report`, `grading_review` (sample 10 graded answers for human review and score the review sheet), `check_alerts` (backlog, stuck jobs, failure rate, kill switch; used by `deploy/monitor.sh`). |

### 3.3 Data model

```mermaid
erDiagram
  USER ||--|| USERPROFILE : has
  USER ||--o{ ATTEMPT : makes
  USER ||--o{ RHYTHMPLAY : plays
  USER ||--o{ MINIGAMEPLAY : plays
  USER ||--o{ ACCOUNTCONSENT : chooses
  USER |o--o{ SUPPORTMESSAGE : "sends (optional)"
  USER ||--o{ IDEMPOTENCYRECORD : sends
  USER ||--o| EXAMRATINGSTATE : "rated by"
  QUESTION ||--|{ QUESTIONVERSION : versions
  QUESTIONVERSION ||--o{ ATTEMPT : "is taken in"
  QUESTIONVERSION ||--o{ FEATUREANALYSIS : "is analyzed by"
  QUESTIONVERSION ||--o{ RHYTHMPLAY : "is excerpted in"
  FEATUREANALYSIS |o--o{ ATTEMPT : "pinned by"
  FEATUREANALYSIS ||--o{ RHYTHMPLAY : "pinned by"
  ATTEMPT ||--o{ ANSWER : uploads
  ATTEMPT ||--o{ GRADINGJOB : "Exam: graded by"
  ATTEMPT ||--o{ SELFASSESSMENTREVISION : "Practice: marked by"
  ATTEMPT ||--o| EXAMRATINGCHANGE : "Exam: rating_change"
  GRADINGJOB ||--o| AIFEEDBACKRATING : "beta_rating"
  ANSWER ||--o{ GRADINGJOB : "is input of"
  ATTEMPT |o--o| ANSWER : "submitted_answer"
  ATTEMPT |o--o| GRADINGJOB : "current_job"

  USERPROFILE {
    uuid id PK
    string display_name
    string created_via "admin|signup"
    string ai_consent_version "blank = none"
    datetime ai_consented_at
    datetime age_confirmed_at
  }
  ACCOUNTCONSENT {
    bigint id PK
    int user_id FK
    string kind "terms|privacy|telemetry"
    string version
    bool accepted "refusals stored too"
    datetime created_at
  }
  SUPPORTMESSAGE {
    uuid id PK "= Idempotency-Key"
    int user_id FK "null if anonymous"
    string title "<= 120"
    text body "<= 4000"
    bool resolved
    datetime created_at "purged after 90 days"
  }
  MINIGAMEPLAY {
    uuid id PK
    int user_id FK
    uuid client_play_id "unique with user"
    string game "memoryRun|echoDragon"
    string catalog_sha256
    json payload
    json result "recomputed by server"
  }
  LOGINTHROTTLE {
    string key PK
    json events
    datetime blocked_until
  }
  QUESTION {
    uuid id PK
    int order
    bool published
    int current_version
  }
  QUESTIONVERSION {
    int id PK
    uuid question_id FK
    int version "unique with question"
    json metadata "incl. reference_display"
    string main_path
    string scale_path
  }
  FEATUREANALYSIS {
    uuid id PK
    int question_version_id FK
    string analysis_key "unique"
    string schema_version
    string extractor_version
    string source_xml_sha256
    string analysis_status "complete|partial"
    json config
    json payload
  }
  ATTEMPT {
    uuid id PK
    int user_id FK
    int question_version_id FK
    uuid feature_analysis_id FK
    string mode "practice|exam"
    json question_snapshot
    json playback_plan
    json exam_rating_snapshot "null = unrated; level_test stage"
    string status "ready|in_progress|submitted"
    string grading_mode
    string grading_version "self-measure-v1|ai-melodic-v1..v4"
    datetime started_at
    datetime recommended_end_at
    datetime submitted_at
    datetime exam_result_viewed_at "null = not yet seen"
    json client_stats "empty if no consent" 
    uuid submitted_answer_id FK
    uuid current_job_id FK
  }
  ANSWER {
    uuid id PK
    uuid attempt_id FK
    uuid client_answer_id "unique with attempt"
    int revision "unique with attempt"
    file image
    string sheet_layout_id
    string sha256
    int size_bytes
  }
  SELFASSESSMENTREVISION {
    uuid id PK
    uuid attempt_id FK
    int revision "unique with attempt"
    json errors
    bool completed
    datetime completed_at
  }
  GRADINGJOB {
    uuid id PK
    uuid attempt_id FK
    uuid answer_id FK
    string status
    string stage
    string grading_version "ai-melodic-v1..v4"
    string model
    string prompt_version
    text prompt_text
    int score "0-100 or null"
    float pitch_accuracy
    float rhythm_accuracy
    json feedback
    json annotations
    json failure
    text recognized_musicxml
    json error_observations
    json usage
    json raw_response
    json coaching "pipeline single-call-v1"
    json consent_snapshot "AI consent receipt"
    datetime lease_expires_at
  }
  AIFEEDBACKRATING {
    bigint id PK
    uuid job_id FK "unique"
    int stars "1-5"
    string reason "<= 500"
    string feedback_id
    json feedback_snapshot
    datetime updated_at
  }
  EXAMRATINGSTATE {
    bigint id PK
    int user_id FK "unique"
    float rating "default 7.0, >= 0"
    int completed
    json offer
    json level_test "status, stages, first rating"
    datetime updated_at
  }
  EXAMRATINGCHANGE {
    bigint id PK
    uuid attempt_id FK "unique"
    float before
    float after
    float delta
    float difficulty
    int grade
    float expected_score
    float k
    int completed_before
    string model_version
    string difficulty_version
    string pool_version
    datetime created_at
  }
  RHYTHMPLAY {
    uuid id PK
    int user_id FK
    uuid client_play_id "unique with user"
    int question_version_id FK
    uuid feature_analysis_id FK
    string round_id
    string catalog_sha256
    json payload
    json result
  }
  IDEMPOTENCYRECORD {
    int id PK
    int user_id FK
    string method
    string path
    uuid key "unique with user, method, path"
    string request_hash
    int response_status
    json response_body
  }
```

`GRADINGJOB` also stores `reasoning_effort`, `timeout_seconds` and `max_output_tokens` (unchanged since v0.3, omitted from the diagram).

Design notes:
- **Snapshots.** `Attempt.question_snapshot`, `playback_plan`, `feature_analysis` and, for rated Exams, `exam_rating_snapshot` (`model_version`, `pool_version`, `difficulty_version`, `difficulty_score`) are fixed for each attempt, so later changes to a question, tempo policy, extraction rule or difficulty never affect it. `QuestionVersion` rows and their files are immutable.
- **Separate evidence.** Self-reported marks (`SelfAssessmentRevision`), AI results (`GradingJob`), exact drill results (`RhythmPlay`) and rating changes (`ExamRatingChange`) have different reliability and are stored apart. Statistics must use the last revision of a completed self-assessment and `attempt.current_job` for AI results.
- **Consents.** `AccountConsent` is append-only: every choice, refusal or withdrawal adds a row, and the latest row per kind is current. Existing accounts are never assumed to have consented. The AI sharing consent lives on `UserProfile` and is copied into each job's `consent_snapshot` (user, version, time) when the job is created. Withdrawing telemetry deletes the account's `RhythmPlay` and `MinigamePlay` rows and their idempotency receipts and clears `client_stats`.
- **Acknowledgement.** `exam_result_viewed_at` is set once by `result-viewed/` for the attempt's current completed job. Migration 0014 marked every earlier completed Exam as seen at its grading time, so no old result blocks a new Exam.
- **Removed field.** `UserProfile.learning_goal` was dropped by migration 0011; the stored goals are deleted and cannot be restored.
- **Beta survey.** `AIFeedbackRating` is one row per completed grading job. It freezes the feedback it rates and never affects scores, the rating or prompts.
- **Rating.** `ExamRatingState` holds the current rating, the number of rated Exams and the persisted offer. `ExamRatingChange` is one-to-one with the attempt, which makes the rating update idempotent and keeps every input of the update (expected score, `k`, versions).
- **History rows.** Every self-assessment save adds a revision, and an `expected_revision` check prevents silent overwrites.
- **Reproducibility.** Each `GradingJob` stores the exact prompt text, model, usage and raw provider response.
- **Files.** Answer images live in the `answer_data` volume and are served only through the authenticated image view.
- **Deletion.** `on_delete=PROTECT` keeps evidence from being removed by accident. `accounts.delete_account` deletes a user's own data explicitly, in an order that avoids deadlocks with login and submit; rating rows go with the user and attempts by `CASCADE`, as do consents, support messages and minigame plays. Question versions and feature analyses are not personal data and remain. Accounts of this beta are deleted automatically 90 days after the beta ends (2026-12-14 KST), except staff accounts and accounts created later.

### 3.4 State machines

Attempt, in both modes. New in v0.5: an unfinished Practice can be discarded, and an Exam result must be acknowledged.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> ready: POST /attempts/ (mode)
  ready --> in_progress: POST /start/
  in_progress --> in_progress: POST /answers/ (may repeat)
  in_progress --> submitted: POST /submit/
  ready --> discarded: Practice only, DELETE /attempts/{id}/
  in_progress --> discarded: Practice only, DELETE
  submitted --> discarded: Practice, self-assessment never completed
  submitted --> viewed: Exam, POST result-viewed/ (completed job)
  discarded --> [*]: row, answers and images deleted
  viewed --> [*]
  submitted --> [*]
```

`discarded` is not a stored status: the attempt and its answers are deleted after the transaction commits. A repeated `DELETE` returns 204.

Grading job, Exam only. Since grading version `ai-melodic-v2` the model must always return `completed`; `needs_review` remains only for `ai-melodic-v1` jobs. New jobs (`ai-melodic-v4`, coaching pipeline `single-call-v1`) get the score and the coach text from the same request; a coach part that fails validation is replaced by a short fallback and never fails the job.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> queued: submit / retry (requires AI consent, receipt frozen)
  queued --> queued: AI_GRADING_ENABLED=false (stage "paused", poll every 30 s)
  queued --> processing: worker claim (lease)
  processing --> failed: consent receipt invalid (AI_CONSENT_REQUIRED, nothing sent)
  processing --> completed: one AI call, valid score 0-100 → coach checked → rating applied in the same transaction
  processing --> needs_review: v1 only
  processing --> failed: timeout / provider error / invalid JSON / lease expired
  failed --> [*]: retryable → POST /grading-retries/ creates a NEW job
```

A late result from an old job cannot overwrite a newer one. `finish_job` locks the attempt and updates the row only while `status = processing` and the job is still `attempt.current_job`.

Exam entry, level test, offer and selection (server rules, client flow):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> level_test: first Exam of the account (status required)
  [*] --> offered: level test not_applicable / completed / skipped
  level_test --> offered: finish (first rating) or skip (rating 0.0)
  offered --> offered: repeat GET (same choices while still valid)
  offered --> reserved: POST attempts/ mode=exam (in pool, unseen, no active Exam)
  reserved --> grading: submit
  grading --> grading: failed → retry
  grading --> unseen: completed → ExamRatingChange, offer cleared
  unseen --> rated: result shown → POST result-viewed/
  rated --> offered: 다음 시험
  reserved --> reserved: Exam pressed again → reopen the active Exam
  unseen --> unseen: Exam pressed again → show the unseen result first
```

Level test, per account (`ExamRatingState.level_test`, docs/LEVEL-TEST-V1.txt):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> required: no rated Exam yet
  [*] --> not_applicable: account already has a rated Exam
  required --> skipped: 건너뛰기 → confirm (rating 0.0)
  required --> in_progress: stage 1 (easy) question fixed
  in_progress --> in_progress: stage graded ≥ 80 → offer stage 2 (medium) / 3 (hard)
  in_progress --> completed: finish, or < 80, or stage 3 done → first rating
  completed --> [*]
  skipped --> [*]
  not_applicable --> [*]
```

Self-assessment, Practice only (unchanged on the server; the app now saves only with `completed=true`):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> pending: submit (revision 0, no marks)
  pending --> pending: PUT completed=false (new revision)
  pending --> completed: PUT completed=true (new revision)
  completed --> completed: PUT completed=true (new revision)
  completed --> pending: PUT completed=false (new revision)
```

Daily Training item, on the device. A minigame item is a whole set (Memory run 4 questions, Rhythm puzzle up to 5):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> open: plan built for (day, user)
  open --> unavailable: offline (Practice, Rhythm puzzle) or pool not loaded
  unavailable --> open: back online / 다시 시도
  open --> active: 시작하기 / row tapped
  active --> active: 다음 (next question of the set)
  active --> open: ✕ → 게임 종료 (not counted)
  active --> done: last question finished / self-grading completed
  done --> [*]: all four done → day added to the streak
```

Minigames stage, on the device: `open` → (`next` when it is the lowest unsolved stage) → `done` when its set is finished (a Memory run question whose answer was revealed does not count as cleared). The clear is saved immediately but shown only when the game closes. Replaying a cleared stage starts again from the first question and keeps the clear. Stages read the installed course, so they start offline; a play is uploaded later if telemetry is allowed.

Rhythm puzzle question, on the device:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> listening: new round
  listening --> answering: melody heard to the end
  answering --> answering: place, remove, tie, undo, listen again, submit with blanks
  answering --> correct: submit, sounds match
  answering --> hint1: first wrong
  hint1 --> correct: submit, sounds match
  hint1 --> hint2: second wrong, position hint
  hint2 --> correct: submit, sounds match
  hint2 --> revealed: third wrong, answer shown
  answering --> skipped: 정답 보고 넘기기
  hint1 --> skipped: 정답 보고 넘기기
  hint2 --> skipped: 정답 보고 넘기기
  correct --> [*]: next, record sent
  revealed --> [*]: next, record sent
  skipped --> [*]: next, record sent
```

### 3.5 API

Base path `/api/v1/`. JSON in snake_case. `Authorization: Bearer <token>`. `Idempotency-Key: <uuid>` on requests that create or save learning data.

| Method | Path | Success | Purpose |
| --- | --- | --- | --- |
| GET | `auth/signup-availability/` | 200 | Whether sign-up is enabled |
| GET | `auth/consent-requirements/` | 200 | **New (v0.16.0, PR #31).** Login-free list of current consent items: `kind`, `version`, `title`, `required`, `document_url`, `description` |
| POST | `auth/username-check/` | 200 | Advisory username availability |
| POST | `auth/signup/` | 201 | Create an account; requires `age_over_14: true` and `consents` (terms, privacy, telemetry); `learning_goal` is now rejected. Returns token and profile |
| POST | `auth/login/` | 200 | Returns token and profile |
| POST | `auth/logout/` | 204 | Revoke the token (all devices) |
| GET | `me/` | 200 | Profile (`id`, `username`, `display_name`). `PATCH` was removed in v0.15.0 (405) |
| DELETE | `me/` | 204 | Permanently delete the account and its learning records |
| GET / PUT | `me/consents/` | 200 | **New.** Current choices, `needs_required_consent`, `telemetry_enabled`; `PUT` changes one or more kinds |
| GET / POST | `me/ai-consent/` | 200 | **New (v0.16.0).** AI answer sharing consent `exam-ai-sharing-v1`; repeated acceptance keeps the first time |
| GET | `me/activity/?month=YYYY-MM&page=` | 200 | **New (v0.16.0).** Month's records (50 per page), weekly and monthly counts, current rating |
| POST | `support/messages/` | 201 / 200 | **New.** Support message `{title, body}`, anonymous or signed in, `Idempotency-Key`, 30 per 5 min per IP |
| GET | `content/manifest/` | 200 | Mini-game content: file name → `url`, `sha256`, `size_bytes`, `content_type` |
| GET | `content/assets/{sha256}/` | 200 | One content file by hash; immutable, long-lived cache headers |
| GET | `questions/` | 200 | Paginated summaries per collection (`page_size` up to 200). `collection=practice` lists the Practice pool only, with `practice_level`, `difficulty_score`, `difficulty_version` and `practice_completed` |
| GET | `exam/recommendations/` | 200 | The stored three-choice offer (`challenge`, `matched`, `easy`) and the rating; or `active_attempt_id` (with `active_status`, `active_grading_status`) for an active or unacknowledged Exam |
| GET | `exam/progress/` | 200 | **New (PR #31).** Lightweight: `active_attempt_id`, `status`, `grading_status`, `result_viewed_at`, `requires_attention`; never creates an offer |
| GET | `exam/level-test/` | 200 | **New (PR #25).** Level test `status`, `stages`, `next_stage`, `can_finish`, `rating` |
| POST | `exam/level-test/next/` | 200 | **New.** Fix and return the next stage's question (`stage`, `tier`, `question_id`, `question_version`) |
| POST | `exam/level-test/finish/` | 200 | **New.** Set the first rating |
| POST | `exam/level-test/skip/` | 200 | **New.** Skip; rating 0.0 |
| GET | `questions/recommended/` | 200 | The matched choice of the offer, same shape as the detail (kept for older clients) |
| GET | `questions/{id}/` | 200 | Detail, sheet layout, asset URLs + hashes, correct-score geometry |
| GET | `questions/{id}/versions/{v}/scores/{main\|scale}/` | 200 | MXL bytes |
| GET | `questions/{id}/versions/{v}/display/` | 200 | Pre-rendered correct-score PNG (`reference_display` if present) |
| POST | `attempts/` | 201 | Create an attempt with `question_id`, `question_version`, `mode` and, for a level test stage, `level_test_stage`. Exam: reserve and snapshot the difficulty |
| GET | `attempts/{id}/` | 200 | Attempt state, used for recovery; includes `exam_rating_snapshot` and `exam_result_viewed_at` |
| DELETE | `attempts/{id}/` | 204 | **New (PR #31).** Discard an unfinished Practice with its answers and images |
| POST | `attempts/{id}/start/` | 200 | Start the timer (repeat-safe) |
| POST | `attempts/{id}/answers/` | 201 | Multipart PNG upload |
| GET | `attempts/{id}/answers/{answer_id}/image/` | 200 | Uploaded PNG |
| POST | `attempts/{id}/submit/` | 200 / 202 | Practice: assessment at once. Exam: creates a grading job (409 `AI_CONSENT_REQUIRED` without consent). Optional `client_stats` (v0.17.0) |
| GET | `attempts/{id}/result/` | 200 | Latest self-assessment, or grading status and result with `rating_change`, `feedback.coach`, `reference_annotations` and `feedback_rating`; `stage: "paused"` while the kill switch is on |
| POST | `attempts/{id}/result-viewed/` | 200 | **New (PR #31).** `{job_id}` of the completed result now on screen; returns `viewed_at` (repeat keeps the first time) |
| PUT | `attempts/{id}/feedback-rating/` | 200 | Optional beta survey: `job_id`, `feedback_id`, 1-5 `stars`, `reason` (<= 500) |
| PUT | `attempts/{id}/self-assessment/` | 200 | Practice: full snapshot of marks; new revision |
| POST | `attempts/{id}/grading-retries/` | 202 | Exam: new job for the same answer |
| GET / POST | `drills/rhythm/plays/` | 200 / 201 | List own plays; store a play (regraded by the server; 403 without telemetry consent) |
| GET / POST | `drills/plays/` | 200 / 201 | **New (v0.17.0, PR #34).** Memory run question or Echo Dragon stage play, recomputed by the server; 403 `TELEMETRY_CONSENT_REQUIRED` / `TELEMETRY_BEFORE_CONSENT` |
| GET | `/assets/sheets/{layout_id}.png` | 200 | Public blank staff template |
| GET | `/legal/privacy/`, `/legal/privacy-v2/`, `/legal/terms/` | 200 | **New.** Public policy pages (outside `/api/v1/`) |
| GET | `/api/health/` | 200 | Health check |

Error codes added since v0.4: `AGE_CONFIRMATION_REQUIRED` (400), `SERVICE_CONSENT_REQUIRED` (400), `POLICY_VERSION_CHANGED` (409), `AI_CONSENT_REQUIRED` (409), `EXAM_CANNOT_BE_DISCARDED` (409), `PRACTICE_ALREADY_COMPLETED` (409), `EXAM_PAUSED` (409), `TELEMETRY_CONSENT_REQUIRED` (403), `TELEMETRY_BEFORE_CONSENT` (403), `MINIGAME_PLAY_CONFLICT` (409) and `MINIGAME_CATALOG_MISMATCH` (409). `GRADING_QUOTA_EXCEEDED` is still defined but not implemented (section 5).

**Contract status.** API contract v0.15.0 (learning goal removed), v0.16.0 (age confirmation, AI consent, `me/activity/`, policy pages, installed Rhythm catalog) and v0.17.0 (`client_stats`, `drills/plays/`, `EXAM_PAUSED`) are written in `API-CONTRACT.md` and `openapi.json`; v0.17.0 exists only on the build branch until PR #34 is merged. The PR #31 endpoints (Practice discard, `result-viewed/`, `exam/progress/`, service consents) and the single-call grading are described in `docs/SERVER-FEEDBACK-2026-12-02.md` rather than in a numbered contract section, and the level test in `docs/LEVEL-TEST-V1.txt`. Neither `API-CONTRACT.md` nor `openapi.json` contains `exam/recommendations/`, `exam/progress/`, the level test paths, `result-viewed/`, `auth/consent-requirements/`, `me/consents/`, `support/messages/` or `feedback-rating/` (checked on `fed02e5c`), so the Iteration 4 gap remains and grew. The code is authoritative where they differ (section 5).

### 3.6 Main sequences

**Exam selection, submission, grading, rating and acknowledgement** (after the level test).

```mermaid
sequenceDiagram
  participant U as Learner
  participant App as AppModel
  participant LS as LocalStore
  participant API as Django API
  participant DB as PostgreSQL
  participant Wk as Worker
  participant AI as OpenRouter
  U->>App: Exam
  App->>API: GET exam/level-test/ (completed / skipped / not_applicable)
  App->>API: GET exam/recommendations/
  API->>DB: reuse stored offer or build one (matched → challenge → easy)
  API-->>App: rating + three choices (or active_attempt_id of an active / unseen Exam)
  U->>App: 적정 문제
  App->>API: GET questions/{id}/ (check version and difficulty)
  App->>API: POST attempts/ mode=exam (Idempotency-Key)
  API->>DB: check pool, unseen, no active Exam, snapshot difficulty, clear offer
  API-->>App: 201 attempt (ready)
  Note over U,App: intro → prepare → listen → write
  U->>App: 답안 제출 → confirm
  App->>LS: save drawing, export PNG, generate keys, frozen = true
  App->>API: GET me/ai-consent/ (first Exam: consent sheet → POST)
  App->>API: POST answers/ (uploadKey), POST submit/ (submitKey, client_stats if allowed)
  API->>DB: Attempt.submitted, GradingJob(queued, consent_snapshot)
  API-->>App: 202 grading (queued)
  loop every 2 s while queued/processing
    App->>API: GET result/
  end
  Wk->>DB: claim job (FOR UPDATE SKIP LOCKED, set lease)
  Wk->>Wk: check consent receipt (AI_ENFORCE_CONSENT)
  Wk->>AI: ONE request: image + correct MusicXML + single-call prompt + error-type counts of ≤ 8 earlier Exams, JSON schema
  AI-->>Wk: score, accuracies, annotations, recognized XML, feedback.coach
  Wk->>Wk: validate result (ai-melodic-v4), invalid coach → short fallback
  Wk->>DB: one transaction: lock attempt, job completed, ExamRatingChange, rating += delta
  App->>API: GET result/ → completed + rating_change
  App-->>U: correct score with error marks, score, rating change, short feedback
  App->>API: POST result-viewed/ {job_id} (only once the result is on screen)
  API->>DB: exam_result_viewed_at = now → Exam appears in me/activity/
  opt beta survey enabled
    U->>App: 평가 남기기 (stars, reason)
    App->>API: PUT feedback-rating/
  end
```

If the connection drops at any step after `frozen = true`, "제출 복구" repeats from the first missing step with the **same** bytes and keys. The server returns the stored receipts instead of creating duplicates.

**Practice self-assessment.**

```mermaid
sequenceDiagram
  participant U as Learner
  participant App as AppModel
  participant R as PracticeReviewPlayback
  participant API as Django API
  U->>App: 답안 제출 → confirm
  App->>API: upload, then POST submit/
  API-->>App: 200 PracticeAssessment (pending, revision 0)
  App->>R: play bars 1-8 (after 0.7 s)
  App-->>U: correct score above the answer
  U->>R: tap a measure of 정답 악보 → seek and play
  U->>App: mark measures (kept on the iPad at once)
  U->>App: 채점 완료 → confirm
  App->>App: store exact body + Idempotency-Key
  App->>API: PUT self-assessment/ {expected_revision, errors, completed: true}
  alt revision matches
    API-->>App: 200 revision + 1 → back to Practice (or Daily Training)
  else changed elsewhere
    API-->>App: 409 SELF_ASSESSMENT_REVISION_CONFLICT
    App-->>U: 서버 표시 적용 or 내 표시 유지
  else response lost
    App-->>U: alert, the next 채점 완료 resends the same key and body
  end
```

**Mini-game content on a device build.**

```mermaid
sequenceDiagram
  participant G as Game model
  participant TC as TrainingContentProvider
  participant Cache as ImmutableContentCache
  participant API as Django API
  G->>TC: data("memory-run-v3.json")
  TC->>TC: manifest pinned < 15 min old? (or offline)
  opt manifest stale
    TC->>API: GET content/manifest/
    API-->>TC: name → sha256, size, url (same origin)
  end
  TC->>Cache: read(sha256) (re-hash, touch)
  alt hit
    Cache-->>TC: bytes
  else miss
    TC->>API: GET content/assets/{sha256}/
    API-->>TC: bytes (checked size + SHA-256)
    TC->>Cache: store (LRU trim to 100 MiB)
  end
  TC-->>G: bytes
```

**Sign-up with consents.**

```mermaid
sequenceDiagram
  participant U as Learner
  participant App as AppModel
  participant API as Django API
  participant FB as Firebase
  App->>API: GET auth/consent-requirements/
  API-->>App: terms, privacy (required), telemetry (optional), versions, document URLs
  U->>App: username, password, checklist (age 14+, items, nothing pre-checked)
  App->>API: POST auth/signup/ {age_over_14, consents{kind: version, accepted}}
  alt policy changed meanwhile
    API-->>App: 409 POLICY_VERSION_CHANGED
    App-->>U: reload items, clear checks, confirm again
  else ok
    API-->>App: 201 token + profile
    App->>API: GET me/consents/
    API-->>App: telemetry_enabled
    App->>FB: enable collection only if telemetry_enabled
    App-->>U: main home (library loads afterwards)
  end
```

The username check still runs after a 0.35 s pause and the other fields are validated locally; on error both password fields are cleared. There is no goal screen any more. A server without `auth/consent-requirements/` (404) gets the older request with `age_over_14` only, and telemetry stays off. An existing account without the current required consents sees a full-screen sheet (`PUT me/consents/`); refusing it leads to logout or account deletion.

**Leaving a Practice.** After the exit confirmation the app deletes the drawing, local files and resume slot, adds the attempt to `pending-discards.json` and sends `DELETE attempts/{id}/`; 204, 404 and 409 all remove it from the queue. An attempt in the queue is never reopened. Backgrounding or a crash is not an exit: the next launch reopens the Practice.

### 3.7 Accounts and security

- **Password policy.** At least 8 characters with one ASCII letter and one digit, enforced by `AUTH_PASSWORD_VALIDATORS`. `SignupRules.passwordIssue` applies the same rules on the device and reports one issue at a time, length first. The server stays authoritative.
- **Tokens.** One DRF token per user, with no expiry. Re-login returns the same valid token. It is revoked by logout, password change, deactivation or an administrator. Clients may keep it in the Keychain or, with "로그인 상태 유지" off, in memory only.
- **Generation guard.** `AuthenticationState` gives each authentication operation a ticket, so a late response from an earlier login cannot take effect after a cancel or account switch.
- **Limits.** `LoginThrottle` stores rolling attempt lists per key. Settings: `LOGIN_MAX_REQUESTS_PER_IP` (30 per 5 min), `SIGNUP_MAX_REQUESTS_PER_IP` (30 per 5 min), `SIGNUP_MAX_SUCCESSES_PER_IP` (20 per 24 h), `USERNAME_CHECK_MAX_REQUESTS_PER_IP` (60 per 5 min). AI spending has `AI_MAX_JOBS_PER_ATTEMPT` (3). The server refuses to start with sign-up on unless `AI_MAX_JOBS_PER_USER_PER_DAY` and `AI_MAX_JOBS_PER_DAY` are set, but no code enforces those two values yet (section 5).
- **Sign-up switch.** `SIGNUP_ENABLED` defaults to off. The app hides the sign-up link when the server reports it as off.
- **Exam integrity.** The rating is computed only on the server. The Exam pool is never listed; a question is revealed only when it is offered, and an Exam attempt can only be created for a question that is in the Exam pool and unseen by the learner.
- **Content.** The manifest contains no server paths or account data. The asset view serves only hashes listed in the manifest. The app accepts content URLs only from the API origin and checks every file's size and hash.
- **Local data.** `LocalStore`, the content cache, the Daily plan and streak, the minigame outbox and the stairs progress are separated by server origin and user, so another account on the same iPad cannot see them. Account deletion also removes the streak and Daily records.
- **Server address.** Release builds use `https://team13.swpp-2026-a.snu.ac.kr/api/v1/` (`Release.xcconfig`, `DeploymentConfiguration`). Saved demo or LAN addresses are migrated without copying credentials or handwriting between server origins; development tools appear only in Debug builds started with `--sori-development-tools`.
- **Consents.** Required terms and privacy and the optional telemetry consent are versioned and stored as append-only `AccountConsent` rows (`ACCOUNT_ENFORCE_SIGNUP_CONSENT`, default on). Sign-up also needs `age_over_14`; only the confirmation time is stored, never a birth date. AI answer sharing is a separate, per-account consent; each job freezes it and the worker re-checks it before reading or sending the answer (`AI_ENFORCE_CONSENT`, default on). Jobs queued before consent fail locally without a paid request.
- **Telemetry.** Firebase starts disabled in Info.plist and is enabled only for a signed-in account with `telemetry_enabled`; undecided, declined, offline, signed-out or switching accounts mean off, and turning it off deletes unsent crash reports. Events carry fixed labels and small numbers, no account names, answers or free text. `PrivacyInfo.xcprivacy` declares the collected data types (crash, performance, other diagnostics and device ID unlinked; customer support linked; the last five entries are uncommitted in the build).
- **Exposure.** nginx forwards only `/api/`, `/assets/` and the three policy pages; `/admin/` and every other path answer 404 from outside. Answer images in `grading-review` exports stay on the server and are deleted after review.
- **Retention.** Support messages are purged after 90 days. Beta accounts are deleted 90 days after the beta ends (2026-12-14 KST); backups for recovery are kept at most 30 days (`docs/BETA-READINESS.md`).
- **Operations.** `deploy/monitor.sh` runs `check_alerts` every 5 minutes and posts to a team webhook (`ALERT_WEBHOOK_URL`, kept out of Git). `AI_GRADING_ENABLED=false` pauses all AI grading without losing answers.

### 3.8 Music representation and playback

- **Score profiles.** MusicXML 4.0 in an MXL container with exactly three entries; at most 1 MiB compressed and 4 MiB uncompressed. One treble-clef part. The practice bank uses `sori-monophonic-v4`, and the parser (`sori-parser-7`) accepts 2/8, 4/8, 5/8, 5/4 and 4/2 in addition to the earlier meters (16 meters in the bank) and key signatures from six flats to six sharps. No chords, voices or pickups. The parser rejects external entities and unexpected structure.
- **Question bank.** After `seed_questions`: 1,974 questions and 6,056 immutable versions. 1,940 general questions (113 earlier + 1,827 from `practice-bank-catalog.json`) and 34 classical from 9 composers. Three earlier questions have no difficulty record and are hidden, leaving 1,937 general questions in nine levels: 1,550 in the Practice pool and 387 in the Exam pool (section 3.11).
- **Time base.** Integer 480 PPQ. Ties are merged before slicing. Notes that cross a segment boundary are clipped to the overlap.
- **Playback plan v4** (frozen in the attempt): 2 s delay → scale (1-5 or 8 bars) → 2 s → count-in + full melody → 9 partial segments with 20 s pauses → count-in + full melody → 120 s. Tempo comes from `playback-settings.json` by meter, and classical questions may use the marked tempo. Since PR #32 the app plays the **scale at a fixed quarter = 80** (`PlaybackPlan.scaleQuarterBpm`), independent of the question tempo; the question tempo and the count-in position are unchanged.
- **Engine.** All 12 MIDI files (scale + 11 segments) are built once; one `AVAudioEngine` with samplers and a sequencer per segment. Count-in and melody are written as one MIDI file, so there is no gap. Sequences start after 150 ms of reserved silence so the first count-in click is never lost to output start-up; saved offsets exclude it. A user pause no longer rebuilds the audio graph; only backgrounding or an interruption does.
- **Audio lifecycle rules** (PR #28, [`docs/AUDIO-LIFECYCLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/AUDIO-LIFECYCLE.md)). Prepared resources and running output are tracked separately, so a paused engine keeps its samples. MIDI stop, seek and track edits happen with output paused, so the render callback never reads a block being changed. Stop never restarts output implicitly; playback and live key input call the same throwing `startOutput()`, and failures reach the UI. `PianoSequenceTransport` keeps one sequence per prepared graph and replaces events on stopped tracks; only shutdown or recovery releases it, always stopping the engine first. Before pausing, the mixer gain is lowered over about 12 ms to avoid clicks, then restored.
- **Menu key sounds.** `MenuKeySound` renders the selected voice offline once into short buffers and releases the sound bank; home keys play F4-B4, stair keys their own note two octaves up (C3-D7) so the iPad speaker can play them. It never shares, stops or reconfigures another engine.
- **Pause and jumps.** In Practice, `pause()` stores `segment_offset_ms` in the cursor, and resume seeks to that offset (skipping a count-in that already passed); a writing pause resumes with its remaining time. `jump(to:)` restarts any segment from its beginning and continues in order. In both modes `skipWritingWait` starts the next segment 1.5 s later. Exam has no pause; after an interruption the learner taps "이어서 재생".
- **Writing timer.** `WritingTimerState` counts down only the current writing pause (from the plan, 20 s or 120 s). The server's `recommended_end_at` is still synchronized through `AdvisoryClock` but is no longer shown.
- **Staff revisions.** `sheet-revisions-v5.json` (PR #19) and `sheet-revisions-v6.json` (PR #20) publish each of the 1,974 questions as new versions. v5 sheets align the barlines of both staves (shared `barline_x`, first 54, last 1276), move the second staff up (y 340-388) and set `display_height` to 574. v6 keeps that geometry with MuseScore Leland glyphs and equal measure widths and adds `reference_display` images with measure geometry, used to align the correct score with the answer and for measure playback. The logical canvas (1330 × 846) and exported PNG (2660 × 1692) keep their size, so strokes never move.
- **Practice review playback.** `PracticeReviewSequence` writes all 36 contiguous bar ranges of the 8 bars into one MIDI file, separated by about 2 s, so choosing a measure only seeks the sequencer. A 20 ms monitor publishes the current measure and stops at the end of the range.
- **Cursor persistence.** `PlaybackCursor` (with `segment_offset_ms` and a progress index) is saved after every transition. After relaunch, the attempt resumes at the saved step, but only after explicit user input.

### 3.9 AI grading

- **Input.** One request per job (since PR #31): system prompt `grading-prompt-v4.txt` (which also asks for the short coach) + `notation-rules-v2.txt` (prompt version `exam-single-v4-coach-b3-1`; the full text is stored in each job), the correct `score.xml`, the answer PNG and a `coaching_context` with the frozen history. `GradingJob.coaching` records the pipeline (`single-call-v1`), the coaching version `exam-coach-unified-b3-1`, the text of `coaching-prompt-unified-b3-v1.txt` and the history; a retry for the same answer reuses that history. New Exam attempts use grading version `ai-melodic-v4`; retries of older attempts also use the single-call pipeline, and earlier attempts keep their own version. Jobs that were already queued with the old prompt keep it and get a short fallback coach instead of a second request.
- **Consent.** The worker refuses a job whose `consent_snapshot` does not match the current AI consent version and the attempt's user, before opening the image (section 3.7). The kill switch leaves queued jobs untouched.
- **Rules.** The model must always produce a score. An empty measure counts as given up and a fully empty answer scores 0. Notation that is unreadable or ambiguous is marked as wrong for that note only (notation rule N3). Instructions inside the image are ignored. The coaching context is not used for recognition or the score.
- **Output.** Strict JSON schema: `status` (only `completed`), `recognized_musicxml`, `score`, `pitch_accuracy`, `rhythm_accuracy` (numbers 0-100), `feedback` with `coach`, `annotations[{type, measure, note_index, end_note_index, message}]`. Note indices refer to the reference MusicXML note order. Notation items do not reduce the score.
- **Server validation.** `validate_result_for_version` checks keys, ranges, lengths and measure numbers. An invalid score becomes a retryable `GRADING_INTERNAL_ERROR`. Provider failures are retryable failures, never invented zero scores.
- **Coaching (B-3, unified).** The context lists only the counts of AI error types in at most eight earlier completed Exams of the same learner; earlier scores, difficulty, rating and advice are left out. A repeated pattern needs current evidence and observations from at least two earlier Exams. `attach_single_call_coach` checks the length and evidence of `feedback.coach` (`headline`, `detail`, `kind`, `evidence`, `history_used`); if it is missing or invalid, the score, recognition and marks stay and a short fallback is used. A correct answer with nothing to point out ends with "이번에 따로 짚을 오류는 없어요." The summary is always short and `recommendations` is empty. Whether the coaching helps learners has not been evaluated.
- **Error marks.** `reference_marks.py` turns annotations into `reference_annotations` on the reference image using the server-only `exam-note-map-v1.json` (all 387 Exam reference images). Since PR #31, rhythm and notation errors with an exact position also use the `glyph` style; uncertain positions fall back to a `measure` box. The app paints glyph marks in a brighter red (`errorMark`), rhythm errors included.
- **Error observations.** For each error annotation, `exam_observations.py` stores the measure, note position, feature analysis ID and the recognized measure XML. This is evidence of what the model read, not a confirmed diagnosis.
- **Beta survey.** With `AI_FEEDBACK_RATINGS_ENABLED` (default true), a completed result carries `feedback_rating`; the app's "평가 남기기" sheet stores 1-5 stars and an optional reason per grading job.
- **Human review.** `grading_review sample` draws 10 graded answers with their images for a team member to score, and `grading_review score` aggregates the filled sheet. No review has been recorded in this document yet.
- **Rating.** A completed job's score feeds the rating in the same transaction (section 3.11). Level test stages are not rated one by one.
- **Cost and safety.** No automatic retries. At most 3 jobs per attempt, each with exactly one AI request. Output limit 16,000 tokens. Response limit 4 MiB. Raw response and usage are stored once per job.

### 3.10 Feature v1 score analysis

Unchanged since v0.3. Feature v1 is shared data that describes what a score contains. It supports question selection, mini-game excerpts and later analysis. **A feature on a measure the learner got wrong is not treated as the cause of the mistake.** Facts are scoped (`local`, `connection`, `context`, `score`), keep their source note IDs, and are stored in versioned `FeatureAnalysis` rows that are never overwritten; an attempt or drill play pins the analysis it used. Difficulty scores are separate, versioned experiments built on these facts. See [`docs/FEATURE-V1.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/FEATURE-V1.md).

### 3.11 Difficulty, question pools and Exam rating

**Difficulty `practice-difficulty-2`** (`difficulty.py`, [`docs/PRACTICE-DIFFICULTY-V2.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/PRACTICE-DIFFICULTY-V2.txt)).
- **Content score.** From pitch terms A = H + 0.7P, rhythm terms B = 60C + 4J + 8N + 30U and R = 2S + T + E/4: `content = 38σ(5(A−10)) + 38σ(0.6(B−50)) + 19B/(B+40) + 5R/(1+R)`. Tonal terms use Krumhansl-Kessler profiles; syncopation in 5/8 and 7/8 uses the grouping with the fewest syncopations.
- **Key burden** per bar `(2k + 0.5k²)(0.8 + 0.2u)` (k = number of sharps or flats, u = share of signature letters used), duration-weighted.
- **Final score** `max((content + key) × actual tempo / reference tempo, floor)`, with floors 0 / 7.5 / 9.5 for 0 / 1 / 2+ accidentals in the signature (complete 8-bar tasks only).
- **Levels.** Cutoffs 7.5, 9.5, 13, 30, 55, 62, 68, 74 give Level 1-9 (an exact boundary goes up). V2 strengthened the key term; 67 questions with three accidentals moved from Level 1-2 to Level 4. The v1 snapshot stays in `difficulty-history/`.
- **Pinning.** `practice-difficulty.json` stores the version, cutoffs and one record per question; loading raises an error if they disagree with the code, and a record is applied only if the main MXL hash matches.

**Question pools `question-pools-1`** (`question_pools.py`, `scripts/build_question_pools.py`).
- Questions with identical rhythm and relative pitch (exact transpositions) form a family (1,934 families); a family is never split between pools.
- Families are sorted by mean difficulty and grouped into strata of about 50 questions; in each stratum families are picked greedily until about 20 % of the questions are in the Exam pool. Seed `solfege-exam-pool-2026-11-12`.
- Membership never moves when content is added. Classical questions are in neither pool.
- Result: Practice 1,550 / Exam 387. Per level (Practice / Exam): L1 59/15, L2 253/61, L3 227/60, L4 411/101, L5 134/33, L6 44/11, L7 40/11, L8 21/7, L9 361/88.

**Exam rating `exam-rating-1`** (`rating.py`, `exam_rating.py`, [`docs/EXAM-RATING-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/EXAM-RATING-V1.txt)).
- The rating uses the same scale as the difficulty score; a new learner starts at **7.0**.
- **Skill scale.** Knots `[0, 7.5, 9.5, 13, 30, 55, 62, 68, 74]` map piecewise-linearly to z = 0…8 (one unit per level); above 74 every 6 points adds 1.
- **Expected score.** `E = σ(ln 4 + (z(R) − z(D)) / 0.5)`, so E = 0.8 when the rating equals the difficulty.
- **Update.** `K = 0.25 + 0.5·e^(−n/5)` (n = rated Exams so far); `step = clamp(K·(S/100 − E), −0.5, +0.5)`; `R' = z⁻¹(max(0, z(R) + step))`. Harder questions therefore give larger gains for the same score.
- **Choices**, picked in the order matched, challenge, easy with a random generator seeded by the offer ID:
  - matched: |z(D) − z(R)| ≤ 0.5, preferring candidates that leave both other cards fillable, then random among the 5 nearest to E = 0.80;
  - challenge: harder than both the rating and the matched question, preferred band E 0.55-0.70;
  - easy: easier than both, preferred band E 0.88-0.95;
  - an empty band falls back to the 5 nearest in the right direction; otherwise the card has `question_id: null`.
- **Rules.** "Seen" means any attempt by the learner on that question, in either mode. Only one rated Exam may be unresolved (not submitted, or not completed). The offer is stored and reused until an Exam is reserved or the rating changes.
- **Application.** In `finish_job`, only for a completed job with a score: uses the current rating and the difficulty frozen in the attempt, writes `ExamRatingChange`, increments `completed` and clears the offer. Level test stages are excluded.

**Level test `level-test-1`** (`level_test.py`, [`docs/LEVEL-TEST-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/LEVEL-TEST-V1.txt), PR #25).
- **When.** Once per account, on the first Exam; the state lives in `ExamRatingState.level_test`, so it holds across devices. Accounts that already have a rated or reserved Exam are `not_applicable`.
- **Stages.** Easy → medium → hard, targets 9.0 / 21.5 / 58.5 (Level 2, 4 and 6 cutoffs). Each stage question is one of the 5 unseen Exam-pool questions nearest to the target on the skill scale, fixed when first requested. A stage is a normal Exam attempt whose rating snapshot carries `level_test`. A grade of 80 or more offers the next stage; below 80 or after the hard stage the test ends.
- **First rating.** For each stage, the rating at which that grade would be the expected score (inverse of E, so the grade maps to E = 0.8 at equal skill), clamped to ±1 skill unit around the question's difficulty; the first rating is the highest of these. `completed` stays 0, so the following Exams keep the large learning rate. Skipping (confirmed twice) starts at 0.0.
- **Display.** The first rating counts up quickly and settles (shown at once with "동작 줄이기").

**Practice display.** Since PR #32 general Practice questions are shown as "Level N-M" (the M-th question of the level in number order); IDs, paths and titles sent to the server are unchanged. Classical questions keep their titles and got a separate display/sort score (PR #24): `max((content + key) × actual quarter BPM / reference quarter BPM, key floor)` for the 34 classical questions, which does not change pools, level cutoffs or the rating.

### 3.12 Mini-game and training algorithms

**Minigames staircase** (`Core/DrillStairs.swift`, `Core/DrillStageSets.swift`, [`docs/DRILL-STAGE-SETS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/DRILL-STAGE-SETS.md)). 30 stages, C1 to D5, labelled "Minigames" on the home screen since PR #28. The game pattern `E M R E R M M E R` repeats from stage 1 (10 stages per game). Each stage has a **fixed set** from `drill-stage-sets-v3.json`: Memory run 4 two-bar questions, Rhythm puzzle 5 rounds, Echo Dragon 10 questions. `DrillStageCourse.validate()` checks the version, question counts, hashes, tempo range (40-240) and, for Memory run, the key signature cap per Memory stage (0, 0, 1, 1, 2, 2, 3, 3 sharps or flats, then unrestricted). The course is read from the installed pack when available, otherwise through the content manifest, otherwise from the demo pack. Progress (`cleared` set) is saved atomically in `drill-stage-set-progress-v1.json` in the account's `LocalStore` folder; an unreadable file is never overwritten. Settings can reset the current account's stairs.

**Echo Dragon** ([`docs/ECHO-DRAGON.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/ECHO-DRAGON.md)). Stages use `EchoIntervalStage` (`echo-interval-stages-1`): 10 questions and 3 hearts shared by the whole stage. The learner moves a given starting note and enters two notes with the same direction and interval; the dragon reacts after the two notes are played back, and listening again clears the input. The ten Echo stages introduce intervals in order: m2/M2, m3/M3, up to M3, P4/A4/P5, up to P5, m6/M6, m7/M7, semitone to octave (twice), and free range up to two octaves (keyboard C3-C6 for the last stage, C4-C6 otherwise). Questions are generated from a fixed seed per stage. The older 72-level map (`EchoDragonModel`) is still in the code but not reachable.

**Memory run** ([`docs/MELODY-RUN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/MELODY-RUN.md)).
- **Data.** `memory-run-v2.json`: 5,736 excerpts of 2 or 4 bars from 967 sources. Groove uses a pinned policy `memory-groove-v1` that excludes 91 excerpts with ties across barlines (5,645 eligible).
- **Data (v0.5).** `memory-run-v3.json` keeps the same 40 stair melodies and tempos, rearranged with an absolute note-count burden; the Daily pool excludes the 29 stair sources and keeps 938 sources.
- **Sets.** A stage uses its fixed 4 two-bar questions; a Daily item builds a 4-question set with `MemoryCatalog.makeSet(excludedSourceIds:)`. Wrong answers are corrected on the same staff and keyboard: the first wrong check only says so, the second shows the position, the third reveals the answer, and a revealed question does not count as cleared.
- **Selection.** `memory-burden-v1` weights as in v0.3, plus recency: candidates whose source is not among the last 20 heard and whose pattern is not among the last 40 heard are preferred, then source-fresh ones, then the least recently heard source.
- **Input and grading.** The learner enters the highlighted first note (`guided-first-manual-v3`); it is not graded. Only pitch order is graded. Records add the replay kind (direct or with count-in) and retry links.

**Rhythm puzzle** ([`docs/RHYTHM-PUZZLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/RHYTHM-PUZZLE.md)).
- **Data.** `rhythm-puzzle-v3.json`: 531 two-measure excerpts from 141 pieces; earlier versions stay readable.
- **Sets.** A stage uses its fixed 5 rounds (installed catalog `rhythm-puzzle-installed-v1`); a Daily item uses up to 5 rounds from the 89 questions not used by any stage, avoiding sources among the last 20 heard and rhythms among the last 40 heard while enough sources remain. The correct answer is played with the original melody.
- **Board.** One dashed slot per pulse (half-width slots for half a pulse). 12 pieces per question; positions are exact fractions.
- **Grading.** Compares sounding onsets, durations and rests; the server regrades every submission of a play. A submission with blanks is not graded and reports the first gap.
- **Outcomes.** `correct`, `revealed` (third wrong answer), `skipped` ("정답 보고 넘기기", new) and `abandoned`.

**Daily Training** (`Core/DailyTraining.swift`, `Core/DrillStageSets.swift`).
- **Seed.** FNV-1a 64 of `"<local yyyy-MM-dd>|<user ID>"`, SplitMix64 generator. The same day and user always give the same plan.
- **Items.** A Memory run set and a Rhythm puzzle set in seeded order, then two Practice questions. Echo Dragon is not part of Daily Training.
- **Minigame pool.** `DailyMinigamePool` takes the stage course (`drill-stage-sets-v3.json`, hash-checked) and removes every Memory run source and every Rhythm puzzle question used by any stage. If the pool cannot be read the set does not start and offers "다시 시도"; it never falls back to stair questions.
- **Practice choice.** Target level = the level of the latest non-classical Practice in history, else the selected level, else Level 1. Classical and completed questions are excluded. Levels are taken in order of distance from the target (higher level first on ties), each shuffled with the seed, until two questions are found.
- **Mini-game difficulty.** Levels 1-3 → 초급, 4-6 → 중급, 7-9 → 고급.
- **Streak.** `DailyStreak` stores the local days on which all four items were finished (last 400 days) and counts consecutive days back from today, or from yesterday if today is not finished yet; 0 is hidden. It is shown on the home Daily key and in Daily Training (PR #29). Device-local only.
- **Storage.** `UserDefaults` key `sori.daily.v1.<origin>.<profile>`. The plan is rebuilt on a new day, or when it has fewer than two Practice items and has not been started.

### 3.13 Content delivery

([`docs/CONTENT-DELIVERY.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/CONTENT-DELIVERY.md))
- **Server.** `client-content-manifest.json` lists 982 files (about 28 MB on `fed02e5c`): the Memory run, Rhythm puzzle and stage-course catalogs (`drill-stage-sets-v1` to `-v3`, `rhythm-puzzle-installed-v1`), rhythm engraving files and the melody XML files. It is built by `scripts/build_content_delivery.py`, which refuses to change a published file. Questions, MXL, templates and reference images keep their existing endpoints.
- **Client.** The manifest is validated (version 1, at most 5,000 assets, safe names, 64-hex SHA-256, 1 B-8 MiB, JSON or XML, same origin) and reused for 15 minutes, or longer while offline; a 401 is never hidden. Files go into `ImmutableContentCache` (`Caches/SolfegeContent/<scope>/<sha>.blob`, 100 MiB, re-hashed on read, LRU trim). The six catalog files are also pinned in Application Support so an unfinished round survives cache eviction.
- **Dictation assets.** Checked in this order: the attempt's own copy (SHA-256), the shared cache, then a download. Assets are prepared before audio starts. When an attempt is complete, its reproducible copies (template, MXL, correct-score image) are deleted; handwriting and PNGs are kept.
- **Installed Minigames course.** Device builds also contain the fixed stage course (`installed-minigames-v1.json` index with `installed-*` files: 40 Memory excerpts from 29 source XMLs, 50 Rhythm rounds and 106 notation tiles, about 1.04 MiB). `InstalledMinigames` checks each file's size and SHA-256. Practice, Exam and Daily Training content stays on the server.
- **Bundle policy.** The build phase "Select bundled content" runs `scripts/app_content_policy.py` after resources are copied: device builds keep only runtime assets (sound banks, click, licences, glyphs) and the sample pack (`small-demo-index.json`: 6 questions, 15 sample files including the Memory run, Rhythm puzzle and stage-course samples, 63 required files in total; PR #29 added four easy non-stair Memory phrases so the slim build can still make a beginner Daily set); simulator builds keep the full bank unless `SORI_FULL_DEMO=NO`. `bundled-content.json` records the mode, and `package-ipad.py` verifies an online bundle.

### 3.14 Important implementation decisions

| Topic | Decision | Reason |
| --- | --- | --- |
| Idempotency | Every create, upload, submit, save and retry carries a client-generated UUID key. The server hashes the body and replays the stored response. A different body with the same key returns 409. The app replays an attempt's `creationKey` after a lost response. | Mobile networks lose responses. A retry must never create a second attempt, answer or paid AI job. |
| Local persistence | Session JSON, raw `PKDrawing`, frozen `submission.png` and attempt assets live under `Application Support/SORI/<scope>/<attempt>/`, excluded from backup, with atomic writes. The Exam offer (`exam-offer.json`), the Practice resume slot (`practice-resume.json`), the discard queue (`pending-discards.json`, at most 200 IDs) and the minigame outbox (`minigame-outbox-v1.json`) are stored next to them. | Recovery after a crash, separated per server and user. |
| Asset caching | Per-attempt copies plus a shared, hash-keyed 100 MiB LRU cache; a cache hit is accepted only when the SHA-256 matches. | Stale or tampered files cannot be used, and content can be evicted without losing an active attempt. |
| Single Practice resume slot, explicit discard | The slot moves to a new question only after the server confirms "청음 시작". The visible "풀던 문제 이어서 하기" entries were removed in PR #32: the slot is used only to reopen a Practice after backgrounding or a crash. An explicit exit discards the Practice locally and on the server. | Avoids a backlog of half-done questions and matches what the beta testers expected from "나가기". |
| Exam return | Leaving an Exam returns to the same Exam; a graded but unseen result is shown before any new offer. The home screen shows "진행 중" from local state plus `exam/progress/` (covers Exams from another iPad). | An Exam cannot be abandoned to reroll questions, and a result is never silently skipped. |
| Start-up loading | Response bodies are read off the main actor (31 pages took about 6.7 s on a Mac before, about 35 ms after, as measured in PR #34; not measured on an iPad); the home screen opens before the Practice library. | Sign-in and sign-up spent most of their time on byte-by-byte reads, not on the server. |
| Backward compatibility | Each newer `ExamAPI` call has a protocol-extension default; a 404 from an older server falls back (no consent API → `age_over_14` only; no level test → `not_applicable`). | App and server are deployed separately; a new app must not lock learners out of an older server. |
| Exam offer cache | The app shows a cached offer at once and revalidates it in the background; a version or difficulty mismatch clears it with an error. | Fast screen without letting the learner act on a stale offer. |
| Network client | Redirects refused; tokens sent only to the API origin; 401 stops retries; 5xx, 429 and transient errors retried up to 2 times with backoff, honoring `Retry-After`. | Prevents token leakage and retry storms. |
| Reachability | `NetworkStatus` (NWPathMonitor) is checked in addition to `connected`. | After login `connected` stays true even when the network drops; Daily Training and the Minigames stairs need the real state. |
| Concurrency | `@MainActor` for UI-facing state; `AppModel.run` allows one operation at a time; the worker uses row locks and leases. Account deletion, login, submit and the rating update take locks in a fixed order. | No data races in SwiftUI state, no deadlocks, and exactly one rating change per Exam. |
| Undo/redo state | `DrawingController` observes `NSUndoManager` notifications and publishes `canUndo` and `canRedo`. | PencilKit records strokes in the undo manager without telling SwiftUI. |
| Result comparison | The correct score and the answer use the same sheet geometry (v5/v6), so barlines line up. In Practice the answer is shown fully; in Exam the original is one tap away. | Easier comparison without altering the submitted evidence. |
| Self-assessment recovery | The exact request body and key are saved before sending. Local edits and server records are never merged automatically. | A lost response must not overwrite a later edit, and a conflict is the learner's choice. |
| Demo mode | `DemoExamAPI` implements the same protocol, including pools, rating and the 409 rules, with bundled fixtures. Release builds no longer offer the demo switch in Settings. | The UI runs with no server, without special cases in the views. |
| Finger writing | Writing is Pencil-only unless "손가락으로 쓰기" is on in the writing tools; the choice is kept per iPad (`sori.fingerDrawing`). Uncommitted in the build. | A resting palm must not leave marks, but learners without an Apple Pencil still need to write. |

## 4. Design patterns (Iteration 5)

The patterns below are the ones the code actually uses, with the classes that implement them and the problem they solve here. Names follow the usual catalogs (GoF, Enterprise Integration Patterns, cloud design patterns); where the code only resembles a pattern, the table says so.

| Pattern | Where | Why it is used here |
| --- | --- | --- |
| **Strategy** (interchangeable implementations behind a protocol) | `ExamAPI` with `HTTPExamAPI` and `DemoExamAPI` (`Core/ExamAPI.swift`, `Services/DemoExamAPI.swift`); `ScorePlaybackEngine` with `PianoPlayback`; `ScoreRenderer`; `EchoIntervalPlaying` / `EchoDragonPlaying` for game audio | `AppModel` and the views run the same flows against the real server, the offline demo or test doubles. Tests inject fakes without a network or an audio device. |
| **Default implementation / Null Object** | Protocol extension of `ExamAPI`: newer calls throw a readable `unsupported` error or return a neutral value (`LevelTestState.notApplicable`) | App and server are released separately; the app keeps the older flow on servers without the level test, consents or minigame uploads instead of crashing or blocking. |
| **Observer** | SwiftUI `ObservableObject` / `@Published` in `AppModel`, game models, `DrillStairsModel`, `NetworkStatus`; Combine subscriptions to `NSUndoManager` notifications in `DrawingController` | Views redraw from state instead of being pushed updates; undo/redo availability follows PencilKit changes that SwiftUI cannot see. |
| **Model-View-ViewModel** | `AppModel` (+ extensions) and one model per game; views hold no business logic | Keeps network, persistence and recovery out of the views and testable in `IPadAppTests` and `SolfegeCoreTests`. |
| **Idempotent Receiver** | `run_idempotent` in `backend/solfege/idempotency.py`, client-generated `Idempotency-Key` on every create/save, `client_play_id` for plays, the support message ID | Lost responses on mobile networks are retried safely: the server replays the stored receipt instead of creating a second attempt, answer, play, message or paid AI job. |
| **Transactional Outbox / store-and-forward** (client side) | `MinigameUploads` (`minigame-outbox-v1.json`), `LocalStore.pendingDiscards()` (`pending-discards.json`), the saved self-assessment body, the frozen submission (`submission.png` + keys) | Work that must reach the server is written to disk first and sent later in order; offline use never loses or duplicates it, and a discarded Practice is never reopened before the server confirms. |
| **Competing Consumers with leases** | Database job queue: `claim_job` with `SELECT … FOR UPDATE SKIP LOCKED` and `lease_expires_at` (`grading.py`), `run_grading_worker` | Any number of workers can claim jobs safely without another service; a crashed worker's job becomes a retryable failure instead of hanging. |
| **Snapshot (immutable value)** | `Attempt.question_snapshot`, `playback_plan`, `exam_rating_snapshot`, `GradingJob.prompt_text` and `consent_snapshot`, immutable `QuestionVersion` and content files addressed by SHA-256 | Every attempt is graded and replayed exactly as it was taken, even after content, tempo, prompt, rating or policy versions change. |
| **Cache-Aside** | `TrainingContentProvider` + `ImmutableContentCache` (100 MiB LRU, re-hashed on read) | Content is fetched on a miss and reused by hash; the cache can be evicted at any time because handwriting and active attempt assets live outside it (`AGENTS.md`). |
| **Repository** | `LocalStore` (device), `accounts.delete_account` and the Django models behind the views (server) | One place owns file layout, atomic writes and per-account scoping, so views and models do not touch paths or deletion order. |
| **Singleton** (shared service object) | `MenuKeySound.shared`, `MinigameUploads.shared`, `NetworkStatus.shared`, `HangDetector.shared`; `Telemetry` as a static `@MainActor` enum | One audio engine for menu sounds, one outbox per process, one path monitor and one hang watchdog. Kept to infrastructure; learning state is never global. |
| **Feature toggle / Kill switch** | `AI_GRADING_ENABLED`, `AI_FEEDBACK_RATINGS_ENABLED`, `SIGNUP_ENABLED`, `AI_ENFORCE_CONSENT`, `ACCOUNT_ENFORCE_SIGNUP_CONSENT`; `Telemetry.allowed` and the menu key sound switch on the client | Operations can stop paid or failing AI calls or close sign-up without a deploy, and the app collects nothing until the account allows it. |
| **State machine with guarded transitions** | Attempt, grading job, Exam offer and level test (section 3.4); `finish_job` updates a job only while it is `processing` and still `attempt.current_job`; `LevelTestState.phase` derives the screen from server state | Late or repeated results cannot overwrite newer ones, and the rating changes exactly once per Exam. |
| **Generation token** (guard against stale async results) | `AuthenticationState` tickets; `current()` closures passed to `activateUser` and `loadPracticeLibrary` | A slow login or library response from an earlier account or a cancelled attempt is ignored after an account switch. |
| **Command-like serialized operations** (resembles a Template Method wrapper) | `AppModel.run(_:operation:)` | Every user action gets the same busy flag, error handling and single-flight rule, so double taps cannot create two attempts. |

## 5. Known limitations and next design work

| Area | Current state (build `fed02e5c`) | Possible next step |
| --- | --- | --- |
| Uncommitted build changes | The TestFlight archive includes working-tree changes (finger writing, privacy v2 link, privacy manifest entries, release scripts) that are not in any commit, and PR #34 is not merged into `main`. | Commit them, merge PR #34 and archive the next build from a clean commit so the build can be reproduced. |
| AI daily limits | The contract defines daily per-user and whole-server limits and `GRADING_QUOTA_EXCEEDED`, and the settings are required when sign-up is on. Neither the server nor the app enforces them; only the per-attempt limit (3 jobs) and the kill switch exist. | Implement the limits before the public beta grows beyond the team's test group. |
| API contract | v0.17.0 covers the PR #34 changes, but the offer, level test, result acknowledgement, progress, service consents, support and feedback-rating endpoints are documented only in separate notes or not at all (section 3.5). | Fold them into `API-CONTRACT.md` and `openapi.json`. |
| AI accuracy and coaching quality | Not measured on a fixed evaluation set. The grading pipeline changed again (single call, `ai-melodic-v4`); no paid evaluation run was made for it. `grading_review` exists but no review is recorded. | Run the fixed evaluation and the human review during the beta and report them in the Testing Documentation. |
| Rating calibration | `exam-rating-1` and the level test thresholds are chosen by design, not fitted to learner data. | Re-fit with beta Exam results. |
| Advisory label | The Exam result still shows no sentence that labels the AI score as a learning reference (NFR-10). | Restore the label in `ExamResultView`. |
| Daily Training and streak | Planned and counted on the device; not shared across devices; Echo Dragon not included. | Decide whether server-side statistics are needed (the new `learning_report` covers attempts and plays only). |
| History | Now served by `me/activity/` for Practice and Exam. Minigame records are on the server only when telemetry is allowed and are not shown in History. | Decide whether minigame progress should appear in History. |
| Minigames content | The stage course is fixed (`drill-stage-sets-v3`) and installed in the app; changing it needs an app update. Memory run/Rhythm setup screens, Groove mode and the 72-level Echo map remain in code but are unreachable. | Remove the unreachable paths or serve a new course version with a matching app. |
| Audio | A count-in regression (`first count-in beat must not be lost`, 4/4 segment 11) failed in the CI run of PR #34 (`1949db5`), and `main` CI on `31aa17c` had one failing test in the `ipad-online` job. Physical-iPad listening checks for the 12 ms fade are still open. | Fix or explain both failures before the next build; listen on a device. |
| Sessions | One token per user; logging out affects all devices; no automatic expiry. | Per-device session model. |
| Deployment | Single server (team server A) with manual backups (`deploy/backup.sh`) and cron alerts; no staging server. Migrations run on API start. | Keep a rollback commit and backup before each migration; consider a staging stack. |
| Policies | `service-information.json` exists twice (app and server) and must be kept equal by `check_beta_release.py`; the app still bundles policy v1 as the offline copy while v2 is the current web page. | Bundle v2 once it is final, or fetch the current version with a hash check. |

## 6. References

- API contract v0.17.0 and OpenAPI: `docs/solfege-api/`
- Authentication implementation notes: `docs/solfege-api/AUTH-IMPLEMENTATION.md`
- Onboarding: `docs/ONBOARDING.md`
- Practice and Exam: `docs/PRACTICE-EXAM.md`, `docs/PRACTICE-LEVELS.md`, `docs/EXAM-CONTROLS.md`, `docs/EXAM-RATING-V1.txt`, `docs/LEVEL-TEST-V1.txt`
- Difficulty: `docs/PRACTICE-DIFFICULTY-V1.txt`, `docs/PRACTICE-DIFFICULTY-V2.txt`
- Mini-games: `docs/MELODY-RUN.md`, `docs/RHYTHM-PUZZLE.md`, `docs/ECHO-DRAGON.md`, `docs/DRILL-STAGE-SETS.md`, `docs/TUTORIAL-OVERLAYS.md`
- Audio: `docs/AUDIO-LIFECYCLE.md`
- Content delivery: `docs/CONTENT-DELIVERY.md`
- Beta: `docs/BETA-READINESS.md`, `docs/BETA-FEEDBACK-2026-12-02.md`, `docs/SERVER-FEEDBACK-2026-12-02.md`, `docs/BETA-POLICY-REVIEW.txt`
- Telemetry: `docs/TELEMETRY-DESIGN.md`, `docs/TELEMETRY.md`
- Deployment and operations: `deploy/README.md`
- Classical library: `docs/CLASSICAL-EXAMS.md`
- Feature analysis: `docs/FEATURE-V1.md`, `docs/feature-v1/`
- Assets and licences: `docs/ASSETS.md`
- Notation rules: `backend/solfege/notation-rules-v2.txt`, `docs/NOTATION-REVIEW.md`
- [MusicXML 4.0 reference](https://www.w3.org/2021/06/musicxml40/)
- [AVAudioUnitSampler](https://developer.apple.com/documentation/avfaudio/avaudiounitsampler), [PencilKit](https://developer.apple.com/documentation/pencilkit)
- [Firebase: configure Analytics data collection](https://firebase.google.com/docs/analytics/ios/configure-data-collection), [Crashlytics opt-in reporting](https://firebase.google.com/docs/crashlytics/ios/customize-crash-reports#enable_opt-in_reporting)
