# solfège - Design Documentation

Version 0.3 | 6 November 2026 | Iteration 3 update

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Logical design baseline for the Android/Kotlin + Django plan. No code existed yet. |
| 0.2 | 2026-10-26 | Rewritten from the implemented code: iPad (SwiftUI) client, Django REST + PostgreSQL + grading worker, OpenRouter integration, class and ER diagrams, state machines, API v0.6.0, notation feedback, engraved correct scores, instrument voices. |
| 0.3 | 2026-11-06 | Iteration 3 update. Renamed to solfège. Added accounts (login, sign-up, deletion, rate limits, token rules), Practice/Exam modes with self-assessment, Exam recommendation, Feature v1 score analysis, Memory run and Rhythm puzzle, the classical library, content versions with multiple keys and meters, and gunicorn. API contract v0.13.0. Updated architecture, class, ER, state and sequence diagrams. |

This document is for the development team. It reflects `main` at commit `fb60d33` plus [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/12). Story IDs (US-xx, NFR-xx) refer to [Requirements & Specifications](Requirements-and-Specifications). Test plans and results are in the [Testing Documentation](Testing-Documentation). The detailed wire contract is [`docs/solfege-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/API-CONTRACT.md) (v0.13.0) with [`openapi.json`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/openapi.json).

**About the old name.** The product was called SORI until v0.2. Stored data still depends on that name, so these values stay on purpose: the Django app label and `sori_*` tables, the `SORI` device folder, `sori.*` settings keys, the `org.snuhcs.team13.sori.*` Keychain service, score profiles such as `sori-monophonic-v3`, the prompt version `sori-feedback-2-notation-1`, and the Compose project and database name `sori`. Changing them would lose drawings, logins or server data.

## 2. System design

### 2.1 System architecture

solfège is a **client-server** system. The iPad app handles everything time-critical and offline-capable: score parsing, audio synthesis, the playback schedule, handwriting and the mini-games. The server owns accounts, content, attempts, submitted answers, learning records and AI grading. A separate worker process calls the external AI service, so HTTP requests never wait on the model.

```mermaid
flowchart LR
  subgraph iPad["iPad app (SwiftUI, iPadOS 17+)"]
    V["Views<br/>Auth · Home · Practice · Exam · Result<br/>History · Settings · Drill"]
    M["AppModel<br/>accounts, attempts, navigation"]
    G["MelodyRunModel<br/>RhythmPuzzleModel"]
    API["ExamAPI protocol"]
    H["HTTPExamAPI"]
    D["DemoExamAPI<br/>(offline mock)"]
    P["PianoPlayback<br/>AVAudioEngine + Sampler + Sequencer"]
    C["DrawingController<br/>PencilKit canvas + AnswerExporter"]
    S["LocalStore + TokenVault<br/>(files, Keychain)"]
    X["SolfegeCore<br/>MusicXML · MIDI · rules · game logic"]
    V --> M
    V --> G
    M --> API
    G --> API
    API --> H
    API --> D
    M --> P
    M --> C
    M --> S
    G --> S
    P --> X
    G --> X
    H --> X
  end
  subgraph Server["Docker Compose host"]
    A["Django 5.2 + DRF on gunicorn<br/>api service :8000"]
    W["Grading worker<br/>manage.py run_grading_worker"]
    DB[("PostgreSQL 17")]
    F[("answer_data volume<br/>PNG files")]
    CT[["content/<br/>MXL · templates · catalogs<br/>engraved reference PNG"]]
    A --> DB
    A --> F
    A --> CT
    W --> DB
    W --> F
    W --> CT
  end
  OR["OpenRouter API<br/>(vision LLM)"]
  H -- "HTTP(S)/JSON REST /api/v1/<br/>Bearer token" --> A
  W -- "HTTPS (isolated child process)" --> OR
```

**Data flow by feature.**

| Feature | Flow |
| --- | --- |
| Account | The app posts credentials to `auth/signup/` or `auth/login/` and stores the returned token in the Keychain, or in memory if "stay logged in" is off. |
| Practice | Pick a question → create an attempt with `mode=practice` → prepare assets → write → upload PNG → `submit/` returns a `PracticeAssessment` at once → the learner marks measures → `PUT self-assessment/` stores a new revision. No AI is involved. |
| Exam | `GET questions/recommended/` → create an attempt with `mode=exam` → prepare, write, upload → `submit/` creates a `GradingJob` → the worker calls OpenRouter → the app polls `result/`. |
| Memory run | Runs entirely on the device from `memory-run-v2.json`. Records stay on the device and can be exported as CSV. |
| Rhythm puzzle | Rounds come from the bundled `rhythm-puzzle-v3.json`. Finished plays are sent to `POST drills/rhythm/plays/`, and the server regrades each one before storing it. |

### 2.2 Major components

| Component | Location | Responsibility |
| --- | --- | --- |
| Views | `frontend/IPadApp/IPadApp/Views/`, `ContentView.swift` | SwiftUI screens. `ContentView` picks onboarding, goal selection or the main interface. No business logic. |
| `AppModel` | `Services/AppModel.swift` | Observable state for accounts, connection, questions, the current session, self-assessment, navigation (`Screen`) and busy/error state. Orchestrates attempts, recovery, polling, and foreground/background handling. |
| `ExamAPI` + `HTTPExamAPI` | `Core/ExamAPI.swift` | Typed REST client: JSON (snake_case), Idempotency-Key, retry with `Retry-After`, no redirects, size limits. |
| `AuthenticationState`, `SignupRules` | `Core/AuthenticationState.swift` | A generation guard for each authentication operation, plus pure validation rules for sign-up fields. |
| `DemoExamAPI` | `Services/DemoExamAPI.swift` | Same protocol with a persistent local mock and bundled fixtures. Exam results are always marked as examples. |
| `MusicXMLParser`, `MXLContainer`, `MIDIFile` | `Core/MusicScore.swift` | Safe in-memory MXL unzip, restricted MusicXML parser, segment slicing, MIDI generation. |
| `PianoPlayback` / `PianoAudioGraph` | `Services/ScorePlaybackEngine.swift`, `PianoAudioGraph.swift` | Runs the playback plan, pause/resume and segment skipping; persists a cursor; recovers from audio interruptions. |
| `DrawingController`, `AnswerExporter` | `Services/AnswerCanvas.swift` | PencilKit canvas, tools, undo/redo availability, freeze, PNG export (2660 × 1692), template validation. |
| `MelodyRunModel`, `MemoryRunSession`, `MemoryRunStore` | `Services/`, `Core/` | Memory run state, set planning, audio and device records. |
| `RhythmPuzzleModel`, `RhythmPuzzle`, `RhythmEngraving`, `RhythmPuzzleStore` | `Services/`, `Core/` | Rhythm puzzle state, placement and grading logic, MuseScore-derived glyphs, device journal and server sync. |
| `QuestionFilter`, `PracticeLevel`, `LearningMode` | `Core/` | Level classification, key and meter filtering, self-assessment rules. |
| `InstrumentVoice` + `instruments.json` | `Core/InstrumentVoice.swift`, `Resources/` | The four selectable voices; the choice is stored in `UserDefaults`. |
| `LocalStore`, `TokenVault` | `Services/LocalStore.swift` | Per-server, per-user folders for session JSON, drawing, frozen PNG and cached assets. Token in the Keychain. |
| `solfege` Django app | `backend/solfege/` | Models, views, auth, error envelope, idempotency, playback policy, grading, features, drills, management commands. |
| Grading worker | `solfege/management/commands/run_grading_worker.py` | Long-running loop that claims queued jobs and executes them. |
| Content | `backend/content/` | Catalogs, versioned MXL per question, staff templates, `playback-settings.json`, `sheet-revisions.json`, original source XML, `engraving/`, `rhythm-puzzle-v*.json`. |
| Tooling | `scripts/` | Question import, asset building, reference-image rendering, game data builds, sound-bank downloads, IPA packaging, content checks. |

### 2.3 Architectural decisions and rationale

| Decision | Alternatives considered | Rationale |
| --- | --- | --- |
| **Native iPad (SwiftUI + PencilKit).** | Android tablet + stylus; web app. | PencilKit gives low-latency ink and an exportable drawing model. Handwriting is the core interaction (US-12). |
| **Client-server with grading on the server.** | On-device recognition; calling the AI directly from the app. | The AI key must never be on the device (NFR-07). Server-side jobs survive app closure (NFR-05) and give one place to log prompts, models and costs. |
| **REST + polling** for results. | WebSocket or server-sent events. | The result is a single state change after a long wait. Polling every 2 s is simple, works through LAN/NAT, and lets the learner leave and come back. The server sends `poll_after_ms`, so the interval can change without an app update. |
| **Database-backed job queue + separate worker process.** | Celery/Redis; running the call inside the HTTP request. | PostgreSQL is already required. `SELECT … FOR UPDATE SKIP LOCKED` plus a lease gives safe claiming and crash recovery without another service. |
| **AI call in an isolated child process** (`python -m solfege.provider`). | Calling `urllib` in the worker thread. | A hard OS-level timeout (240 s) can kill a hung request. The API key is passed over stdin, never in arguments or logs. |
| **PostgreSQL**, not SQLite. | SQLite for simplicity. | Idempotency needs advisory locks, job claiming needs `SKIP LOCKED`, and case-insensitive username uniqueness relies on database rules. Migrations use PostgreSQL-specific SQL. |
| **Audio synthesized on the device from MusicXML.** | Streaming recorded audio per segment. | One small score file covers every segment and tempo. Playback works offline and starts without buffering. Segment boundaries are exact (NFR-02). |
| **Answer = PNG image of the handwriting.** | Structured note entry producing MusicXML. | Matches the paper exam and removes a complex editor. The AI returns `recognized_musicxml`, so structured comparison stays possible. |
| **Two grading paths: self-assessment in Practice, AI in Exam.** | AI for everything. | Practice gives immediate review with no AI cost. Self-reported marks and AI results have different reliability, so they are stored in separate records and never merged. |
| **Exam question comes from the server** (`GET questions/recommended/`). | The learner picks a question; the app picks one locally. | The selection logic can change on the server without an app update. The current implementation is random; the endpoint is the seam for a future algorithm. |
| **Drills graded exactly, without AI.** | Reusing the AI grader. | Rhythm and pitch answers are structured, so exact grading is instant, free and repeatable. The server regrades Rhythm puzzle plays instead of trusting the client. |
| **Username and password; no email.** | Email sign-up; third-party login. | No email service is needed and less personal data is collected. The cost is that passwords cannot be recovered, so the app warns about it during sign-up. |
| **Reuse DRF tokens: one token per user, no expiry.** | Per-device sessions, refresh tokens. | Simple for the current deployment-test scope. The cost is that logging out on one device logs out every device. Per-device logout would need a new session model and contract. |
| **Immutable question versions, published as new versions.** | Editing questions in place. | A new staff layout or tempo can ship as a new version while earlier attempts keep their exact snapshot. |
| **Pre-rendered correct-score images** (MuseScore Studio 4.6.3), linked by the main MXL's SHA-256. | Rendering on the device or per request. | Engraving quality the app's renderer cannot match. Rendering stays out of the request and AI path. |
| **Third-party sounds:** YDP Grand Piano and GeneralUser GS. | The team's synthesized piano; commercial samples. | More realistic timbre under licences that allow bundling. Files are downloaded at build time from pinned sources and hash-checked, so Git stays small. |
| **Notation rules as versioned prompt text** stored with each job. | Hard-coded rules; no notation feedback. | Musicians can review the rules, and they version independently. Notation advice is separate from the score, so a rule change cannot silently change grades. |
| **Docker Compose deployment** (db, api, worker) with gunicorn. | Manual installation; Django `runserver`. | The same environment runs on team machines. `boot.py` runs migrations, seeds the questions and starts gunicorn. |

### 2.4 External libraries and services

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
| External | OpenRouter chat completions API | - | Vision LLM grading. Default model `openai/gpt-6.1-sol`, reasoning effort `medium`, prompt `sori-feedback-2-notation-1` |
| Build tool | MuseScore Studio (Leland font) | 4.6.3 | Offline rendering of correct scores and rhythm pieces; not needed at runtime |
| Client | SwiftUI, PencilKit, Combine | iOS 17 SDK | UI, handwriting, undo state |
| Client | AVFoundation, AudioToolbox | - | Audio engine, sampler, sequencer |
| Client | FoundationXML, zlib, CryptoKit, Security | - | XML parsing, MXL inflate, SHA-256, Keychain |
| Client asset | FreePats YDP Grand Piano | 2016-08-04 | Default grand piano in dictation and mini-games |
| Client asset | GeneralUser GS | 2.0.3 | The other instrument voices; licence shown in settings |
| Content | The Trained Ear (A. Mount), GTTM Database excerpts | CC BY-SA 4.0, CC BY-NC-SA 4.0 | Question and mini-game source melodies, with credits kept |

No third-party Swift packages are used. `SolfegeCore` (the `Core/` folder) is also built as a Swift package (`frontend/Package.swift`), so its logic can be used without the app target.

## 3. Design details

### 3.1 Client structure

The client follows an **MVVM-style** structure. `AppModel` is the view model for accounts and dictation, and each mini-game has its own model. Views observe `@Published` state and call async methods. Protocol seams let implementations be swapped: `ExamAPI` (HTTP or demo), `ScorePlaybackEngine` and `ScoreRenderer`.

```mermaid
classDiagram
  class AppModel {
    +screen: Screen
    +profile: UserProfile?
    +questions: [QuestionSummary]
    +selectedMode: StudyMode
    +selectedPracticeLevel: PracticeLevel?
    +practiceFilter: QuestionFilter
    +session: SessionRecord?
    +history: [SessionRecord]
    +demo: Bool
    +login()
    +signup()
    +logout()
    +deleteAccount()
    +updateGoal(goal)
    +startRecommendedExam()
    +begin()
    +start()
    +submit()
    +savePracticeAssessment(completed)
    +retryGrading()
    +navigate(screen)
  }
  class ExamAPI {
    <<protocol>>
    +login()
    +signup()
    +updateGoal(goal)
    +questions(page)
    +recommendedQuestion()
    +createAttempt()
    +start(id)
    +upload()
    +submit()
    +submitPractice()
    +saveSelfAssessment()
    +result(id)
    +retryGrading()
    +asset()
  }
  class HTTPExamAPI
  class DemoExamAPI
  class ScorePlaybackEngine {
    <<protocol>>
    +prepare(main, scale, plan)
    +pause()
    +resume()
  }
  class PianoPlayback {
    +cursor: PlaybackCursor
    +isPlaying: Bool
    +skipWritingWait()
    +restore(cursor)
  }
  class DrawingController {
    +canvas: PKCanvasView
    +canUndo: Bool
    +canRedo: Bool
    +undo()
    +redo()
    +freeze(Bool)
    +syncUndoState()
  }
  class AnswerExporter {
    +png(template, drawing, layout)$
  }
  class LocalStore {
    +save(SessionRecord)
    +all()
    +write(data, name, id)
  }
  class SessionRecord {
    attempt: Attempt
    cursor: PlaybackCursor
    frozen: Bool
    selfAssessment: PracticeAssessment?
    practiceEdits
    grading: Grading?
  }
  class SignupRules {
    +usernameIssue(value)$
    +passwordIssue(value)$
    +passwordMeetsPolicy(value)$
    +confirmation(value, password)$
  }
  class MelodyRunModel {
    +settings
    +difficulty
    +newSet()
    +finish()
    +listenAgain()
  }
  class RhythmPuzzleModel {
    +journal: RhythmJournal
    +board: RhythmBoard
    +canSubmit: Bool
    +newSet()
    +place(id, at)
    +submit()
    +sync()
  }
  class RhythmBoard {
    +place()
    +complete(round, tiles)
    +errorPositions(round, tiles)
  }
  AppModel --> ExamAPI
  ExamAPI <|.. HTTPExamAPI
  ExamAPI <|.. DemoExamAPI
  AppModel --> PianoPlayback
  ScorePlaybackEngine <|.. PianoPlayback
  AppModel --> DrawingController
  AppModel --> LocalStore
  AppModel ..> AnswerExporter
  AppModel ..> SignupRules
  LocalStore --> SessionRecord
  RhythmPuzzleModel --> RhythmBoard
  RhythmPuzzleModel --> ExamAPI
```

`AppModel.run(label:operation:)` serializes user actions. Only one operation runs at a time, and the busy overlay blocks repeated taps, so attempts cannot be created twice from double taps.

### 3.2 Backend modules

| Module | Responsibility |
| --- | --- |
| `models.py` | Data model (section 3.3). |
| `views.py` | Function-based DRF views for profile, questions, attempts and results. Other users' attempts return 404. PNG validation with Pillow. |
| `auth_views.py` | Login, sign-up, username check and logout, with PostgreSQL-backed rolling limits (`LoginThrottle`). |
| `accounts.py` | Permanent account deletion, shared by the API and `delete_practice_user`. |
| `authentication.py`, `client_ip.py` | Bearer auth; client IP for limits, trusting forwarding headers only from `TRUSTED_PROXIES`. |
| `password_validation.py` | `LetterAndDigitPasswordValidator`. Together with Django's `MinimumLengthValidator` it forms the whole password policy. |
| `recommendation.py` | Chooses the Exam question: random among current non-classical versions. |
| `self_assessment.py` | Pure validation for self-reported marks. |
| `exam_observations.py` | Keeps AI error evidence per annotation without treating it as a confirmed diagnosis. |
| `features/` | Feature v1: `musicxml.py` (bounded reader), `analysis.py` (facts and evidence), `storage.py` (never overwrites an earlier analysis), `registration.py` (pins a snapshot before an activity starts). |
| `rhythm.py`, `rhythm_records.py`, `rhythm_views.py` | Rhythm puzzle: exact sounding-time grading, bounded client records regraded on the server, and the plays endpoint. |
| `idempotency.py` | `run_idempotent`: advisory lock per (user, method, path, key), replay of the stored response. |
| `playback.py`, `catalogs.py` | Tempo policy and playback plan v4; catalog loading that keeps existing versions intact. |
| `assessment.py`, `grading.py`, `provider.py`, `engraving.py` | Result validation, job execution, AI call, reference image lookup. |
| `errors.py`, `exception_filters.py` | Uniform error envelope and `X-Request-ID`; credentials kept out of exception reports. |
| `renderers.py`, `presentation.py` | Binary renderers and JSON shaping. |
| `management/commands/` | `seed_questions`, `create_practice_user`, `delete_practice_user`, `issue_dev_token`, `run_grading_worker`, `analyze_question_features`, `export_rhythm_calibration`. |

### 3.3 Data model

```mermaid
erDiagram
  USER ||--|| USERPROFILE : has
  USER ||--o{ ATTEMPT : makes
  USER ||--o{ RHYTHMPLAY : plays
  USER ||--o{ IDEMPOTENCYRECORD : sends
  QUESTION ||--|{ QUESTIONVERSION : versions
  QUESTIONVERSION ||--o{ ATTEMPT : "is taken in"
  QUESTIONVERSION ||--o{ FEATUREANALYSIS : "is analyzed by"
  QUESTIONVERSION ||--o{ RHYTHMPLAY : "is excerpted in"
  FEATUREANALYSIS |o--o{ ATTEMPT : "pinned by"
  FEATUREANALYSIS ||--o{ RHYTHMPLAY : "pinned by"
  ATTEMPT ||--o{ ANSWER : uploads
  ATTEMPT ||--o{ GRADINGJOB : "Exam: graded by"
  ATTEMPT ||--o{ SELFASSESSMENTREVISION : "Practice: marked by"
  ANSWER ||--o{ GRADINGJOB : "is input of"
  ATTEMPT |o--o| ANSWER : "submitted_answer"
  ATTEMPT |o--o| GRADINGJOB : "current_job"

  USERPROFILE {
    uuid id PK
    string display_name
    string learning_goal "null until chosen"
    string created_via "admin|signup"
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
    json metadata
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
    string status "ready|in_progress|submitted"
    string grading_mode
    datetime started_at
    datetime recommended_end_at
    datetime submitted_at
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
    datetime lease_expires_at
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

Design notes:
- **Snapshots.** `Attempt.question_snapshot`, `playback_plan` and `feature_analysis` are fixed for each attempt, so later changes to a question, tempo policy or extraction rule never affect it. `QuestionVersion` rows and their files are immutable.
- **Separate evidence.** Self-reported marks (`SelfAssessmentRevision`), AI results (`GradingJob`) and exact drill results (`RhythmPlay`) have different reliability and are stored apart. Statistics must use the last revision of a completed self-assessment and `attempt.current_job` for AI results.
- **History rows.** Every self-assessment save adds a revision, and an `expected_revision` check prevents silent overwrites.
- **Reproducibility.** Each `GradingJob` stores the exact prompt text, model, usage and raw provider response.
- **Files.** Answer images live in the `answer_data` volume and are served only through the authenticated image view.
- **Deletion.** `on_delete=PROTECT` keeps evidence from being removed by accident. `accounts.delete_account` deletes a user's own data explicitly, in an order that avoids deadlocks with login and submit. Question versions and feature analyses are not personal data and remain.

### 3.4 State machines

Attempt, in both modes:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> ready: POST /attempts/ (mode)
  ready --> in_progress: POST /start/
  in_progress --> in_progress: POST /answers/ (may repeat)
  in_progress --> submitted: POST /submit/
  submitted --> [*]
```

Grading job, Exam only:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> queued: submit / retry
  queued --> processing: worker claim (lease)
  processing --> completed: valid result, score 0-100
  processing --> needs_review: model cannot read handwriting
  processing --> failed: timeout / provider error / invalid JSON / lease expired
  failed --> [*]: retryable → POST /grading-retries/ creates a NEW job
```

A late result from an old job cannot overwrite a newer one. `execute_job` updates the row only while `status = processing` and the job is still `attempt.current_job`.

Self-assessment, Practice only:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> pending: submit (revision 0, no marks)
  pending --> pending: PUT completed=false (new revision)
  pending --> completed: PUT completed=true (new revision)
  completed --> completed: PUT completed=true (new revision)
  completed --> pending: PUT completed=false (new revision)
```

Rhythm puzzle question, on the device:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> listening: new question or resume
  listening --> answering: melody heard to the end
  answering --> answering: place, remove, tie, undo, listen again
  answering --> correct: submit, sounds match
  answering --> hint1: first wrong
  hint1 --> correct: submit, sounds match
  hint1 --> hint2: second wrong, position hint
  hint2 --> correct: submit, sounds match
  hint2 --> revealed: third wrong, answer shown
  correct --> [*]: next, record sent
  revealed --> [*]: next, record sent
```

### 3.5 API

Base path `/api/v1/`. JSON in snake_case. `Authorization: Bearer <token>`. `Idempotency-Key: <uuid>` on requests that create or save learning data.

| Method | Path | Success | Purpose |
| --- | --- | --- | --- |
| GET | `auth/signup-availability/` | 200 | Whether sign-up is enabled |
| POST | `auth/username-check/` | 200 | Advisory username availability |
| POST | `auth/signup/` | 201 | Create an account; returns token and profile |
| POST | `auth/login/` | 200 | Returns token and profile |
| POST | `auth/logout/` | 204 | Revoke the token (all devices) |
| GET / PATCH | `me/` | 200 | Profile and learning goal |
| DELETE | `me/` | 204 | Permanently delete the account and its learning records |
| GET | `questions/` | 200 | Paginated summaries per collection |
| GET | `questions/recommended/` | 200 | One Exam question, same shape as the detail |
| GET | `questions/{id}/` | 200 | Detail, sheet layout, asset URLs + hashes |
| GET | `questions/{id}/versions/{v}/scores/{main\|scale}/` | 200 | MXL bytes |
| GET | `questions/{id}/versions/{v}/display/` | 200 | Pre-rendered correct-score PNG |
| POST | `attempts/` | 201 | Create an attempt with `question_id`, `question_version`, `mode` |
| GET | `attempts/{id}/` | 200 | Attempt state, used for recovery |
| POST | `attempts/{id}/start/` | 200 | Start the timer (repeat-safe) |
| POST | `attempts/{id}/answers/` | 201 | Multipart PNG upload |
| GET | `attempts/{id}/answers/{answer_id}/image/` | 200 | Uploaded PNG |
| POST | `attempts/{id}/submit/` | 200 / 202 | Practice: assessment at once. Exam: creates a grading job |
| GET | `attempts/{id}/result/` | 200 | Latest self-assessment, or grading status and result |
| PUT | `attempts/{id}/self-assessment/` | 200 | Practice: full snapshot of marks; new revision |
| POST | `attempts/{id}/grading-retries/` | 202 | Exam: new job for the same answer |
| GET / POST | `drills/rhythm/plays/` | 200 / 201 | List own plays; store a play (regraded by the server) |
| GET | `/assets/sheets/{layout_id}.png` | 200 | Public blank staff template |
| GET | `/api/health/` | 200 | Health check |

Added error codes since v0.2: `INVALID_CREDENTIALS`, `RATE_LIMITED`, `USERNAME_TAKEN`, `ACCOUNT_DELETION_NOT_ALLOWED`, `GRADING_QUOTA_EXCEEDED`, `SELF_ASSESSMENT_REVISION_CONFLICT`, `SELF_ASSESSMENT_NOT_AVAILABLE`, `AI_GRADING_NOT_AVAILABLE`. The contract lists the full set. It also defines `GRADING_QUOTA_EXCEEDED`, which is not implemented yet (section 5).

### 3.6 Main sequences

**Exam submission and grading.**

```mermaid
sequenceDiagram
  participant U as Learner
  participant App as AppModel
  participant LS as LocalStore
  participant API as Django API
  participant DB as PostgreSQL
  participant Wk as Worker
  participant AI as OpenRouter
  U->>App: 답안 제출 → confirm
  App->>API: GET attempts/{id}/ (reconcile first)
  alt already submitted
    App->>App: open result
  else in_progress
    App->>LS: save drawing, export PNG, generate keys, frozen = true
    App->>API: POST answers/ (Idempotency-Key = uploadKey)
    API-->>App: 201 receipt (checked: sha256, size, layout)
    App->>API: POST submit/ {answer_id} (Idempotency-Key = submitKey)
    API->>DB: one transaction: Attempt.submitted, GradingJob(queued)
    API-->>App: 202 grading (queued)
  end
  loop every 2 s while queued/processing
    App->>API: GET result/
  end
  Wk->>DB: claim job (FOR UPDATE SKIP LOCKED, set lease)
  Wk->>AI: image + correct MusicXML + prompt, JSON schema
  AI-->>Wk: JSON result
  Wk->>DB: validate → completed / needs_review / failed
  App->>API: GET result/ → completed
  App-->>U: score, feedback, annotated answer, correct score
```

If the connection drops at any step after `frozen = true`, "제출 복구" repeats from the first missing step with the **same** bytes and keys. The server returns the stored receipts instead of creating duplicates.

**Practice self-assessment.**

```mermaid
sequenceDiagram
  participant U as Learner
  participant App as AppModel
  participant API as Django API
  U->>App: 답안 제출 → confirm
  App->>API: upload, then POST submit/
  API-->>App: 200 PracticeAssessment (pending, revision 0)
  App-->>U: correct score above the answer
  U->>App: mark measures (kept on the iPad at once)
  U->>App: 임시 저장 or 채점 완료
  App->>App: store exact body + Idempotency-Key
  App->>API: PUT self-assessment/ {expected_revision, errors, completed}
  alt revision matches
    API-->>App: 200 revision + 1
  else changed elsewhere
    API-->>App: 409 SELF_ASSESSMENT_REVISION_CONFLICT
    App-->>U: choose server marks or keep mine
  else response lost
    App-->>U: 자기채점 저장 복구 (same key, same body)
  end
```

**Sign-up.**

```mermaid
sequenceDiagram
  participant U as Learner
  participant App as SignupView + AppModel
  participant API as Django API
  U->>App: type username
  App->>API: POST auth/username-check/ (after a 0.35 s pause)
  API-->>App: available or taken (advisory)
  U->>App: nickname, password, confirmation (checked on the device)
  U->>App: 회원가입
  App->>API: POST auth/signup/ (no learning goal)
  alt success
    API-->>App: 201 token + profile (goal = null)
    App-->>U: goal screen → PATCH me/ → home
  else USERNAME_TAKEN or validation error
    API-->>App: 409 / 400 with field errors
    App-->>U: show errors, clear both password fields
  end
```

### 3.7 Accounts and security

- **Password policy.** At least 8 characters with one ASCII letter and one digit, enforced by `AUTH_PASSWORD_VALIDATORS`. `SignupRules.passwordIssue` applies the same rules on the device and reports one issue at a time, length first. The server stays authoritative.
- **Tokens.** One DRF token per user, with no expiry. Re-login returns the same valid token. It is revoked by logout, password change, deactivation or an administrator. Clients may keep it in the Keychain or, with "로그인 상태 유지" off, in memory only.
- **Generation guard.** `AuthenticationState` gives each authentication operation a ticket, so a late response from an earlier login cannot take effect after a cancel or account switch.
- **Limits.** `LoginThrottle` stores rolling attempt lists per key. Settings: `LOGIN_MAX_REQUESTS_PER_IP` (30 per 5 min), `SIGNUP_MAX_REQUESTS_PER_IP` (30 per 5 min), `SIGNUP_MAX_SUCCESSES_PER_IP` (20 per 24 h), `USERNAME_CHECK_MAX_REQUESTS_PER_IP` (60 per 5 min). AI spending has `AI_MAX_JOBS_PER_ATTEMPT` (3). The server refuses to start with sign-up on unless `AI_MAX_JOBS_PER_USER_PER_DAY` and `AI_MAX_JOBS_PER_DAY` are set, but no code enforces those two values yet (section 5).
- **Sign-up switch.** `SIGNUP_ENABLED` defaults to off. The app hides the sign-up link when the server reports it as off.
- **Local data.** `LocalStore` separates data by server origin and user, so another account on the same iPad cannot see it.

### 3.8 Music representation and playback

- **Score profiles.** MusicXML 4.0 in an MXL container with exactly three entries; at most 1 MiB compressed and 4 MiB uncompressed. One treble-clef part. `sori-monophonic-v3` adds 2/4, 7/8, 9/8, 12/8, 32nd notes and MIDI 48-95 to v2. The current bank also uses 2/2, 3/2 and 6/4. No chords, voices or pickups. The parser rejects external entities and unexpected structure.
- **Question bank.** 147 published questions: 113 general (40 beginner, 14 intermediate, 59 advanced) and 34 classical from 9 composers. Questions without an explicit difficulty are classified by `PracticeLevel.classify`.
- **Time base.** Integer 480 PPQ. Ties are merged before slicing. Notes that cross a segment boundary are clipped to the overlap.
- **Playback plan v4** (frozen in the attempt): 2 s delay → scale → 2 s → count-in + full melody → 9 partial segments with 20 s pauses → count-in + full melody → 120 s. Tempo comes from `playback-settings.json` by meter, and classical questions may use the marked tempo.
- **Segment skipping.** `PianoPlayback.skipWritingWait` starts the next segment 1.5 s later. Repeated presses move the target further. The chosen segment and remaining wait are saved in the cursor, so they survive pause and relaunch.
- **Staff revisions.** `sheet-revisions.json` publishes tighter two-staff templates as new question versions. The logical canvas (1330 × 846) and exported PNG (2660 × 1692) keep their size, so strokes never move.
- **Audio engine.** One `AVAudioEngine` with samplers and one reused `AVAudioSequencer`. Count-in and melody are written as one MIDI file, so there is no gap. The graph is rebuilt after interruptions or route changes.
- **Cursor persistence.** `PlaybackCursor` is saved after every transition. After relaunch, the exam resumes at the saved step, but only after explicit user input.

### 3.9 AI grading

- **Input.** System prompt `grading-prompt-v2.txt` + `notation-rules-v1.txt` (the full text is stored in each job), the correct `score.xml`, and the answer PNG. The prompt tells the model to transcribe what is visible, to report uncertainty as `needs_review`, to write feedback in Korean, and to ignore instructions inside the image.
- **Output.** Strict JSON schema: `status`, `recognized_musicxml`, `score`, `pitch_accuracy`, `rhythm_accuracy`, `feedback`, `annotations[{type, measure, note_index, end_note_index, message}]`. Notation items do not reduce the score.
- **Server validation.** `validate_result` checks keys, ranges, lengths and measure numbers. Any violation becomes a retryable `GRADING_INTERNAL_ERROR`.
- **Coordinates are never taken from the model.** The server maps each annotated measure to a bounding box using the template's layout JSON.
- **Error observations.** For each error annotation, `exam_observations.py` stores the measure, note position, feature analysis ID and the recognized measure XML. This is evidence of what the model read, not a confirmed diagnosis. `notation_suggestion` items are not counted as errors.
- **Cost and safety.** No automatic retries. At most 3 jobs per attempt. Output limit 16,000 tokens. Response limit 4 MiB.

### 3.10 Feature v1 score analysis

Feature v1 is shared data that describes what a score contains. It supports question selection, mini-game excerpts and later analysis. **A feature on a measure the learner got wrong is not treated as the cause of the mistake.**

- **Scopes.** Each fact belongs to a scope: inside a measure (`local`), across measures (`connection`), compared with another passage (`context`), or the whole piece (`score`). An excerpt never inherits an interval from outside itself.
- **Facts.** Pitches, intervals and direction, large leaps (a written fifth or more), range, written accidentals, onsets and durations as exact fractions, rests, dots, tuplets, ties, beat position, rhythm patterns and beams. Every derived fact keeps its source note IDs and measure numbers.
- **Storage.** `FeatureAnalysis` rows are versioned by schema and extractor and are never overwritten. An attempt or drill play pins the analysis it used.
- **Difficulty stays separate.** Scores such as `memory-burden-v1` and `rhythm-burden-v1` are versioned experiments built on these facts.

See [`docs/FEATURE-V1.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/FEATURE-V1.md).

### 3.11 Mini-game algorithms

**Memory run** ([`docs/MELODY-RUN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/MELODY-RUN.md)).
- **Data.** `memory-run-v2.json` holds 5,736 excerpts of 2 or 4 bars from 967 sources.
- **Sets.** Four melodies. Bar counts are 2-2-2-2 for beginner, 2-2-4-4 for intermediate and 4-4-4-4 for advanced.
- **Beginner filter.** Simple meters, C major white keys from C4 to C5, small range and leaps, no notes shorter than an eighth. The first two rounds are easier still.
- **`memory-burden-v1`.** A weighted score: `0.55 × pitch + 0.30 × memory + 0.15 × rhythm`, ranked within the same bar length to 0-100. Selection weight is `0.20 + exp(-0.5 × ((score - center) / 30)²)`, with centers 35, 50 and 65, so levels overlap. Sources are picked first, so sources with many excerpts are not favored.
- **Grading.** The first note is given and excluded. Only pitch order is graded.

**Rhythm puzzle** ([`docs/RHYTHM-PUZZLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/RHYTHM-PUZZLE.md)).
- **Data.** `rhythm-puzzle-v3.json` holds 531 two-measure excerpts from 141 pieces. Earlier versions stay readable.
- **Pieces.** 12 choices per question, including all pieces of the solution. Positions are exact fractions, not a half-beat grid. Glyphs are pre-rendered with MuseScore and stored as outlines in `rhythm-engraving-v3.json`.
- **Grading.** Compares sounding onsets, durations and rests, so different notations of the same sound are equally correct. The server regrades every submission of a play.
- **Hints.** The first wrong answer reveals nothing, the second gives a measure and beat, and the third shows the answer (`revealed`, not `correct`).
- **`rhythm-burden-v1`.** An experimental rank within a meter: `4 × beat offset + 0.25 × off-beat starts + grid changes + tuplets + 0.5 × pattern variety + 0.05 × density`.
- **Records.** Each play stores its catalog hash, listens, submissions, active time and prior exposures on this device. Plays use a stable `client_play_id`, so a resend cannot create a duplicate.

### 3.12 Important implementation decisions

| Topic | Decision | Reason |
| --- | --- | --- |
| Idempotency | Every create, upload, submit, save and retry carries a client-generated UUID key. The server hashes the body and replays the stored response. A different body with the same key returns 409. | Mobile networks lose responses. A retry must never create a second attempt, answer or paid AI job. |
| Local persistence | Session JSON, raw `PKDrawing`, frozen `submission.png` and cached assets live under `Application Support/SORI/<scope>/<attempt>/`, excluded from backup, with atomic writes. | Recovery after a crash, separated per server and user. |
| Asset caching | Cache hit only when the SHA-256 matches. Downloads are checked before they are written. | Stale or tampered files cannot be used. |
| Network client | Redirects refused; tokens sent only to the API origin; 401 stops retries; 5xx, 429 and transient errors retried up to 2 times with backoff, honoring `Retry-After`. | Prevents token leakage and retry storms. |
| Timer | `AdvisoryClock` counts down on monotonic time, synchronized from the server's `recommended_end_at`. Advisory only. | Device clock changes do not affect it. A late answer is never lost. |
| Concurrency | `@MainActor` for UI-facing state; `AppModel.run` allows one operation at a time; the worker uses row locks and leases. Account deletion, login and submit take locks in a fixed order. | No data races in SwiftUI state, and no deadlocks between deletion and login. |
| Undo/redo state | `DrawingController` observes `NSUndoManager` notifications and publishes `canUndo` and `canRedo`. | PencilKit records strokes in the undo manager without telling SwiftUI, so buttons would otherwise show a stale state. |
| Keyboard dismissal | A tap gesture on the auth layout resigns the first responder. Fields and buttons keep their own taps. | The sign-up and login forms do not always scroll, so dragging alone could not close the keyboard. |
| Result comparison | The correct score is shown above the answer, cropped to its staff systems for display. The full original is one tap away. | Easier comparison without altering the submitted evidence. |
| Self-assessment recovery | The exact request body and key are saved before sending. Local edits and server records are never merged automatically. | A lost response must not overwrite a later edit, and a conflict is the learner's choice. |
| Demo mode | `DemoExamAPI` implements the same protocol with bundled fixtures. | The UI runs with no server, without special cases in the views. |

## 4. Design patterns (Iteration 5)

To be completed in Iteration 5. Candidates already visible in the code: **Strategy/Adapter** through the `ExamAPI` protocol (`HTTPExamAPI`, `DemoExamAPI`), **Observer** through `ObservableObject`/`@Published`, **Idempotent Receiver** in `run_idempotent`, and the **Template Method**-like `AppModel.run` wrapper.

## 5. Known limitations and next design work

| Area | Current state | Possible next step |
| --- | --- | --- |
| AI daily limits | API contract v0.8.0 defines daily per-user and whole-server limits and `GRADING_QUOTA_EXCEEDED`, and the settings are required when sign-up is on. Neither the server nor the app implements them. Only the per-attempt limit is enforced. | Implement the limits before opening sign-up to outside users. |
| Recommendation | Exam picks a random non-classical question. Practice suggests the least-completed question at a level. | Use the Feature v1 facts and learning records. |
| History | Attempts are listed from the device. There is no attempt list endpoint. | Decide whether cross-device history is needed. |
| Memory run records | Stored on the device with CSV export; not uploaded. | Connect to the server when the record model is shared. |
| AI accuracy | Not measured on a fixed set with the current question bank. | Fixed evaluation set and threshold, reported in the Testing Documentation. |
| Feedback location | The highlight covers a whole measure; `note_index` is shown as text. | Note-level coordinates. |
| Sessions | One token per user; logging out affects all devices; no automatic expiry. | Per-device session model. |
| Deployment | Compose runs on a team machine. No shared external server is defined in `compose.yaml`. | External server for testing. |
| Daily Training | The home key is disabled. No backend exists. | Team decision. |

## 6. References

- API contract v0.13.0 and OpenAPI: `docs/solfege-api/`
- Authentication implementation notes: `docs/solfege-api/AUTH-IMPLEMENTATION.md`
- Onboarding: `docs/ONBOARDING.md`
- Practice and Exam: `docs/PRACTICE-EXAM.md`, `docs/PRACTICE-LEVELS.md`, `docs/EXAM-CONTROLS.md`
- Mini-games: `docs/MELODY-RUN.md`, `docs/RHYTHM-PUZZLE.md`
- Classical library: `docs/CLASSICAL-EXAMS.md`
- Feature analysis: `docs/FEATURE-V1.md`, `docs/feature-v1/`
- Assets and licences: `docs/ASSETS.md`
- Notation rules: `backend/solfege/notation-rules-v1.txt`, `docs/NOTATION-REVIEW.md`
- [MusicXML 4.0 reference](https://www.w3.org/2021/06/musicxml40/)
- [AVAudioUnitSampler](https://developer.apple.com/documentation/avfaudio/avaudiounitsampler), [PencilKit](https://developer.apple.com/documentation/pencilkit)
