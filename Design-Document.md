# solfège - Design Documentation

Version 0.6 | 13 December 2026 | Final update

**At a glance (final build)**
- **Architecture:** SwiftUI iPad client (iPadOS 17+) + Django 5.2 REST API on PostgreSQL 17 + a separate grading worker that calls OpenRouter. The AI key never reaches the device.
- **Deployment:** Docker Compose on course team server A behind nginx and the school HTTPS proxy: `https://team13.swpp-2026-a.snu.ac.kr/api/v1/`.
- **Contract and schema:** API contract v0.17.0 (several endpoints are still documented only in notes, section 3.5). Latest migration 0015.
- **AI grading:** grading version `ai-melodic-v4`. One image-aware call per job returns recognition, score, error locations and teacher-style coaching (prompt `exam-single-v4-teacher-1`, default model `openai/gpt-6.1-sol`, reasoning `medium`).
- **Content:** the server owns the bank: 1,974 questions: 1,940 general (1,937 in nine levels, Practice 1,550 / Exam 387; 3 hidden without a difficulty record) and 34 classical. Devices fetch versioned, hash-checked files into a 100 MiB cache. The app bundles only a sample pack and the fixed Minigames course `drill-stage-sets-4`.
- **Final build:** `main` `b5fe7ccd` (merge of PR #36, CI run 47648929095). It has the same app code as TestFlight 0.1.0 (2), which the closed-beta testers used.

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Logical design baseline for the earlier Android/Kotlin + Django plan. |
| 0.2 | 2026-10-26 | Rewritten from code: SwiftUI client, Django + PostgreSQL + grading worker, OpenRouter. First class, ER and state diagrams. API v0.6.0. |
| 0.3 | 2026-11-06 | Renamed to solfège. Accounts, Practice/Exam modes, Feature v1, Memory run, Rhythm puzzle, classical library. API v0.13.0. |
| 0.4 | 2026-11-20 | Practice bank and `practice-difficulty-2`, frozen pools, `exam-rating-1` (0007), `ai-melodic-v3` and beta survey (0008-0009), online content delivery (API v0.14.0), Daily Training, staircase, Echo Dragon. |
| 0.5 | 2026-12-04 | TestFlight build 1: server A deployment, level test (0010), consents and support (0011-0014, API v0.15.0-v0.16.0), single AI call `ai-melodic-v4`, telemetry and kill switch (0015, API v0.17.0), installed stage course. New section 4 (design patterns). |
| 0.6 | 2026-12-13 | Final update for `b5fe7ccd` / TestFlight 0.1.0 (2): conclusion-first and shorter, At a glance block. Teacher coaching with own-Exam history (`exam-single-v4-teacher-1`), full feedback, result autoplay, no popovers, TLS recovery, Reverb2 menu sound, finger writing, `drill-stage-sets-4`, Daily reveal confirmation, release checks, Debug IPAs, CI cache and retry. Limitations updated. |

This document explains how solfège is built, for the development team. It describes `main` at `b5fe7ccd944efc4d5da41b8b9d76bb2b3dcf1b64` (2026-12-06). TestFlight 0.1.0 (2) was archived from the same app code; only `scripts/check_beta_release.py` changed after the archive. Build 1 (2026-12-03) came from an uncommitted working tree. Commit `38ecdb81` put those release fixes into the repository, so build 2 can be reproduced from `main`. Story IDs (US-xx, NFR-xx) refer to [Requirements & Specifications](Requirements-and-Specifications). Test plans and results are in the [Testing Documentation](Testing-Documentation). The wire contract is [`docs/solfege-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/API-CONTRACT.md) v0.17.0 with [`openapi.json`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/openapi.json). Section 3.5 lists what they leave out.

**Old name.** The product was called SORI until v0.2. Stored data still uses that name, so these values stay on purpose: the Django app label and `sori_*` tables, the `SORI` device folder, `sori.*` settings keys, the `org.snuhcs.team13.sori.*` Keychain service, profiles such as `sori-monophonic-v4`, the `SORI_FULL_DEMO` build setting and the Compose project and database `sori`. Renaming them would lose drawings, logins or server data.

## 2. System design

### 2.1 System architecture

solfège is a **client-server** system. The iPad does everything time-critical or offline-capable: score parsing, audio synthesis, playback, handwriting, mini-games and the Daily Training plan. The server owns accounts and consents, content, attempts, answers, learning records, the Exam rating and AI grading. A separate worker calls the AI service, so no HTTP request waits on the model. Firebase receives reports only from accounts that allowed it.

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
| Account | Sign-up loads `GET auth/consent-requirements/` and posts `auth/signup/` with `age_over_14` and `consents`. Login posts `auth/login/`. The token goes to the Keychain, or memory only if "stay logged in" is off. The home screen opens without waiting for `GET me/consents/`; analytics stays off until it answers, and missing required consents then open a full-screen sheet (`PUT me/consents/`). |
| Practice | `GET questions/?collection=practice` (200 per page) loads after the home screen → `POST attempts/` (`mode=practice`) → prepare assets → write → upload PNG → `submit/` returns a `PracticeAssessment` → the learner marks measures → `PUT self-assessment/`. An explicit exit before that discards the attempt (`DELETE attempts/{id}/`, queued offline). No AI. |
| Exam | The first Exam runs the **level test**. Afterwards `GET exam/recommendations/` returns the stored three-choice offer or the active/unseen Exam → `POST attempts/` (`mode=exam`) → write, upload → `submit/` (needs AI consent) creates a `GradingJob` with a frozen consent receipt → the worker makes **one** OpenRouter request and applies the rating in the same transaction → the app polls `result/` → once the result is on screen the app posts `result-viewed/`, and only then is the Exam in History. |
| Daily Training | Planned on the device per day: a Memory run set and a Rhythm puzzle set from questions no stage uses, then two Practice questions (section 3.12). |
| Minigames stairs | 30 stages with fixed questions from `drill-stage-sets-4`, installed in the app (`installed-minigames-v2.json`) and also served as `drill-stage-sets-v4.json`. Memory run 4 questions, Rhythm puzzle 5, Echo Dragon 10 with three shared hearts. Progress stays on the device. |
| Memory run / Rhythm puzzle | Stage questions come from the installed pack; Daily sets from served catalogs (`memory-run-v3.json`, `rhythm-puzzle-v4.json`, melody XML) via `content/manifest/` + `content/assets/{sha256}/`. With telemetry consent, plays go to `POST drills/plays/` (Memory run) or `POST drills/rhythm/plays/` (regraded by the server); otherwise they stay on the device. |
| Echo Dragon | Interval stages (`echo-interval-stages-2`) are generated on the device; finished stages go to `POST drills/plays/` with telemetry consent. |
| History | `GET me/activity/?month=`: completed Practice, acknowledged Exams, counts and rating. |
| Support and policies | `POST support/messages/` works with or without login; staff read messages in Django admin. `/legal/privacy/`, `/legal/privacy-v2/` and `/legal/terms/` are public pages; the app bundles text copies. |

### 2.2 Major components

The client splits into SwiftUI views, observable models, services and the pure `SolfegeCore` package; the server is one Django app (`solfege`) plus the worker.

| Component | Location | Responsibility |
| --- | --- | --- |
| Views | `frontend/IPadApp/IPadApp/Views/`, `ContentView.swift` | SwiftUI screens; `ContentView` picks onboarding, consent sheet or main interface from `AppModel.Screen`. Includes `LevelTestView`, `ServiceConsentViews`, `SupportMessageView`, the AI consent sheet, `TutorialOverlay` and `BackNavigationButton`. No business logic. |
| `AppModel` | `Services/AppModel.swift` | State for accounts, connection, questions, session, Exam offer, resume slot, self-assessment and navigation; orchestrates attempts, recovery, polling and asset preparation. |
| `AppModel+DailyTraining` | `Services/AppModel+DailyTraining.swift` | Daily plan (`DailyTrainingState`) per server and user, minigame sets and streak. |
| `AppModel+Telemetry`, `Telemetry`, `HangDetector` | `Services/` | Screen, exit and game events, Crashlytics, `app_hang` (main thread blocked ≥ 2 s) and Performance traces, only while the account's `telemetry_enabled` is true. |
| `ClientStats` | `Core/TelemetrySupport.swift` | Per-attempt counts sent once with `submit/`; no handwriting or text. |
| `MinigameUploads` | `Services/MinigameUploads.swift` | Per-account outbox (`minigame-outbox-v1.json`) for Memory run and Echo Dragon plays. |
| `LevelTestState`, `SignupConsentState`, `AccountConsents`, `ServiceInformation` | `Core/`, `Services/` | Level test phase; sign-up checklist (nothing pre-checked); account choices; operator and policy URLs from `service-information.json` (equal to the server copy). |
| `ExamAPI` + `HTTPExamAPI` | `Core/ExamAPI.swift` | Typed REST client: snake_case JSON, Idempotency-Key, retries with `Retry-After`, no redirects, size limits, manifest validation, TLS recovery (section 3.14). Bodies are read off the main actor. Newer endpoints have protocol defaults for older servers. |
| `DemoExamAPI` | `Services/DemoExamAPI.swift` | Same protocol, local mock: full bank (simulator/test) or sample pack (device), local rating, pools and 409 rules. |
| `TrainingContentProvider`, `ImmutableContentCache` | `Services/`, `Core/ContentDelivery.swift` | Manifest-based, hash-checked content in a bounded LRU cache. |
| `InstalledMinigames` | `Services/InstalledMinigames.swift` | Reads the installed course (`installed-minigames-v2.json`, else v1); checks every file's size and SHA-256. |
| `MusicXMLParser`, `MXLContainer`, `MIDIFile` | `Core/MusicScore.swift` | Safe MXL unzip, restricted parser (`sori-parser-7`), segment slicing, MIDI. |
| `PianoPlayback`, `PianoAudioGraph`, `PianoSequenceTransport` | `Services/` | Playback plan with pause/resume, segment jump and forward; cursor persistence; interruption recovery (section 3.8). |
| `MenuKeySound` | `Services/MenuKeySound.swift` | Home and stair key sounds: a synthesized wooden voice in a short Reverb2 room, on its own engine. Can be turned off. |
| `PracticeReviewPlayback` | `Services/`, `Core/PracticeReview.swift` | Measure and range playback on result screens. |
| `DrawingController`, `AnswerExporter` | `Services/AnswerCanvas.swift` | PencilKit canvas (Pencil only unless "손가락으로 쓰기" is on, stored per iPad in `sori.fingerDrawing`), undo/redo state, freeze, PNG export (2660 × 1692). |
| Game models | `Services/`, `Core/` | `MelodyRunModel`, `RhythmPuzzleModel`, `EchoIntervalStageModel`, `DrillStairsModel`, `DrillStageCourse`, `DailyPlanner`, `DailyMinigamePool`, `DailyStreak`, `MiniTutorialSession`. The old 72-level `EchoDragonModel` is unreachable. |
| `QuestionFilter`, `ExamRatingModel` | `Core/` | Level, key and meter filters; offer types (rating formula copied for the demo only). |
| `LocalStore`, `TokenVault`, `NetworkStatus` | `Services/` | Per-server, per-user files (session, drawing, frozen PNG, offer, resume slot, `pending-discards.json`); Keychain token; real reachability. |
| `solfege` Django app | `backend/solfege/` | Models, views, auth, consents, idempotency, grading, difficulty, pools, rating, level test, content delivery, drills, telemetry records, support, retention, commands (section 3.2). |
| Grading worker | `management/commands/run_grading_worker.py` | Claims and runs queued jobs; purges stale throttles, 90-day-old support messages and expired beta accounts. |
| Deployment | `compose.prod.yaml`, `deploy/` | nginx config, `.env` template, backup and monitor scripts, operations guide. |
| Content | `backend/content/` | Catalogs, versioned MXL, templates, sheet revisions, `practice-difficulty.json`, `question-pools.json`, `client-content-manifest.json`, `drills/`, `engraving/`. |
| Tooling | `scripts/` | Bank, difficulty, pool and content builds; `package-ipad.py` (standard and local-server Debug IPAs); `archive_testflight.py`; `check_beta_release.py`; `prepare_swift_packages.py` (section 3.13). |

### 2.3 Architectural decisions and rationale

Each row states the decision, the alternatives and the reason in one line.

| Decision | Alternatives considered | Rationale |
| --- | --- | --- |
| **Native iPad (SwiftUI + PencilKit).** | Android tablet; web app. | Low-latency ink with an exportable drawing model; handwriting is the core interaction (US-12). |
| **Client-server, grading on the server.** | On-device recognition; AI called from the app. | The AI key stays off the device (NFR-07), and jobs survive app closure (NFR-05). |
| **REST + polling** for results. | WebSocket, SSE. | One state change after a long wait; 2 s polling (`poll_after_ms`) works through NAT and lets the learner leave. |
| **Database job queue + separate worker.** | Celery/Redis; AI inside the request. | PostgreSQL `SKIP LOCKED` plus a lease gives safe claiming without another service. |
| **AI call in an isolated child process.** | `urllib` in the worker thread. | A hard 240 s OS timeout can kill a hung call; the key goes over stdin, never into arguments or logs. |
| **PostgreSQL.** | SQLite. | Advisory locks and `SKIP LOCKED` are required. |
| **Audio synthesized on the device from MusicXML.** | Streamed recordings. | One small file covers every segment and tempo, with exact boundaries (NFR-02). |
| **Answer = PNG of the handwriting.** | Structured note entry. | Matches the paper exam; the AI still returns `recognized_musicxml`. |
| **Self-assessment in Practice, AI in Exam.** | AI everywhere. | Immediate, free Practice review; the two kinds of evidence are stored apart. |
| **Server-side three-choice Exam offer.** | Random question; free choice; rating on the device. | The learner keeps some choice while the pool stays hidden and the rating tamper-proof; the stored offer cannot be rerolled. |
| **Frozen Practice/Exam split by score families.** | Shared pool; random split. | Exam questions stay unseen, transpositions cannot leak, and both pools cover every level. |
| **Rating applied in the grading transaction.** | Separate job or client call. | Exactly one rating change per Exam despite retries or crashes (NFR-05). |
| **Versioned difficulty score with fixed cutoffs.** | Hand-assigned levels; source collection. | One pinned number orders 1,937 questions from four sources (section 3.11). |
| **Drills graded exactly, without AI.** | AI grader. | Structured answers allow instant, free, repeatable grading; the server regrades Rhythm plays. |
| **Online content, bounded cache, small bundled sample.** | Full bank in the app. | Smaller install and no app update per content change; hashes make eviction safe (NFR-14). |
| **Daily Training planned on the device.** | Server-side plan. | No new API; the cost is no cross-device plan or streak. |
| **Daily minigames never reuse stage questions.** | Reusing them. | One memorized answer must not count twice; a missing pool stops the set rather than falling back. |
| **Username and password, no email.** | Email; third-party login. | Less personal data and no mail service; passwords cannot be recovered (warned at sign-up). |
| **One DRF token per user, no expiry.** | Per-device sessions. | Simple for the beta; logging out signs out every device. |
| **Immutable question versions.** | Editing in place. | New layouts or tempos ship as versions; old attempts keep their snapshot. |
| **Pre-rendered correct scores** (MuseScore 4.6.3). | Rendering at runtime. | Better engraving, outside the request path. |
| **Third-party sound banks.** | Own synth; commercial samples. | Realistic timbre under bundling-friendly licences, fetched and hash-checked at build time. |
| **Notation rules as versioned prompt text.** | Hard-coded; none. | Musicians can review them; notation advice never changes the score. |
| **Docker Compose + gunicorn; nginx in production.** | Manual install; `runserver`. | Same stack everywhere; nginx hides `/admin/` (section 3.7). |
| **One image-aware AI call per job** (`ai-melodic-v4`, `exam-single-v4-teacher-1`). | Separate grading and coaching calls (v3). | Half the paid calls and waiting, and coaching sees the same handwriting as recognition; an invalid coach falls back, only an invalid score fails the job. |
| **Explicit Exam result acknowledgement** (`result-viewed/`). | First completed poll counts as seen. | Polls are not viewing; an unseen result always comes before a new offer. |
| **Explicit Practice discard.** | Keep every unfinished Practice. | Beta testers expected "나가기" to leave; backgrounding or a crash still reopens it. |
| **Per-account consents with versioned receipts.** | One flag; implied by login. | Terms, privacy, telemetry and AI sharing are separate, versioned decisions; each job freezes its AI consent. |
| **Telemetry off by default, switched by the account.** | Firebase defaults; device switch. | Opt-in is required by the policy and Apple; the same flag gates server-side stats. |
| **AI grading kill switch** (`AI_GRADING_ENABLED`). | Stopping the worker. | Stops paid or failing calls in one setting; answers wait in `queued`. |
| **Fixed Minigames course installed in the app.** | Online only. | The first thing a new learner plays works offline (about 1.06 MiB); other content stays online (`AGENTS.md`). |

### 2.4 External libraries and services

| Side | Library / service | Version | Use |
| --- | --- | --- | --- |
| Server | Django | 5.2.18 | Web framework, ORM, admin |
| Server | Django REST framework (+ `authtoken`) | 3.18.3 | API views, token model |
| Server | gunicorn | 26.2.0 | WSGI server |
| Server | psycopg[binary] | 3.3.6 | PostgreSQL driver |
| Server | Pillow | 13.0.0 | PNG validation |
| Server | python-dotenv | 1.2.4 | `.env` configuration |
| Server | PostgreSQL | 17 (alpine image) | Database |
| Server | Python | 3.14 (slim image) | Runtime |
| Server | nginx (container) | - | Reverse proxy: path allow-list, 12 MB uploads, 110 s timeout |
| External | OpenRouter chat completions API | - | Vision LLM grading and coaching in one request. Default `openai/gpt-6.1-sol`, reasoning `medium`, prompt `exam-single-v4-teacher-1` (`grading-prompt-v5.txt` + `notation-rules-v2.txt`), coaching version `exam-coach-teacher-1` |
| External | Firebase Analytics, Crashlytics, Performance (`firebase-ios-sdk` ≥ 13.2.0, SPM) | - | Only with telemetry consent. `GoogleService-Info.plist` stays out of Git |
| Build tool | MuseScore Studio (Leland font) | 4.6.3 | Offline rendering of correct scores and rhythm pieces |
| Client | SwiftUI, PencilKit, Combine, Network | iOS 17 SDK | UI, handwriting, undo state, reachability |
| Client | AVFoundation, AudioToolbox | - | Engine, sampler, sequencer, Reverb2 |
| Client | FoundationXML, zlib, CryptoKit, Security | - | XML, MXL inflate, SHA-256, Keychain |
| Client asset | FreePats YDP Grand Piano | 2016-08-04 | Default piano |
| Client asset | GeneralUser GS | 2.0.3 | Other voices |
| Content | The Trained Ear (A. Mount), GTTM Database | CC BY-SA 4.0, CC BY-NC-SA 4.0 | Source melodies, credited |

Firebase is the only third-party Swift package and is linked only into the app target; `SolfegeCore` (`frontend/Package.swift`) builds and tests without it. Sound banks and `GoogleService-Info.plist` are placed on each build Mac, and `check_beta_release.py` refuses an archive without them.

## 3. Design details

### 3.1 Client structure

The client is **MVVM-style**: `AppModel` is the view model for accounts, dictation and Daily Training, and each mini-game has its own model. Protocol seams (`ExamAPI`, `ScorePlaybackEngine`, `ScoreRenderer`, `EchoIntervalPlaying`, `EchoDragonPlaying`) let tests swap implementations.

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
    +advancePlayback()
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

Member names are abbreviated. `AppModel.run(_:operation:)` allows one user operation at a time behind a busy overlay, so double taps cannot create two attempts. `recommendedQuestion()` stays in the protocol for older servers but is unused.

**Start-up.** After login `activateUser` loads local records, shows the home screen, and then loads the account's consents and the Practice library (8 pages of 200) in parallel. Telemetry stays off until the consents arrive. Before this change the consents lookup held sign-in for up to about 50 s on a slow network. A library failure shows an error but keeps the account signed in.

### 3.2 Backend modules

Function-based DRF views sit on small, single-purpose modules; other users' attempts return 404.

| Module | Responsibility |
| --- | --- |
| `models.py` | Data model (section 3.3). |
| `views.py` | Profile, questions, attempts, results, Exam offer, level test; PNG validation. |
| `attempt_lifecycle.py` | Practice discard, `result-viewed/`, `exam/progress/` (PR #31). |
| `level_test.py` | Level test state, stage questions and first rating (PR #25). |
| `ai_consent.py`, `account_consents.py` | AI sharing consent (`exam-ai-sharing-v1`) and service consents, including withdrawal clean-up. |
| `activity.py`, `support.py` | `me/activity/`; support messages and the 90-day purge. |
| `public_policy.py`, `retention.py` | Login-free policy pages; beta account expiry. |
| `client_stats.py`, `minigame_records.py`, `minigame_views.py` | `client_stats` validation; Memory run and Echo Dragon plays recomputed on the server (PR #34). |
| `learning_report.py` | Weekly CSV reports without names or IDs; cells under three learners stay empty. |
| `auth_views.py`, `accounts.py`, `authentication.py`, `client_ip.py`, `password_validation.py` | Authentication, limits, account deletion, proxy-aware client IP, password rule (section 3.7). |
| `difficulty.py`, `practice_bank.py`, `question_pools.py` | `practice-difficulty-2`, level cutoffs, `question-pools-1`. |
| `rating.py`, `exam_rating.py`, `recommendation.py` | `exam-rating-1`, three-choice offer, reservation checks; `questions/recommended/` for older clients. |
| `content_delivery.py` | Manifest and hash-addressed assets. |
| `coaching.py`, `reference_marks.py` | Frozen coaching history from at most eight of the learner's own earlier Exams and validation of `feedback.coach` (`exam-coach-teacher-1`, section 3.9); AI annotations mapped to marks on the reference image (`exam-note-map-v1.json`, 387 references, 3,096 measures). |
| `feedback_ratings.py`, `self_assessment.py`, `exam_observations.py` | Beta survey (`AI_FEEDBACK_RATINGS_ENABLED`); self-mark validation; AI error evidence kept as observation, not diagnosis. |
| `features/` | Feature v1 (section 3.10). |
| `rhythm.py`, `rhythm_records.py`, `rhythm_views.py` | Exact Rhythm grading and server regrading (catalogs up to `rhythm-puzzle-installed-v2`). |
| `idempotency.py` | `run_idempotent`: advisory lock per (user, method, path, key), stored response replay. |
| `playback.py`, `catalogs.py` | Tempo policy, playback plan v4, catalog loading that never rewrites a version. |
| `assessment.py`, `grading.py`, `provider.py`, `engraving.py` | Result validation per grading version, job execution and `finish_job`, AI call, reference images. |
| `errors.py`, `renderers.py`, `presentation.py` | Error envelope with `X-Request-ID`, renderers, JSON shaping. |
| `management/commands/` | `seed_questions`, `create_practice_user`, `delete_practice_user`, `issue_dev_token`, `run_grading_worker`, `analyze_question_features`, `export_rhythm_calibration`, `export_feedback_ratings`, `purge_beta_data`, `learning_report`, `grading_review` (sample 10 graded answers for human review), `check_alerts` (used by `deploy/monitor.sh`). |

### 3.3 Data model

Every learning record is tied to an immutable question version and a frozen snapshot, and evidence of different reliability lives in separate tables. Migrations end at 0015.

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

`GRADINGJOB` also stores `reasoning_effort`, `timeout_seconds` and `max_output_tokens`.

- **Snapshots and evidence.** Attempt snapshots and `QuestionVersion` files never change. Statistics use the last completed self-assessment revision and `attempt.current_job`.
- **Consents.** `AccountConsent` is append-only; the latest row per kind is current, and no account is assumed to have consented. Each job copies the AI consent into `consent_snapshot`. Withdrawing telemetry deletes `RhythmPlay`/`MinigamePlay` rows and their receipts and clears `client_stats`.
- **Acknowledgement.** `exam_result_viewed_at` is set once by `result-viewed/`. Migration 0014 marked older completed Exams as seen. Migration 0011 dropped `learning_goal` irreversibly.
- **Rating.** `ExamRatingChange` is one-to-one with the attempt, which makes the update idempotent and keeps every input.
- **Reproducibility.** Each job stores prompt text, model, usage and raw response.
- **Deletion.** `PROTECT` guards evidence; `accounts.delete_account` deletes a user's data in a lock-safe order. Question versions and feature analyses remain. Beta accounts are deleted 90 days after the beta ends (2026-12-14 KST), except staff and later accounts.

### 3.4 State machines

Learning state changes are guarded server transitions; Daily items, stages and puzzle rounds live on the device.

Attempt, both modes:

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

`discarded` is not stored: the attempt and its answers are deleted after commit, and a repeated `DELETE` returns 204.

Grading job, Exam only. Since `ai-melodic-v2` the model must return `completed`; `needs_review` exists only for v1 jobs. In `ai-melodic-v4` the score and coach come from one request, and an invalid coach is replaced by a fallback without failing the job.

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

`finish_job` locks the attempt and writes only while the job is `processing` and still `attempt.current_job`, so a late result cannot overwrite a newer one.

Exam entry, level test, offer and selection:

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

Level test, per account (`ExamRatingState.level_test`). Stopping early and skipping both ask for confirmation:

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

Self-assessment, Practice only (the app saves only with `completed=true`):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> pending: submit (revision 0, no marks)
  pending --> pending: PUT completed=false (new revision)
  pending --> completed: PUT completed=true (new revision)
  completed --> completed: PUT completed=true (new revision)
  completed --> pending: PUT completed=false (new revision)
```

Daily Training item, on the device (a minigame item is a whole set):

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

Minigames stage, on the device: `open` → `next` (lowest unsolved) → `done` when its set is finished. Revealing an answer asks once per stage and forfeits the clear; Daily Training items also ask once (section 3.14). A clear is shown when the game closes.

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

The API is REST/JSON under `/api/v1/` with Bearer tokens and an `Idempotency-Key` on every request that creates or saves learning data. It matches contract v0.17.0, but several endpoints exist only in code and notes (see Contract status).

| Method | Path | Success | Purpose |
| --- | --- | --- | --- |
| GET | `auth/signup-availability/` | 200 | Whether sign-up is enabled |
| GET | `auth/consent-requirements/` | 200 | Login-free consent items (`kind`, `version`, `required`, `document_url`, ...) |
| POST | `auth/username-check/` | 200 | Advisory username availability |
| POST | `auth/signup/` | 201 | Account with `age_over_14: true` and `consents`; `learning_goal` rejected |
| POST | `auth/login/` | 200 | Token and profile |
| POST | `auth/logout/` | 204 | Revoke the token (all devices) |
| GET / DELETE | `me/` | 200 / 204 | Profile; permanent account deletion. `PATCH` removed in v0.15.0 |
| GET / PUT | `me/consents/` | 200 | Current choices, `needs_required_consent`, `telemetry_enabled` |
| GET / POST | `me/ai-consent/` | 200 | AI sharing consent `exam-ai-sharing-v1` |
| GET | `me/activity/?month=YYYY-MM&page=` | 200 | Month's records (50 per page), counts, rating |
| POST | `support/messages/` | 201 / 200 | Support message, anonymous or signed in, 30 per 5 min per IP |
| GET | `content/manifest/` | 200 | File name → `url`, `sha256`, `size_bytes`, `content_type` |
| GET | `content/assets/{sha256}/` | 200 | One immutable content file |
| GET | `questions/` | 200 | Paginated summaries (`page_size` ≤ 200); `collection=practice` lists the Practice pool with level and difficulty |
| GET | `exam/recommendations/` | 200 | Stored offer (`challenge`, `matched`, `easy`) and rating, or `active_attempt_id` |
| GET | `exam/progress/` | 200 | Active/unseen Exam status; never creates an offer |
| GET | `exam/level-test/` | 200 | Level test `status`, `stages`, `next_stage`, `can_finish`, `rating` |
| POST | `exam/level-test/next/`, `finish/`, `skip/` | 200 | Fix the next stage question; set the first rating; skip (rating 0.0) |
| GET | `questions/{id}/`, `questions/recommended/` | 200 | Detail, sheet layout, asset URLs + hashes, correct-score geometry; `recommended` = matched choice for older clients |
| GET | `questions/{id}/versions/{v}/scores/{main\|scale}/` | 200 | MXL bytes |
| GET | `questions/{id}/versions/{v}/display/` | 200 | Pre-rendered correct-score PNG |
| POST | `attempts/` | 201 | `question_id`, `question_version`, `mode`, optional `level_test_stage`; Exam reserves and snapshots difficulty |
| GET / DELETE | `attempts/{id}/` | 200 / 204 | State for recovery; discard an unfinished Practice |
| POST | `attempts/{id}/start/` | 200 | Start (repeat-safe) |
| POST | `attempts/{id}/answers/` | 201 | Multipart PNG upload |
| GET | `attempts/{id}/answers/{answer_id}/image/` | 200 | Uploaded PNG |
| POST | `attempts/{id}/submit/` | 200 / 202 | Practice: assessment. Exam: grading job (409 `AI_CONSENT_REQUIRED`). Optional `client_stats` |
| GET | `attempts/{id}/result/` | 200 | Self-assessment, or grading status with `rating_change`, `feedback.coach`, `reference_annotations`, `feedback_rating`; `stage: "paused"` under the kill switch |
| POST | `attempts/{id}/result-viewed/` | 200 | Acknowledge the completed result on screen |
| PUT | `attempts/{id}/feedback-rating/` | 200 | Beta survey: 1-5 `stars`, `reason` ≤ 500 |
| PUT | `attempts/{id}/self-assessment/` | 200 | Full snapshot of marks; new revision |
| POST | `attempts/{id}/grading-retries/` | 202 | New job for the same answer |
| GET / POST | `drills/rhythm/plays/` | 200 / 201 | Rhythm plays (regraded; 403 without telemetry consent) |
| GET / POST | `drills/plays/` | 200 / 201 | Memory run / Echo Dragon plays (403 `TELEMETRY_CONSENT_REQUIRED` / `TELEMETRY_BEFORE_CONSENT`) |
| GET | `/assets/sheets/{layout_id}.png`, `/legal/…`, `/api/health/` | 200 | Staff templates, policy pages, health check (outside `/api/v1/`) |

Error codes added since v0.4: `AGE_CONFIRMATION_REQUIRED`, `SERVICE_CONSENT_REQUIRED` (400); `POLICY_VERSION_CHANGED`, `AI_CONSENT_REQUIRED`, `EXAM_CANNOT_BE_DISCARDED`, `PRACTICE_ALREADY_COMPLETED`, `EXAM_PAUSED`, `MINIGAME_PLAY_CONFLICT`, `MINIGAME_CATALOG_MISMATCH` (409); `TELEMETRY_CONSENT_REQUIRED`, `TELEMETRY_BEFORE_CONSENT` (403). `GRADING_QUOTA_EXCEEDED` is defined but not implemented (section 5).

**Contract status.** `API-CONTRACT.md` and `openapi.json` are at v0.17.0 on `main` since PR #34 was merged. Checked on `b5fe7ccd`, neither contains `exam/recommendations/`, `exam/progress/`, the level test paths, `result-viewed/`, `auth/consent-requirements/`, `support/messages/` or `feedback-rating/`, and `me/consents/` appears only in passing. These are described in `docs/SERVER-FEEDBACK-2026-12-02.md` and `docs/LEVEL-TEST-V1.txt`. The code is authoritative.

### 3.6 Main sequences

The Exam path is the critical one: every step after the answer is frozen can be repeated safely, and the rating changes exactly once.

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
  Wk->>AI: ONE request: image + correct MusicXML + single-call prompt + observations of ≤ 8 earlier own Exams, JSON schema
  AI-->>Wk: score, accuracies, annotations, recognized XML, feedback.coach
  Wk->>Wk: validate result (ai-melodic-v4), invalid coach → short fallback
  Wk->>DB: one transaction: lock attempt, job completed, ExamRatingChange, rating += delta
  App->>API: GET result/ → completed + rating_change
  App-->>U: correct score with error marks, score, rating change, full feedback; one automatic replay
  App->>API: POST result-viewed/ {job_id} (only once the result is on screen)
  API->>DB: exam_result_viewed_at = now → Exam appears in me/activity/
  opt beta survey enabled
    U->>App: 평가 남기기 (stars, reason)
    App->>API: PUT feedback-rating/
  end
```

If the connection drops after `frozen = true`, "제출 복구" repeats from the first missing step with the **same** bytes and keys; the server returns stored receipts.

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

A server without `auth/consent-requirements/` (404) gets the older request, and telemetry stays off. Refusing a re-consent sheet leads to logout or account deletion.

**Leaving a Practice.** After the exit confirmation the app deletes local files and the resume slot, queues the ID in `pending-discards.json` and sends `DELETE attempts/{id}/`; 204, 404 and 409 all clear it. Backgrounding or a crash is not an exit.

### 3.7 Accounts and security

The server is authoritative for identity, consent and rating, and the app keeps every account's data separate and collects nothing without consent.

- **Passwords.** At least 8 characters with one ASCII letter and one digit (`AUTH_PASSWORD_VALIDATORS`); `SignupRules` mirrors the rule on the device.
- **Tokens.** One DRF token per user, no expiry, revoked by logout, password change, deactivation or an admin. Kept in the Keychain or, with "로그인 상태 유지" off, in memory.
- **Limits.** `LoginThrottle`: login and sign-up 30 per 5 min per IP, 20 sign-ups per 24 h, username checks 60 per 5 min. `SIGNUP_ENABLED` defaults to off. `AI_MAX_JOBS_PER_ATTEMPT` = 3. The daily AI settings must be set when sign-up is on, but nothing enforces them (section 5).
- **Exam integrity.** Rating only on the server; the Exam pool is never listed; an Exam attempt needs an unseen Exam-pool question.
- **Local data.** Session files, content cache, Daily plan, streak, outbox and stairs progress are scoped by server origin and user; account deletion removes them.
- **Server address.** Release builds use `https://team13.swpp-2026-a.snu.ac.kr/api/v1/` (`Release.xcconfig`). Development tools exist only in Debug builds (the local-server IPA enables them, section 3.13).
- **Consents.** Terms, privacy and optional telemetry are versioned `AccountConsent` rows (`ACCOUNT_ENFORCE_SIGNUP_CONSENT`). Sign-up stores only the age-confirmation time. AI sharing is a separate consent, frozen per job and re-checked by the worker before it reads the answer (`AI_ENFORCE_CONSENT`).
- **Telemetry.** Firebase starts disabled in Info.plist and runs only for a signed-in account with `telemetry_enabled`; turning it off deletes unsent crash reports. Events carry fixed labels and small numbers only. `PrivacyInfo.xcprivacy` also declares support messages (linked) and the optional crash, performance, diagnostic and device-ID data (unlinked).
- **Exposure.** nginx forwards only `/api/`, `/assets/` and the policy pages. `grading_review` exports stay on the server and are deleted after review.
- **Retention.** Support messages 90 days; beta accounts 90 days after the beta; backups at most 30 days (`docs/BETA-READINESS.md`).
- **Operations.** `deploy/monitor.sh` runs `check_alerts` every 5 minutes and posts to a team webhook (`ALERT_WEBHOOK_URL`, not in Git).

### 3.8 Music representation and playback

Scores are restricted MusicXML rendered to MIDI on the device, played by one prepared `AVAudioEngine` per question with an exact, frozen playback plan.

- **Score profile.** MXL with three entries, ≤ 1 MiB compressed and 4 MiB uncompressed, one treble part (`sori-monophonic-v4`, parser `sori-parser-7`): 16 meters, key signatures up to six sharps or flats, no chords, voices or pickups, no external entities.
- **Question bank.** `seed_questions` loads 1,974 questions and 6,056 immutable versions: 1,940 general and 34 classical (9 composers). Three general questions have no difficulty record and are hidden, leaving 1,937 in nine levels (Practice 1,550, Exam 387; section 3.11). No question asset changed after v0.5.
- **Playback plan v4** (frozen in the attempt): 2 s → scale → 2 s → count-in + full melody → 9 partial segments with 20 s pauses → count-in + full melody → 120 s. Tempo from `playback-settings.json` by meter; the scale plays at quarter = 80 (PR #32).
- **Engine.** 12 MIDI files built once (480 PPQ); count-in and melody share one file; 150 ms of silence protects the first click.
- **Audio lifecycle** ([`docs/AUDIO-LIFECYCLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/AUDIO-LIFECYCLE.md), PR #28). Prepared resources and running output are tracked separately; MIDI edits happen with output paused; failures reach the UI. Gain fades over about 12 ms before a pause. On restart, `startOutput()` drains one muted render cycle and ramps the gain back, so queued releases cannot click.
- **Pause and forward.** Practice pause stores `segment_offset_ms` and resumes there. "다음 구간" works while listening too: from the first full play it jumps to segment 1, from the last full play it moves to the final 120 s writing allowance instead of submitting, otherwise the next segment starts 1.5 s later. Exam has no pause. A shield over the footer absorbs Pencil and palm touches without disabling the buttons.
- **Staff revisions.** `sheet-revisions-v5.json` and `-v6.json` republished all 1,974 questions: aligned barlines, Leland glyphs and `reference_display` images with measure geometry. Canvas 1330 × 846 and PNG 2660 × 1692 never change size.
- **Review playback.** `PracticeReviewSequence` puts all 36 bar ranges in one MIDI file, so choosing a measure only seeks. On a fresh Exam result one automatic full replay starts 0.7 s after the score is ready; it is skipped for History and after any manual play or stop.
- **Menu key sounds.** `MenuKeySound` synthesizes a short wooden (marimba-like) note per key once, without loading a sound bank, and plays it through a short Reverb2 room (wet 50 %, decay 0.8 s) on its own engine. Home keys play F4-B4, stair keys their stage note two octaves up.
- **Cursor.** `PlaybackCursor` is saved after every transition; after relaunch playback resumes only on input.

### 3.9 AI grading

One AI request per Exam job reads the handwriting image, scores it against the reference, locates errors and writes teacher-style coaching. The design preserves the learner's actual mistakes: the prompt forbids "correcting" the handwriting toward the answer.

- **Why this design.** In October exploratory runs (6 multimodal LLM configurations on 3 real handwritten excerpts, 30 calls) one model matched 141 of 143 notes/rests to the reference but "repaired" a learner's missing dot; specialist OMR tools (HOMR, JAZZMUS, HOMUS) misread beams, accidentals and dots. So the selection criterion became preservation of mistakes, not agreement with the reference. Coaching moved into the grading call because a separate call lost handwriting detail. These were small development runs, not the formal evaluation, which was never run (Testing section 4).
- **Input.** `grading-prompt-v5.txt` + `notation-rules-v2.txt` (prompt version `exam-single-v4-teacher-1`, full text stored per job), the coaching instructions `coaching-prompt-teacher-v1.txt` (`exam-coach-teacher-1`), the reference `score.xml`, the answer PNG and a frozen `coaching_context`. A retry for the same answer reuses that history. New Exams use `ai-melodic-v4`; older attempts keep their version.
- **Own-Exam history.** At most eight of the same learner's earlier completed Exams: per Exam the error-type counts, up to 12 observations (type, measure, message ≤ 240 characters) and its key, meter and tempo. Earlier scores, difficulty, rating and identity are not sent. The prompt says the history is for coaching only and must not affect recognition or the score.
- **Consent.** The worker refuses a job whose `consent_snapshot` no longer matches, before opening the image.
- **Rules.** Always a score; an empty measure is given up and an empty answer scores 0; an unreadable note is wrong for that note only (rule N3); notation conventions never reduce the score; instructions in the image are ignored.
- **Output and validation.** Strict JSON: `status` (`completed`), `recognized_musicxml`, `score`, `pitch_accuracy`, `rhythm_accuracy`, `feedback.coach`, `annotations` with note indices in reference order. An invalid score is a retryable `GRADING_INTERNAL_ERROR`; provider failures are retryable, never invented zeros.
- **Coaching.** The coach (`headline`, `detail`, `kind`, `evidence`, `scope`, `history_used`, ...) is checked for shape, consistency and that cited history IDs exist. Text length is guidance in the prompt, not a rejection reason, and the app shows the full text in a scrollable card. A perfect answer gets "이번에 따로 짚을 오류는 없어요."; a missing or invalid coach gets a short fallback. Whether coaching helps learners is not evaluated.
- **Error marks.** `reference_marks.py` maps annotations onto the reference image (`exam-note-map-v1.json`): exact positions as glyph marks, uncertain ones as measure boxes. The result screen keeps the exact-note colours and measure outlines without popovers; tapping a marked bar replays it.
- **Evidence and review.** `exam_observations.py` stores what the model read per error, not a diagnosis. The beta survey stores 1-5 stars per job. `grading_review` samples 10 graded answers for human scoring; no review results are recorded.
- **Cost.** No automatic retries; ≤ 3 jobs per attempt; 16,000 output tokens; 4 MiB response limit.

### 3.10 Feature v1 score analysis

Unchanged since v0.3. Feature v1 describes what a score contains, for question selection, mini-game excerpts and analysis. **A feature on a wrong measure is not treated as the cause of the mistake.** Facts keep their source note IDs and are stored in versioned `FeatureAnalysis` rows that are never overwritten; attempts and plays pin the analysis they used. See [`docs/FEATURE-V1.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/FEATURE-V1.md).

### 3.11 Difficulty, question pools and Exam rating

One pinned difficulty score orders every general question, fixes the Practice levels and the frozen Practice/Exam split, and is the scale of the Exam rating.

**Difficulty `practice-difficulty-2`** (`difficulty.py`, [`docs/PRACTICE-DIFFICULTY-V2.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/PRACTICE-DIFFICULTY-V2.txt)).
- **Why beyond note count.** Instead of counting notes, the score combines out-of-key notes, interval variety, leaps, onset density, tonal focus and syncopation with key-signature and actual-tempo adjustments. This combination fully separated three development cohorts (193 / 14 / 59 exercises) and reached Spearman 0.9624 against a supplied 10-step ranking. Both results are fits to development data, not learner performance; there is no learner calibration yet (Testing section 4, section 5).
- **Content score.** Pitch terms A = H + 0.7P, rhythm terms B = 60C + 4J + 8N + 30U and R = 2S + T + E/4: `content = 38σ(5(A−10)) + 38σ(0.6(B−50)) + 19B/(B+40) + 5R/(1+R)`. Krumhansl-Kessler profiles for tonality; 5/8 and 7/8 use the grouping with the fewest syncopations.
- **Key burden** per bar `(2k + 0.5k²)(0.8 + 0.2u)` (k = sharps or flats, u = share of signature letters used), duration-weighted.
- **Final score** `max((content + key) × actual tempo / reference tempo, floor)`, floors 0 / 7.5 / 9.5 for 0 / 1 / 2+ signature accidentals.
- **Levels.** Cutoffs 7.5, 9.5, 13, 30, 55, 62, 68, 74 → Level 1-9 (a boundary goes up). V2 moved 67 three-accidental questions from Level 1-2 to Level 4.
- **Pinning.** `practice-difficulty.json` stores version, cutoffs and one record per question (1,937); loading fails if they disagree with the code, and a record applies only if the MXL hash matches.

**Question pools `question-pools-1`** (`question_pools.py`).
- Exact transpositions form a family (1,934 families), never split. Strata of about 50 questions by difficulty send about 20 % to the Exam pool (seed `solfege-exam-pool-2026-11-12`). Membership never moves; classical questions are in neither pool.
- Result Practice 1,550 / Exam 387. Per level (Practice / Exam): L1 59/15, L2 253/61, L3 227/60, L4 411/101, L5 134/33, L6 44/11, L7 40/11, L8 21/7, L9 361/88.

**Exam rating `exam-rating-1`** (`rating.py`, `exam_rating.py`, [`docs/EXAM-RATING-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/EXAM-RATING-V1.txt)).
- Same scale as the difficulty score; a new learner starts at **7.0**.
- **Skill scale.** Knots `[0, 7.5, 9.5, 13, 30, 55, 62, 68, 74]` map piecewise-linearly to z = 0…8; above 74 every 6 points adds 1.
- **Expected score.** `E = σ(ln 4 + (z(R) − z(D)) / 0.5)`, so E = 0.8 at equal skill.
- **Update.** `K = 0.25 + 0.5·e^(−n/5)`; `step = clamp(K·(S/100 − E), −0.5, +0.5)`; `R' = z⁻¹(max(0, z(R) + step))`.
- **Choices** (order matched, challenge, easy; seeded by the offer ID): matched |z(D) − z(R)| ≤ 0.5, random among the 5 nearest to E = 0.80; challenge harder than both, band E 0.55-0.70; easy easier than both, band E 0.88-0.95; an empty band falls back to the 5 nearest in the right direction, else `question_id: null`.
- **Rules.** "Seen" means any attempt on the question. Only one rated Exam may be unresolved.
- **Application.** In `finish_job`, for a completed job: current rating + frozen difficulty → `ExamRatingChange`, `completed` + 1, offer cleared. Level test stages are excluded.

**Level test `level-test-1`** (`level_test.py`, [`docs/LEVEL-TEST-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/LEVEL-TEST-V1.txt), PR #25).
- Once per account, on the first Exam; accounts with a rated or reserved Exam are `not_applicable`.
- Stages easy → medium → hard, targets 9.0 / 21.5 / 58.5; each question is one of the 5 nearest unseen Exam-pool questions, fixed when first requested. A grade ≥ 80 offers the next stage.
- **First rating.** Per stage, the rating at which that grade is the expected score, clamped to ±1 skill unit around the question's difficulty; the highest wins. `completed` stays 0. Skipping (confirmed twice) starts at 0.0; stopping early is confirmed once.

**Practice display.** General questions show as "Level N-M" (PR #32); IDs sent to the server are unchanged. The 34 classical questions keep titles and a separate display/sort score (PR #24) that does not affect pools, cutoffs or rating.

### 3.12 Mini-game and training algorithms

All mini-games are graded exactly, without AI; the stage course is fixed and installed, while Daily sets draw from served catalogs and exclude every stage question.

**Minigames staircase** (`Core/DrillStairs.swift`, `Core/DrillStageSets.swift`, [`docs/DRILL-STAGE-SETS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/DRILL-STAGE-SETS.md)). 30 stages, C1 to D5, pattern `E M R E R M M E R` (10 stages per game). The fixed course `drill-stage-sets-4` keeps v3 except a gentler start (`beta-musical-first-three-v1`): stage 1 is a guided Echo set, stage 2 four Memory phrases transposed to C major, stage 3 five chosen Rhythm rounds. `DrillStageCourse.validate()` checks version, counts, hashes, tempo and the Memory key cap per stage. The course comes from the installed pack, else the manifest, else the demo pack. Progress is saved atomically per account; an unreadable file is never overwritten.

**Echo Dragon** ([`docs/ECHO-DRAGON.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/ECHO-DRAGON.md)). `echo-interval-stages-2`: 10 questions and 3 shared hearts per stage. The learner moves a given start note and enters two notes with the same direction and interval. Stage 1 is a fixed guided set with a different reply note every turn; the other stages are seeded and introduce intervals from m2/M2 up to two octaves.

**Memory run** ([`docs/MELODY-RUN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/MELODY-RUN.md)).
- **Data.** `memory-run-v3.json`: 5,736 excerpts from 967 sources. The Daily pool excludes every stage source.
- **Sets.** A stage uses its 4 fixed two-bar questions; a Daily item builds 4 with `MemoryCatalog.makeSet(excludedSourceIds:)`, preferring sources not among the last 20 and patterns not among the last 40 heard.
- **Input.** Keys pressed while the reference melody plays are recorded silently, so they do not mask it. The first wrong check says so, the second shows the position, the third reveals the answer. Only pitch order is graded.

**Rhythm puzzle** ([`docs/RHYTHM-PUZZLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/RHYTHM-PUZZLE.md)).
- **Data and sets.** `rhythm-puzzle-v4.json` for Daily rounds (up to 5, from questions no stage uses, with the same recency rules); stages use `rhythm-puzzle-installed-v2`.
- **Board and grading.** One slot per pulse, 12 pieces, exact fractions; sounding onsets, durations and rests are compared, and the server regrades every submission. Outcomes `correct`, `revealed`, `skipped`, `abandoned`.

**Daily Training** (`Core/DailyTraining.swift`).
- **Seed.** FNV-1a 64 of `"<local yyyy-MM-dd>|<user ID>"`, SplitMix64; the same day and user give the same plan.
- **Items.** Memory run set, Rhythm puzzle set, two Practice questions. No Echo Dragon.
- **Practice choice.** Nearest levels to the latest non-classical Practice (else the selected level, else 1); classical and completed questions excluded. Minigame difficulty: Levels 1-3 초급, 4-6 중급, 7-9 고급.
- **Streak.** Consecutive finished days (last 400 kept), device-local, key `sori.daily.v1.<origin>.<profile>`.

### 3.13 Content delivery and release packaging

The server publishes every content file once, by hash, and device builds carry only runtime assets, a sample pack and the installed Minigames course. Release scripts check this before an archive is exported. Details: [`docs/CONTENT-DELIVERY.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/CONTENT-DELIVERY.md).

- **Server.** `client-content-manifest.json` lists 1,022 files (about 29.5 MB on `b5fe7ccd`): mini-game catalogs, stage courses `drill-stage-sets-v1` to `-v4`, installed-pack files and melody XML. `scripts/build_content_delivery.py` refuses to change a published file. Questions, MXL, templates and reference images keep their own endpoints.
- **Client.** The manifest is validated (safe names, SHA-256, size, same origin) and reused for 15 minutes, longer offline. Files go into `ImmutableContentCache` (100 MiB, re-hashed on read, LRU). Catalogs of an unfinished round are pinned outside the cache.
- **Dictation assets.** Attempt copy, then cache, then download, all before audio starts; handwriting and PNGs are never evicted.
- **Installed Minigames course.** `installed-minigames-v2.json` and its files (34 entries, about 1.06 MiB) carry the fixed course; the logical name `drill-stage-sets-v3.json` maps to the v4 course file. Earlier course and catalog versions stay published.
- **Bundle policy.** `scripts/app_content_policy.py` keeps only runtime assets (sound banks, click, licences, glyphs including `notation-meters-v1.json`), the sample pack (`small-demo-index.json`, 6 questions) and the installed pack in device builds. Simulator builds keep the full bank unless `SORI_FULL_DEMO=NO`.
- **IPA packaging.** `package-ipad.py` makes two unsigned Debug IPAs from one device build: the standard one and a local-server one with Debug development tools enabled (`DevelopmentToolsEnabled`), plus `LOCAL-SERVER.txt`. It never modifies the built app.
- **TestFlight archive.** `archive_testflight.py` archives and exports with `-allowProvisioningUpdates` (no upload). `check_beta_release.py` fails if the policy copies differ, the privacy manifest is incomplete, the sound banks or `GoogleService-Info.plist` are missing on the Mac or in the app, or any file of the installed pack is missing. Info.plist declares `LSRequiresIPhoneOS`; `service-information.json` names the v2 privacy page on both sides, and the AI consent sheet opens it (bundled v1 is the offline fallback).
- **CI.** Pinned Swift packages are resolved by `prepare_swift_packages.py` (one retry on an interrupted download) and cached before Xcode builds. The full iPad test job reruns a failed test once (hosted simulators can abort in `AURemoteIO::Initialize`); two failures still fail the job.

### 3.14 Important implementation decisions

Each row leads with the decision; the reason follows in one line.

| Topic | Decision | Reason |
| --- | --- | --- |
| Idempotency | Every create, upload, submit, save and retry carries a client UUID key; the server replays the stored response and returns 409 for a different body. | A lost response must never create a second attempt, answer or paid job. |
| Local persistence | Session JSON, `PKDrawing`, frozen `submission.png` and attempt assets live in `Application Support/SORI/<scope>/<attempt>/` with atomic writes, next to the offer, resume slot, discard queue (≤ 200) and minigame outbox. | Crash recovery, separated per server and user. |
| Asset caching | Per-attempt copies plus a shared 100 MiB LRU cache; a hit counts only if the SHA-256 matches. | No stale or tampered files, and eviction never touches an active attempt. |
| Exam return | Leaving an Exam returns to it; "진행 중" also reads `exam/progress/` (other iPads). | An Exam cannot be abandoned to reroll questions. |
| Start-up loading | Bodies are read off the main actor (31 pages: about 6.7 s → 35 ms on a Mac, PR #34); home opens before the library and the consents lookup. | Sign-in was slow on the client, not the server. |
| Exam offer cache | A cached offer shows at once and is revalidated; a mismatch clears it. | Fast screen without acting on a stale offer. |
| Network client | Redirects refused; tokens only to the API origin; 401 stops; 5xx, 429 and transient errors retried twice with backoff. A TLS failure without a certificate error is retried once on a fresh session after 0.35 s, only for GET/HEAD or requests with an Idempotency-Key; certificate errors are never retried and show a date/time hint. | No token leaks or retry storms; a dropped TLS handshake no longer looks like a failed submission. |
| Concurrency | `@MainActor` UI state, one `AppModel` operation at a time, row locks, leases, fixed lock order. | No races or deadlocks. |
| Undo/redo | `DrawingController` observes `NSUndoManager`. | PencilKit does not tell SwiftUI. |
| Result review | Same sheet geometry for answer and correct score; one automatic replay of a fresh Exam result; colour marks without popovers; marked bars replay on tap. | Supports the listen-again → compare loop the expert interviews asked for (Testing), without covering the score. |
| Self-assessment recovery | The exact body and key are saved before sending; local and server marks are never merged. | A lost response cannot overwrite a later edit. |
| Finger writing | Pencil only unless "손가락으로 쓰기" is on (off by default, stored per iPad); the writing tutorial mentions it. | A resting palm must not draw, but learners without a Pencil must still write. |
| Reveal confirmation | Stages and Daily items ask once before showing an answer; free play does not. | A tap must not silently forfeit a clear or a Daily item. |

## 4. Design patterns

Patterns the code actually uses, where, and why; partial matches are marked.

| Pattern | Where | Why it is used here |
| --- | --- | --- |
| **Strategy** | `ExamAPI` (`HTTPExamAPI`, `DemoExamAPI`); `ScorePlaybackEngine`; `ScoreRenderer`; `EchoIntervalPlaying` / `EchoDragonPlaying` | Same flows against the server, the demo or test doubles. |
| **Default implementation / Null Object** | `ExamAPI` protocol extension (`unsupported`, `LevelTestState.notApplicable`) | A new app keeps working with an older server. |
| **Observer** | `@Published` in `AppModel`, game models, `NetworkStatus`; Combine on `NSUndoManager` in `DrawingController` | Views redraw from state; undo state follows PencilKit. |
| **MVVM** | `AppModel` and one model per game | Logic stays testable outside views. |
| **Idempotent Receiver** | `run_idempotent`, `Idempotency-Key`, `client_play_id`, support message ID | Safe retries on lossy networks. |
| **Transactional Outbox** (client) | `MinigameUploads`, `pending-discards.json`, saved self-assessment body, frozen submission | Written to disk first, sent later in order. |
| **Competing Consumers with leases** | `claim_job` (`SKIP LOCKED`, `lease_expires_at`), `run_grading_worker` | Many workers, no extra service, crashed jobs become retryable. |
| **Snapshot (immutable value)** | `question_snapshot`, `playback_plan`, `exam_rating_snapshot`, `prompt_text`, `consent_snapshot`, hash-addressed content | Every attempt is graded and replayed as it was taken. |
| **Cache-Aside** | `TrainingContentProvider` + `ImmutableContentCache` | Fetch on miss, reuse by hash, evict safely. |
| **Repository** | `LocalStore`; `accounts.delete_account` and the Django models | One owner for file layout, atomic writes and deletion order. |
| **Singleton** (infrastructure only) | `MenuKeySound.shared`, `MinigameUploads.shared`, `NetworkStatus.shared`, `HangDetector.shared`, `Telemetry` | One menu engine, outbox, path monitor and watchdog; learning state is never global. |
| **Feature toggle / Kill switch** | `AI_GRADING_ENABLED`, `AI_FEEDBACK_RATINGS_ENABLED`, `SIGNUP_ENABLED`, `AI_ENFORCE_CONSENT`, `ACCOUNT_ENFORCE_SIGNUP_CONSENT`; `Telemetry.allowed`, menu sound, finger writing | Behaviour changes without a deploy. |
| **State machine with guarded transitions** | Attempt, job, offer, level test (section 3.4); `finish_job` guard; `LevelTestState.phase` | Late results cannot overwrite newer ones. |
| **Generation token** | `AuthenticationState` tickets; `current()` closures in `activateUser` | Stale responses after an account switch are ignored. |
| **Serialized command wrapper** (resembles Template Method) | `AppModel.run(_:operation:)` | Same busy flag, error handling and single-flight rule for every action. |

## 5. Known limitations and next design work

The final build is complete for the closed beta, but AI quality and difficulty are not validated with learners, the UI is the least-tested layer, and several operational limits remain. Resolved since v0.5: the uncommitted build changes (`38ecdb81`), the unmerged PR #34, and the red `main` CI (`17274016`).

| Area | Current state (`b5fe7ccd`) | Possible next step |
| --- | --- | --- |
| AI accuracy and coaching | The formal evaluation set (Testing 4.1) was never run; only small exploratory runs exist. `grading_review` results are not recorded. Beta star ratings are collected but not aggregated. | Aggregate the beta ratings, run the fixed evaluation and a human review. |
| Difficulty and rating calibration | Difficulty is fitted to development cohorts and a supplied ranking; `exam-rating-1` and the level test thresholds are chosen by design. No learner calibration. | Re-fit with beta Exam results. |
| Advisory label | The Exam result shows no sentence labelling the AI score as a learning reference (NFR-10). | Add it to `ExamResultView`. |
| UI test coverage | iPad app line coverage 59.93 % (Views 49.2 %), 12 screens never rendered in tests, no XCUITest target; coverage is not run in CI. | Add a few XCUITest flows and coverage to CI. |
| CI stability | Hosted simulator audio aborts are absorbed by one test rerun; the cause is not diagnosed. Branch protection on `main` is not enabled. | Enable protection; investigate the audio-server timeouts. |
| AI daily limits | Daily per-user/server limits and `GRADING_QUOTA_EXCEEDED` are defined but not enforced; only 3 jobs per attempt and the kill switch exist. | Implement before the user group grows. |
| API contract | Offer, level test, acknowledgement, progress, consent requirements, support and feedback-rating endpoints are missing from the contract (section 3.5). | Fold them into `API-CONTRACT.md` and `openapi.json`. |
| Daily Training, History | Plan and streak are device-local; minigame records reach the server only with telemetry and are not in History. | Decide whether server-side statistics are needed. |
| Minigames content | The fixed course is installed, so changing it needs an app update; Groove mode, setup screens and the 72-level Echo map are unreachable code. | Remove dead paths or serve new course versions with a matching app. |
| Sessions | One token per user, no expiry. | Per-device sessions. |
| Deployment | Single server, manual backups, no staging; migrations run on API start. | Backup before each migration; consider staging. |
| Policies | `service-information.json` exists in app and server (checked equal); the app bundles policy v1 offline while v2 is current. | Bundle v2 or fetch it with a hash check. |

## 6. References

- API contract v0.17.0 and OpenAPI: `docs/solfege-api/`; auth notes `docs/solfege-api/AUTH-IMPLEMENTATION.md`
- Onboarding: `docs/ONBOARDING.md`
- Practice and Exam: `docs/PRACTICE-EXAM.md`, `docs/PRACTICE-LEVELS.md`, `docs/EXAM-CONTROLS.md`, `docs/EXAM-RATING-V1.txt`, `docs/LEVEL-TEST-V1.txt`
- Difficulty: `docs/PRACTICE-DIFFICULTY-V1.txt`, `docs/PRACTICE-DIFFICULTY-V2.txt`
- Mini-games: `docs/MELODY-RUN.md`, `docs/RHYTHM-PUZZLE.md`, `docs/ECHO-DRAGON.md`, `docs/DRILL-STAGE-SETS.md`, `docs/TUTORIAL-OVERLAYS.md`
- Audio: `docs/AUDIO-LIFECYCLE.md`
- Content delivery: `docs/CONTENT-DELIVERY.md`
- Beta: `docs/BETA-READINESS.md`, `docs/BETA-FEEDBACK-2026-12-02.md`, `docs/SERVER-FEEDBACK-2026-12-02.md`, `docs/BETA-POLICY-REVIEW.txt`, `docs/BETA-POLISH-LOCAL-SERVER.txt`
- Telemetry: `docs/TELEMETRY-DESIGN.md`, `docs/TELEMETRY.md`
- Deployment and operations: `deploy/README.md`
- Classical library: `docs/CLASSICAL-EXAMS.md`
- Feature analysis: `docs/FEATURE-V1.md`, `docs/feature-v1/`
- Assets and licences: `docs/ASSETS.md`
- Notation rules: `backend/solfege/notation-rules-v2.txt`, `docs/NOTATION-REVIEW.md`
- [MusicXML 4.0 reference](https://www.w3.org/2021/06/musicxml40/)
- [AVAudioUnitSampler](https://developer.apple.com/documentation/avfaudio/avaudiounitsampler), [PencilKit](https://developer.apple.com/documentation/pencilkit)
- [Firebase: configure Analytics data collection](https://firebase.google.com/docs/analytics/ios/configure-data-collection), [Crashlytics opt-in reporting](https://firebase.google.com/docs/crashlytics/ios/customize-crash-reports#enable_opt-in_reporting)
