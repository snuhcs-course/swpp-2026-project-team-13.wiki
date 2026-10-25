# SORI - Design Documentation

Version 0.2 | 26 October 2026 | Iteration 2 update

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Logical design baseline for the Android/Kotlin + Django plan. No code existed yet; most technical choices were TBD. |
| 0.2 | 2026-10-26 | Rewritten from the implemented code (`main` @ `5899806`). Covers the iPad (SwiftUI) client and the Django REST + PostgreSQL + grading-worker backend; the OpenRouter AI integration; the system architecture diagram; architectural decisions with rationale; external libraries; client class diagram; ER diagram; state machines; API list; the submission/grading sequence; MusicXML and playback design; key implementation decisions; engraved correct-score images, notation-convention feedback (prompt v2) and selectable instrument voices from PR #5. |

This document is for the development team. It reflects `main` at commit `5899806` (merge of PR #5, 2026-10-26). Requirements and story IDs (US-xx, NFR-xx) refer to [Requirements & Specifications](Requirements-and-Specifications). Test plans and results are in [Testing Documentation](Testing-Documentation). The detailed wire contract is [`docs/sori-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/sori-api/API-CONTRACT.md) (v0.6.0) with [`openapi.json`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/sori-api/openapi.json).

## 2. System design

### 2.1 System architecture

SORI is a **client-server** system. The iPad app handles everything time-critical and offline-capable: score parsing, audio synthesis, the playback schedule and handwriting. The server owns content, attempts, submitted answers and AI grading. A separate worker process calls the external AI service so that HTTP requests never wait on the model.

```mermaid
flowchart LR
  subgraph iPad["iPad app (SwiftUI, iPadOS 17+)"]
    V["Views<br/>Home · Question · Exam · Result · History · Settings"]
    M["AppModel<br/>(ObservableObject, @MainActor)"]
    API["ExamAPI protocol"]
    H["HTTPExamAPI"]
    D["DemoExamAPI<br/>(offline mock)"]
    P["PianoPlayback<br/>AVAudioEngine + Sampler + Sequencer"]
    C["DrawingController<br/>PencilKit canvas + AnswerExporter"]
    S["LocalStore + TokenVault<br/>(files, Keychain)"]
    X["SORICore<br/>MusicXML parser · MIDI · models"]
    V --> M
    M --> API
    API --> H
    API --> D
    M --> P
    M --> C
    M --> S
    P --> X
    H --> X
  end
  subgraph Server["Docker Compose host"]
    A["Django 5.2 + DRF<br/>api service :8000"]
    W["Grading worker<br/>manage.py run_grading_worker"]
    DB[("PostgreSQL 17")]
    F[("answer_data volume<br/>PNG files")]
    CT[["content/<br/>MXL · templates · catalog<br/>engraved reference PNG"]]
    A --> DB
    A --> F
    A --> CT
    W --> DB
    W --> F
    W --> CT
  end
  OR["OpenRouter API<br/>(vision LLM)"]
  H -- "HTTPS/JSON REST /api/v1/<br/>Bearer token" --> A
  W -- "HTTPS (isolated child process)" --> OR
```

**Data flow (one attempt).**
1. The app lists questions and creates an attempt. The server stores a snapshot of the question and the playback plan.
2. The app downloads the score files (MXL) and the staff template (PNG) and verifies their hashes.
3. Audio is synthesized on the device from the MusicXML.
4. The learner writes on a PencilKit canvas. The drawing is saved locally.
5. On submit, the app exports one PNG (template + ink), uploads it, and submits its `answer_id`.
6. The server stores the answer and a `GradingJob` in one transaction.
7. The worker claims the job, sends the image and the correct MusicXML to OpenRouter, validates the JSON result and stores it.
8. The app polls `/result/` every 2 s, then downloads the pre-rendered correct-score PNG (hash-checked) and renders the score, the correct score above the cropped answer, and the feedback items.

### 2.2 Major components

| Component | Location | Responsibility |
| --- | --- | --- |
| Views | `frontend/IPadApp/IPadApp/Views/`, `ContentView.swift` | SwiftUI screens S1-S10, navigation split view, alerts. No business logic. |
| `AppModel` | `Services/AppModel.swift` | Single observable state holder: connection, question list, current session, busy/error state. Orchestrates attempt lifecycle, submission recovery, polling, foreground/background handling. |
| `ExamAPI` + `HTTPExamAPI` | `Core/ExamAPI.swift` | Typed REST client: JSON (snake_case), Idempotency-Key, retry with `Retry-After`, no redirects, size limits. |
| `DemoExamAPI` | `Services/DemoExamAPI.swift` | Same protocol, persistent local mock with bundled fixtures; every result is marked demo. |
| `MusicXMLParser`, `MXLContainer`, `MIDIFile` | `Core/MusicScore.swift` | Safe in-memory MXL unzip, restricted MusicXML profile parser, segment slicing, MIDI generation (with count-in track). |
| `PianoPlayback` / `PianoAudioGraph` | `Services/ScorePlaybackEngine.swift`, `PianoAudioGraph.swift` | Runs the playback plan: scale, count-in, segments, pauses; pause/resume; persists a cursor; recovers from audio-session interruptions. |
| `DrawingController`, `AnswerExporter` | `Services/AnswerCanvas.swift` | PencilKit canvas, tools, freeze/unfreeze, PNG export at 2× (2660 × 1692), template validation. |
| `AnswerSystemCrop`, `CompactAnswerView` | `Core/AnswerComparison.swift`, `Views/ResultView.swift` | Display-only crops of the two staff systems of the submitted PNG and projection of an annotation's measure box onto the crop. The stored PNG and coordinates are never modified. |
| `InstrumentVoice` + `instruments.json` | `Core/InstrumentVoice.swift`, `Resources/` | The four selectable voices (GM program numbers on the GeneralUser GS bank) and their gain; choice stored in `UserDefaults`. |
| `LocalStore`, `TokenVault` | `Services/LocalStore.swift` | Per-user/per-server folders (excluded from backup, file protection) for session JSON, drawing, frozen PNG, cached assets; token in Keychain. |
| `sori` Django app | `backend/sori/` | Models, views (13 endpoints), Bearer auth, error envelope, idempotency, playback-plan policy, grading, AI provider bridge, management commands. |
| `api` Django app | `backend/api/` | `GET /api/health/` for container health checks. |
| Grading worker | `sori/management/commands/run_grading_worker.py` | Long-running loop that claims queued jobs and executes them. |
| Content | `backend/content/` | `catalog.json`, versioned MXL per question, staff templates (+ layout JSON), `playback-settings.json`, original source XML, `engraving/` (MuseScore-rendered reference PNG/SVG + `manifest.json` keyed by the main MXL's SHA-256). |
| Tooling | `scripts/` | Asset building/validation, reference-image rendering (`build_score_previews.py`), pinned sound-bank download (`fetch_soundfont.py`), local setup, IPA packaging, live verification. |

### 2.3 Architectural decisions and rationale

| Decision | Alternatives considered | Rationale |
| --- | --- | --- |
| **Native iPad (SwiftUI + PencilKit)** instead of the Android client planned in v0.1. | Android tablet + stylus; web app. | PencilKit gives low-latency, pressure-aware ink and an exportable drawing model on every supported iPad with Apple Pencil. Handwriting is the core interaction (US-04), and a web canvas would add latency and offer no consistent stylus support. |
| **Client-server with grading on the server.** | On-device recognition; calling the AI directly from the app. | The AI key must never be on the device (NFR-07). Server-side jobs survive app closure (NFR-05) and give one place to log prompts, models and costs. |
| **REST + polling** for results. | WebSocket / server-sent events. | Grading takes about 45-120 s and the result is a single state change. Polling every 2 s is simple, works through LAN/NAT, and lets the learner leave and come back. The server sends `poll_after_ms` so the interval can change without an app update. |
| **Database-backed job queue + separate worker process.** | Celery/Redis; running the call inside the HTTP request. | PostgreSQL is already required. `SELECT … FOR UPDATE SKIP LOCKED` plus a lease (`lease_expires_at`) gives safe claiming and crash recovery without another service. HTTP workers stay free during long AI calls. |
| **AI call in an isolated child process** (`python -m sori.provider`). | Calling `urllib` in the worker thread. | A hard OS-level timeout (240 s) can kill a hung request. The API key is passed over stdin, never in arguments or logs. |
| **PostgreSQL**, not SQLite. | SQLite for simplicity. | Idempotency needs transaction-scoped advisory locks (`pg_try_advisory_xact_lock`), and job claiming needs `SKIP LOCKED`. |
| **Audio synthesized on the device from MusicXML** (MIDI + bundled SoundFont). | Streaming recorded audio per segment. | One small score file covers every segment and tempo. Playback works offline and starts without buffering. Segment boundaries are exact to the tick (NFR-02). |
| **Answer = PNG image of the handwriting**; MusicXML only for questions and recognized output. | Structured note entry producing MusicXML (v0.1 plan). | Matches the paper exam and removes a complex editor. The AI returns `recognized_musicxml` so structured comparison stays possible later. |
| **Single AI evaluation step.** | Rule-based first pass followed by AI correction (v0.1). | A rule-based pass would first need reliable recognition of the image. One vision call does recognition, comparison and feedback. Its accuracy is measured separately (Testing Documentation, Iteration 3). |
| **Docker Compose deployment** (db, api, worker). | Manual installation on the host. | The same environment runs on team members' Windows/Mac machines. The API entrypoint (`boot.py`) runs migrations, seeds the questions and issues a development token automatically. |
| **Pre-rendered correct-score images** (MuseScore Studio 4.6.3, fixed style `compact-v1`), linked by the main MXL's SHA-256. | Rendering MusicXML on the device; rendering on the server per request. | Professional engraving quality that the app's own renderer cannot match. Rendering stays out of the request and AI path. Keying by the immutable score hash means no database migration and no change to attempt snapshots. Courtesy accidentals are added only to the display copy; the answer MusicXML is untouched. |
| **Third-party sound bank (GeneralUser GS 2.0.3)** instead of the team's synthesized piano. | Keep `sori-piano-v2`; commercial samples. | More realistic piano and several timbres under a licence that allows bundling. The file (~31 MB) is downloaded from a pinned commit at build time and SHA-256-checked, so Git stays small; the licence ships inside the app. |
| **Notation rules as versioned prompt text** (`notation-rules-v1.txt`) stored with each job. | Hard-coded rules in code; no notation feedback. | Rules (accidentals, courtesy naturals, beaming by beat, rhythm notation) can be reviewed by musicians and versioned independently. Notation advice is kept separate from the score so a rule change cannot silently change grades. |
| **Developer Bearer tokens** (DRF `TokenAuthentication`, keyword `Bearer`). | Sign-up/login now. | Unblocked end-to-end testing in Iteration 2. Accounts are planned work (US-P1) and will issue the same token type. |

### 2.4 External libraries and services

| Side | Library / service | Version | Use |
| --- | --- | --- | --- |
| Server | Django | 5.2.18 | Web framework, ORM, migrations, admin |
| Server | Django REST framework (+ `authtoken`) | 3.18.3 | API views, parsers/renderers, token auth |
| Server | psycopg[binary] | 3.3.6 | PostgreSQL driver |
| Server | Pillow | 13.0.0 | PNG validation (mode, size, opacity) |
| Server | python-dotenv | 1.2.4 | `backend/.env` configuration |
| Server | PostgreSQL | 17 (alpine image) | Database |
| Server | Python | 3.14 (slim image) | Runtime |
| External | OpenRouter chat completions API | - | Vision LLM grading; default model `openai/gpt-6.1-sol`, reasoning effort `medium`, prompt `sori-feedback-2-notation-1` |
| Build tool | MuseScore Studio | 4.6.3 | Offline rendering of correct-score images (not needed at runtime) |
| Client | SwiftUI, PencilKit | iOS 17 SDK | UI, handwriting |
| Client | AVFoundation, AudioToolbox | - | `AVAudioEngine`, `AVAudioUnitSampler`, `AVAudioSequencer` |
| Client | FoundationXML, zlib, CryptoKit, Security | - | XML parsing, MXL inflate, SHA-256, Keychain |
| Client asset | GeneralUser GS (S. Christian Collins) | 2.0.3, pinned commit `684543d` | SF2 sound bank for the four voices; original licence bundled and shown in settings |
| Client asset | `sori-click-v1.wav` (and legacy `sori-piano-v1/v2.sf2`) | team-generated | Count-in click; earlier synthesized piano kept as a verification asset |

No third-party Swift packages are used; the only third-party runtime asset is the sound bank. `SORICore` (the `Core/` folder) is also built as a Swift package (`frontend/Package.swift`) so it can be used without the app target.

## 3. Design details

### 3.1 Client structure

The client follows an **MVVM-style** structure. A single `AppModel` acts as the view model for all screens; views observe its `@Published` state and call its async methods. Two protocol seams let implementations be swapped: `ExamAPI` (HTTP vs. demo) and `ScorePlaybackEngine` (the playback engine). `ScoreRenderer` plays the same role for rendering the correct score.

```mermaid
classDiagram
  class AppModel {
    +screen: Screen
    +questions: [QuestionSummary]
    +session: SessionRecord?
    +history: [SessionRecord]
    +demo: Bool
    +correctScoreImage: UIImage?
    +selectedVoice: String
    +connect(token)
    +choose(id)
    +begin()
    +start()
    +submit()
    +poll()
    +retryGrading()
    +background()
    +foregroundAgain()
    +selectVoice(id)
  }
  class ExamAPI {
    <<protocol>>
    +profile()
    +questions(page)
    +question(id)
    +createAttempt(question, key)
    +start(id)
    +upload(id, png, clientId, layout, key)
    +submit(id, answerId, key)
    +result(id)
    +retryGrading(id, key)
    +asset(url, authenticated, limit)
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
    +restore(cursor)
    +invalidateAudio()
  }
  class DrawingController {
    +canvas: PKCanvasView
    +erasing: Bool
    +penWidth: CGFloat
    +freeze(Bool)
    +undo()
    +redo()
  }
  class AnswerExporter {
    +png(template, drawing, layout)$
    +validateTemplate(data, layout)$
  }
  class LocalStore {
    +save(SessionRecord)
    +load(id)
    +all()
    +write(data, name, id)
    +pending()
  }
  class SessionRecord {
    attempt: Attempt
    cursor: PlaybackCursor
    frozen: Bool
    clientAnswerId, uploadKey, submitKey: UUID?
    uploaded: Answer?
    grading: Grading?
  }
  class MusicXMLParser {
    +parseMXL(data, asset)$
  }
  class MusicScore {
    timeSignature
    measures
    +segment(from, through)
  }
  class MIDIFile {
    +make(events, totalTicks, tempo)$
    +withCountIn(...)$
  }
  AppModel --> ExamAPI
  ExamAPI <|.. HTTPExamAPI
  ExamAPI <|.. DemoExamAPI
  AppModel --> PianoPlayback
  ScorePlaybackEngine <|.. PianoPlayback
  AppModel --> DrawingController
  AppModel --> LocalStore
  AppModel ..> AnswerExporter
  LocalStore --> SessionRecord
  PianoPlayback ..> MusicScore
  PianoPlayback ..> MIDIFile
  MusicXMLParser ..> MusicScore
```

`AppModel.run(label:operation:)` serializes user actions. Only one operation runs at a time, and the busy overlay blocks repeated taps, so attempts cannot be created twice from double taps.

### 3.2 Backend modules

| Module | Responsibility |
| --- | --- |
| `models.py` | Seven models (section 3.3). |
| `views.py` | Function-based DRF views for the 13 endpoints; ownership check (`owned`) returns 404 for other users' attempts; PNG validation with Pillow. |
| `idempotency.py` | `run_idempotent`: advisory lock per (user, method, path, key) → replay stored response or execute and store. |
| `playback.py` | Playback policy: tempo ranges per meter (`content/playback-settings.json`), plan v4 builder, duration calculation. |
| `assessment.py` | Pure (no DB) result JSON schema and `validate_result`: shape, ranges, note positions, measure → bounding-box mapping from the sheet layout. |
| `grading.py` | `claim_job`, `execute_job` (builds the provider payload from prompt v2 + notation rules, stores the result). |
| `engraving.py` | Loads `content/engraving/manifest.json` and finds the reference image for a question by its main MXL hash. |
| `provider.py` | Child-process HTTP call to OpenRouter with size limit and error classification. |
| `errors.py` | `ContractError`, uniform error envelope `{error:{code,message,fields,retry_after_ms}, request_id}`, `X-Request-ID` middleware, upload-size guard. |
| `renderers.py`, `presentation.py` | Binary renderers (MXL, PNG) and JSON shaping of questions/attempts/grading. |
| `authentication.py` | `BearerAuthentication` (DRF token with `Bearer` keyword). |
| `management/commands/` | `seed_questions` (hash-checked, immutable versions), `issue_dev_token`, `run_grading_worker`. |

### 3.3 Data model

```mermaid
erDiagram
  USER ||--|| USERPROFILE : has
  USER ||--o{ ATTEMPT : makes
  USER ||--o{ IDEMPOTENCYRECORD : sends
  QUESTION ||--|{ QUESTIONVERSION : versions
  QUESTIONVERSION ||--o{ ATTEMPT : "is taken in"
  ATTEMPT ||--o{ ANSWER : uploads
  ATTEMPT ||--o{ GRADINGJOB : "is graded by"
  ANSWER ||--o{ GRADINGJOB : "is input of"
  ATTEMPT |o--o| ANSWER : "submitted_answer"
  ATTEMPT |o--o| GRADINGJOB : "current_job"

  USERPROFILE {
    uuid id PK
    string display_name
    string learning_goal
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
  ATTEMPT {
    uuid id PK
    int user_id FK
    int question_version_id FK
    json question_snapshot
    json playback_plan
    string status "ready|in_progress|submitted"
    string grading_mode
    string grading_version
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
  GRADINGJOB {
    uuid id PK
    uuid attempt_id FK
    uuid answer_id FK
    string status
    string stage
    string model
    string reasoning_effort
    string prompt_version
    text prompt_text
    int score "0-100 or null"
    float pitch_accuracy
    float rhythm_accuracy
    json feedback
    json annotations
    json failure
    text recognized_musicxml
    json usage
    json raw_response
    datetime lease_expires_at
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
- **Snapshots.** `Attempt.question_snapshot` and `playback_plan` are copied when the attempt is created. Later changes to a question or to the tempo policy therefore never affect an attempt in progress. `QuestionVersion` rows and their files are immutable; `seed_questions` refuses to change an existing version.
- **Reproducibility.** Each `GradingJob` stores the exact prompt text, model, reasoning effort, token limits, usage and the raw provider response. Any result can be audited and its cost recalculated.
- **Files.** Answer images live in the `answer_data` volume (`MEDIA_ROOT`) and are served only through the authenticated `…/answers/{id}/image/` view. No public media route exists.
- `on_delete=PROTECT` on question versions, answers and jobs keeps evidence from being removed by cascades.

### 3.4 State machines

```mermaid
stateDiagram-v2
  direction LR
  [*] --> ready: POST /attempts/
  ready --> in_progress: POST /start/
  in_progress --> in_progress: POST /answers/ (upload, may repeat)
  in_progress --> submitted: POST /submit/ + create GradingJob
  submitted --> [*]
```

```mermaid
stateDiagram-v2
  direction LR
  [*] --> queued: submit / retry
  queued --> processing: worker claim (lease = timeout + 30 s)
  processing --> completed: valid result, score 0-100
  processing --> needs_review: model cannot read handwriting
  processing --> failed: timeout / provider error / invalid JSON / lease expired
  failed --> [*]: retryable → POST /grading-retries/ creates a NEW job (max 3 per attempt)
```

A late result from an old job cannot overwrite a newer one. `execute_job` updates the row only while `status = processing` and the job is still `attempt.current_job`.

### 3.5 API

Base path `/api/v1/`; JSON in snake_case; `Authorization: Bearer <token>`; `Idempotency-Key: <uuid>` on every POST that creates something.

| Method | Path | Success | Purpose |
| --- | --- | --- | --- |
| GET / PATCH | `me/` | 200 | Profile and learning goal |
| GET | `questions/?page=&page_size=` | 200 | Paginated question summaries |
| GET | `questions/{id}/` | 200 | Question detail, sheet layout, score asset URLs + hashes |
| GET | `questions/{id}/versions/{v}/scores/{main\|scale}/` | 200 | MXL bytes |
| GET | `questions/{id}/versions/{v}/display/` | 200 | Pre-rendered correct-score PNG (`ETag` = SHA-256); described by the optional `correct_score` object in question/attempt JSON |
| POST | `attempts/` | 201 | Create attempt for `question_id` + `question_version` (409 if the version changed) |
| GET | `attempts/{id}/` | 200 | Attempt state (used for recovery) |
| POST | `attempts/{id}/start/` | 200 | Start timer (repeat-safe) |
| POST | `attempts/{id}/answers/` | 201 | Multipart PNG upload (`image`, `client_answer_id`, `answer_format_version`, `sheet_layout_id`) |
| GET | `attempts/{id}/answers/{answer_id}/image/` | 200 | Uploaded PNG |
| POST | `attempts/{id}/submit/` | 202 | Pin `answer_id`, create grading job |
| GET | `attempts/{id}/result/` | 200 | Grading status/result |
| POST | `attempts/{id}/grading-retries/` | 202 | New job for the same answer |
| GET | `/assets/sheets/{layout_id}.png` | 200 | Public blank staff template |
| GET | `/api/health/` | 200 | Health check |

Main error codes: `VALIDATION_ERROR`, `AUTHENTICATION_REQUIRED`, `RESOURCE_NOT_FOUND`, `QUESTION_VERSION_MISMATCH`, `ATTEMPT_NOT_STARTED`, `ATTEMPT_ALREADY_SUBMITTED`, `IMAGE_TOO_LARGE`, `INVALID_IMAGE_FORMAT`, `IMAGE_DIMENSIONS_MISMATCH`, `SHEET_LAYOUT_MISMATCH`, `ANSWER_ID_REUSED`, `IDEMPOTENCY_KEY_REUSED`, `REQUEST_IN_PROGRESS`, `NOT_SUBMITTED`, `GRADING_IN_PROGRESS`, `GRADING_NOT_RETRYABLE`. Grading failures inside a 200 result use `ENGINE_UNAVAILABLE`, `RECOGNITION_TIMEOUT`, `GRADING_INTERNAL_ERROR`.

### 3.6 Submission and grading sequence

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
    App->>LS: save drawing, export PNG, generate clientAnswerId + uploadKey + submitKey, frozen = true
    App->>API: POST answers/ (Idempotency-Key = uploadKey)
    API->>DB: Answer (sha256, size) + IdempotencyRecord
    API-->>App: 201 receipt (checked: sha256, size, 2660×1692, layout)
    App->>API: POST submit/ {answer_id} (Idempotency-Key = submitKey)
    API->>DB: one transaction: Attempt.submitted, GradingJob(queued)
    API-->>App: 202 grading (queued)
  end
  loop every 2 s while queued/processing
    App->>API: GET result/
  end
  Wk->>DB: claim job (FOR UPDATE SKIP LOCKED, set lease)
  Wk->>AI: image + correct MusicXML + prompt, JSON schema (child process, 240 s)
  AI-->>Wk: JSON result
  Wk->>DB: validate → completed / needs_review / failed
  App->>API: GET result/ → completed
  App-->>U: score, feedback, annotated answer, correct score
```

If the connection drops at any step after `frozen = true`, "제출 복구" repeats from the first missing step with the **same** bytes and keys. The server then returns the stored receipts (`Idempotency-Replayed: true`) instead of creating duplicates.

### 3.7 Music representation and playback

- **Score profile `sori-monophonic-v2`.** MusicXML 4.0 in an MXL container with exactly three entries (`mimetype`, `META-INF/container.xml`, `score.xml`); ≤ 1 MiB compressed, ≤ 4 MiB uncompressed. One part (`P1`), treble clef, C major, 4/4 · 3/4 · 6/8. Supported: whole to 16th notes and rests, dots, accidentals, ties, 3:2 triplets, beams. No chords, voices, pickups or mid-score meter/tempo changes. The parser rejects external entities and unexpected structure (`SafeXML`).
- **Time base.** Integer 480 PPQ throughout. A measure is `numerator × 480 × 4 / denominator` ticks (1920 for 4/4, 1440 for 3/4 and 6/8). Ties are merged before slicing. A segment [a, b] covers ticks [(a−1)·M, b·M); notes that cross a boundary are clipped to the overlap.
- **Playback plan v4** (built by `playback.py`, frozen in the attempt): 2 s delay → scale (2 or 3 bars) → 2 s → count-in + full 1-8 → 9 partial segments with 20 s pauses → count-in + full 1-8 → 120 s. Tempo defaults: 80 BPM for 4/4 and 3/4 (quarter note, range 72-96); 55 BPM for 6/8 (dotted quarter, range 48-66). `allow_manual_replay = false`; `interruption_policy = restart_current_segment`.
- **Audio engine.** One `AVAudioEngine` with two `AVAudioUnitSampler`s (the GeneralUser GS bank at the selected voice's program, and the click) and one reused `AVAudioSequencer`. Recreating sequencers between segments caused native audio errors during manual testing. Count-in and melody are written as one format-1 MIDI file, so there is no gap. The graph is rebuilt after interruptions, media-service resets or route changes (headphones unplugged → pause).
- **Cursor persistence.** `PlaybackCursor` (step index, phase, remaining pause) is saved after every transition. After app relaunch, the exam resumes at the saved step, but only after explicit user input.

### 3.8 AI grading

- **Input.** System prompt `grading-prompt-v2.txt` + `notation-rules-v1.txt` (version `sori-feedback-2-notation-1`; the full text is stored in each job), the correct `score.xml` as text, and the answer PNG as a base64 data URL (`detail: high`). The prompt tells the model to transcribe what is visible and not to correct it toward the answer, to report uncertainty as `needs_review`, to treat an empty answer as completed with 0 points, to write feedback in Korean using measures 1-8 and note positions, and to ignore any instructions that appear inside the image. Rules N1-N8 cover accidental scope, courtesy naturals (suggestion only), ♮/♭/♯ recognition, beaming by beat (3+3 in 6/8), rhythm notation, locations, scoring and preserving the student's notation.
- **Output.** Strict JSON schema: `status`, `recognized_musicxml`, `score` (int 0-100), `pitch_accuracy`, `rhythm_accuracy`, `feedback{summary, recommendations[]}`, `annotations[{type, measure, note_index, end_note_index, message}]`. Annotation types: `pitch_error`, `rhythm_error`, `missing_note`, `extra_note`, `recognition_uncertain`, `notation_error`, `notation_suggestion`. `note_index`/`end_note_index` count notes and rests from the left within the measure (1-128). Notation items are not deducted from the score.
- **Server validation** (`validate_result`) checks key sets, ranges, lengths, counts and measure numbers. Any violation becomes `GRADING_INTERNAL_ERROR` (retryable).
- **Coordinates are never taken from the model.** The server maps each annotated measure to a normalized bounding box using the template's layout JSON (barline x positions, staff line y ± 90 px).
- **Cost and safety.** No automatic retries; `AI_MAX_JOBS_PER_ATTEMPT = 3`; output limit 16,000 tokens; response limit 4 MiB.

### 3.9 Important implementation decisions

| Topic | Decision | Reason |
| --- | --- | --- |
| Idempotency | Every create/upload/submit/retry carries a client-generated UUID key. The server hashes the body and replays the stored response; a different body with the same key → 409. | Mobile networks lose responses. A retry must never create a second attempt, answer or paid AI job. |
| Local persistence | Session JSON, raw `PKDrawing`, frozen `submission.png`, cached MXL/template in `Application Support/SORI/<sha256(scope)>/<attempt>/`. Excluded from backup, file protection `completeUntilFirstUserAuthentication`, atomic writes. | Recovery after a crash or relaunch. Data is separated per server and user, and private. |
| Asset caching | Cache hit only when SHA-256 matches; downloads are checked against the hash before they are written. | Stale or tampered files cannot be used. Parser changes rebuild derived data from the verified source. |
| Network client | Redirects refused; tokens sent only to the API origin; 401 stops retries; 5xx/429/`REQUEST_IN_PROGRESS` and transient connection errors retried up to 2 times with exponential backoff, honouring `Retry-After` / `retry_after_ms`. | Prevents token leakage and retry storms. |
| Template bytes | Staff template bundled as `.pngdata` so Xcode does not re-compress it. | Keeps the published SHA-256 valid inside the app. |
| Timer | `AdvisoryClock` counts down on monotonic time (`mach_continuous_time`), synchronized from the server's `recommended_end_at − server_time` on every attempt fetch. Advisory only. | Device clock changes do not affect it. Exam pressure without losing a late answer (US-03 AC 4). |
| Concurrency | `@MainActor` for all UI-facing state; `AppModel.run` allows one operation at a time; worker uses row locks and leases. | No data races in SwiftUI state; at most one worker owns each job. |
| Result comparison | The correct score (pre-rendered PNG) is shown above the answer cropped to its two staff systems (`AnswerSystemCrop`); a selected annotation's measure box is projected onto the crop. The full original is one tap away. | Easier visual comparison without altering the submitted evidence. |
| Demo mode | `DemoExamAPI` implements the same protocol with bundled fixtures and stores attempts locally. | Lets the whole UI run with no server (demo video, UI checks) without special cases in the views. |

## 4. Design patterns (Iteration 5)

To be completed in Iteration 5. Candidates already visible in the code: **Strategy/Adapter** through the `ExamAPI` protocol (`HTTPExamAPI`, `DemoExamAPI`), **Observer** through `ObservableObject`/`@Published` (MVVM), the **Idempotent Receiver** pattern in `run_idempotent`, and the **Template Method**-like `AppModel.run` wrapper.

## 5. Known limitations and next design work

| Area | Current state | Planned change |
| --- | --- | --- |
| Authentication | Developer tokens issued by `issue_dev_token`. | Sign-up/login endpoints and screens (US-P1). |
| Web server | Compose `api` service runs Django `runserver --noreload`. | Use a production WSGI/ASGI server (e.g. gunicorn) before any public deployment. |
| History | Stored only on the device. | `GET /attempts/` list endpoint + server-backed history screen (US-P3). |
| Content | 3 questions seeded from `catalog.json`. | Review workflow and more questions (US-P2). |
| AI accuracy | Not yet measured on a fixed set; notation rules (prompt v2) untested on real handwriting. | Frozen evaluation set and thresholds in Iteration 3; cases in `docs/NOTATION-REVIEW.md`. |
| Feedback location | Highlight is the whole measure; `note_index` is shown as text only. | Note-level coordinates in the image (deferred). |

## 6. References

- API contract v0.6.0 and OpenAPI: `docs/sori-api/`
- Assets (MuseScore rendering, sound bank, licence): `docs/ASSETS.md`
- Notation rules and review cases: `backend/sori/notation-rules-v1.txt`, `docs/NOTATION-REVIEW.md`
- MusicXML/MXL architecture note: `docs/sori-api/MXL-ARCHITECTURE.md`
- Frontend decision log: `docs/sori-frontend-decisions.md`
- [MusicXML 4.0 reference](https://www.w3.org/2021/06/musicxml40/)
- [AVAudioUnitSampler](https://developer.apple.com/documentation/avfaudio/avaudiounitsampler), [PencilKit](https://developer.apple.com/documentation/pencilkit)
