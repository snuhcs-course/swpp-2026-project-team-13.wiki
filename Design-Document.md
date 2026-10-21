# solfege - Design Documentation

Version 0.1 | 21 October 2026 | Design baseline draft

## 1. Document revision history and design status

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Initial design baseline covering system responsibilities, MusicXML exchange, reviewed content delivery, evaluation, conceptual data relationships, interfaces, and implementation dependencies. |

This document is intended for the development team. It explains how the responsibilities in [Requirements & Specifications](Requirements-and-Specifications.md) fit together and what must be agreed before implementation. Story identifiers and product decisions O-01 through O-12 refer to that document.

No repository or application code exists in this baseline. Component names and data concepts are explanatory labels, not existing modules, Django models, database tables, or API names. **Confirmed** identifies an agreed choice; **TBD** identifies an unresolved decision. The diagrams express logical responsibilities rather than a deployment topology or an approved database schema. Test plans and execution results are maintained separately.

## 2. System design

### 2.1 Architecture and major responsibilities

The system has an Android/Kotlin client and a Django backend. The client presents the learning experience; the backend provides the application-facing boundary for accounts, reviewed content, session operations, and review/history access. The location of mechanical grading is still open.

![Logical architecture and content preparation flow](assets/system-architecture.png)

| Component or responsibility | Role | Important open details |
| --- | --- | --- |
| Android client | Account screens, mode navigation, playback, answer entry, result presentation, and history browsing. | UI toolkit, presentation architecture, notation editor, rendering, and device support. |
| Django backend | Account access, bank-content delivery, session/review/history support, and coordination of AI review. | API framework, authentication, state ownership, processing model, and deployment. |
| Question bank | Registered content available for learner sessions, including score and playback material. | Database schema, media storage, item versioning, selection policy, and access to correct answers. |
| Content preparation | Advance AI generation, automatic checks, development-team review, and registration. | Generation tooling, validation rules, reviewer interface, and publication permissions. |
| Mechanical grading | First-pass scores and correctness. | Execution location, comparison model, algorithm, and scoring rules. |
| AI review | Review of musical differences, optional correction of scores/correctness, and contextual feedback. | Provider/model, input/output contract, correction policy, timing, and failure handling. |
| Learning records | Completed-session answers, evaluation, and feedback available for later review. | Persistence, retention, pagination, version references, and cross-device behavior. |

The boxes do not imply separate services or deployment processes. REST, WebSocket, an asynchronous queue, a particular hosting platform, and any database engine remain unselected.

### 2.2 Architectural decisions and rationale

| Decision | Rationale and design consequence |
| --- | --- |
| Android client in Kotlin; Django backend. | These are the agreed technologies and divide the two developers' main responsibilities. They establish the client/server boundary without selecting UI or API frameworks. |
| Pre-generated, checked, and reviewed bank content. | Content is prepared before delivery so that automatic validation and team review occur before learners receive it. Starting a session selects registered content. |
| MusicXML score-file interchange in both directions. | Client and backend share an agreed format for score delivery and notation answers. Editor UI, internal storage, and audio formats remain independent decisions. |
| Mechanical first pass followed by AI review. | Initial evaluation can be reviewed for nuanced musical differences. AI may change scores and correctness as well as explain its assessment. |
| Feedback depth follows the learning mode. | Daily receives concise consolidated feedback; Exam receives deeper feedback after submission. Practice also receives AI review and meaningful feedback. |
| Exam on supported Android tablets, without a paid entitlement. | The device boundary is part of the current product scope, while payment is deferred. Tablet classification remains open. |
| Active sessions end on app closure or network disconnection. | A subsequent attempt starts from the beginning. Draft auto-save text cannot establish resumable sessions. |
| GitHub collaboration with one frontend and one backend owner. | Responsibility is divided by client/backend implementation, while API, data, and evaluation agreements remain shared. Repository layout and collaboration policies are TBD. |

These rationales explain the confirmed choices. They do not claim comparative performance measurements or implementation outcomes.

### 2.3 External dependencies and patterns

Django is the only selected application framework. Kotlin and Android are the client technology choices, and MusicXML is the score interchange standard. Dependency versions have not been selected. No additional library or SDK is recorded as an implemented dependency.

| Area | Current status |
| --- | --- |
| Client UI, navigation, notation rendering, and audio libraries | TBD. |
| API framework and authentication libraries | TBD. |
| MusicXML parsing and validation libraries | TBD. |
| AI provider, model, and SDK | TBD. |
| Database driver, storage SDK, and deployment tooling | TBD. |
| Internal design patterns | No implementation-level pattern is selected or implemented. MVVM, Repository, and other patterns remain options. |

The client/server boundary is confirmed at the architectural level. Detailed pattern documentation must reflect actual implementation: the relevant module, motivating problem, alternatives, benefit, component roles, and representative code. There is no implementation evidence to document yet.

## 3. Data flow and session behavior

### 3.1 Learner flow

1. The client collects account credentials and presents Daily, Practice, Exam, and history entry points.
2. Session operations obtain already registered bank questions. Selection rules, configuration, and no-content handling are TBD.
3. The client presents reference tones or question audio and collects option selections or notation answers. Server-to-client and client-to-server score files use MusicXML.
4. Mechanical grading creates the initial evaluation. Its execution location and submission granularity are TBD.
5. AI reviews the mechanical result and musical evidence. It may adjust score/correctness and supplies mode-appropriate feedback.
6. Completed-session information supports review and learning-history access. The exact persistence and review-availability policy are TBD.

### 3.2 Content preparation flow

The confirmed order is **advance AI generation -> automatic rule checks -> development-team review -> bank registration**. Registration makes content available for later learner delivery. A learner action does not trigger live generation.

Automatic rules, thresholds, review criteria, rejection/edit workflows, content versions, and publication permissions require decisions. No administrator website, Django admin workflow, command-line tool, or background queue has been chosen.

Actual past-exam questions are mandatory content. Acquisition, source metadata, representation, and intake remain TBD. The architecture's past-exam intake identifies a dependency; it does not claim a connected source. Actual past questions remain distinguishable from generated mock content.

### 3.3 Daily progression and evaluation visibility

![Daily progression and evaluation stages](assets/daily-flow.png)

Daily follows interval target finding, Melody Memory, and rhythm training. The interval game contains both note-name choices and notation answers. The rhythm game contains both pattern choices and single-line notation answers. Their internal format order and question counts are TBD.

Melody Memory presents every melody before enabling answer entry; answers preserve the original melody order. Each Daily game-end screen shows mechanical correctness. After all three games, AI may adjust evaluation and provides concise consolidated feedback. Individual answers do not reveal correctness while their game is in progress.

Initial and AI-adjusted results can differ. The domain model must distinguish those outcomes; their storage structure, displayed wording, and versioning policy remain open.

### 3.4 Practice, Exam, and interruption

| Mode or event | Confirmed behavior | Unresolved design |
| --- | --- | --- |
| Practice | Select available reviewed bank content; use mechanical grading followed by AI review and feedback. | Filters, progression, completion, and whether/when the initial result is displayed separately. |
| Exam | Run only on supported Android tablets; offer mock and actual past questions without a purchase requirement. Withhold correctness and feedback until submission; provide deeper AI review afterward. | Device classification, timing, expiry, replay limits, submission behavior, and initial-result presentation. |
| App closure or network disconnection during any active mode | End the active session. A new attempt begins from the start. | Closure versus backgrounding, detection thresholds, authoritative state, messaging, quotas, and abandoned records. |

Backgrounding alone has not been defined as app closure. Session termination is a conceptual outcome rather than a chosen database status value. Feedback failure and network-disconnection handling require separate policies; an AI processing error does not itself define a disconnection event.

## 4. Data model and musical representation

### 4.1 Conceptual domain relationships

![Conceptual domain relationships; database schema remains undecided](assets/domain-model.png)

Persistent question-bank content and learning history are required. The diagram identifies domain relationships without fixing table cardinalities, fields, keys, Django models, or migrations. No database engine or approved ER schema exists yet.

| Concept | Information needed | Schema decisions still needed |
| --- | --- | --- |
| Account | Email/password access and association with learning records. | User model, normalization, uniqueness, credential/session policy, retention, and deletion. |
| Question/content | Mode/task, prompt, reference, playback material, and MusicXML score material. | Internal representation, supported notation, assets, item versions, and correct-answer protections. |
| Bank registration | Automatic-check outcomes and team review before delivery. | Review identity, status model, edit/rejection history, and publication permissions. |
| Past-exam source | Identification of actual source content separately from mock content. | Acquisition, provenance metadata, formats, and content links. |
| Learning session | Mode, participating questions, progression, completion, and reviewable outcome. | Identifiers, timestamps, state ownership, content snapshots/version references, and abandoned attempts. |
| Learner answer | Selected option or MusicXML notation answer associated with a task. | Metadata, ordering, validation, musical support, and submission granularity. |
| Evaluation result | Initial mechanical outcome and subsequent AI-adjusted score/correctness. | Comparison evidence, correction limits, result versions, and error locations. |
| Feedback | Musical explanations and correction context at the required mode-specific depth. | Input/output shape, provider metadata, historical inputs, storage, and retention. |

### 4.2 MusicXML interchange

Score files delivered by the backend and notation-answer score files submitted by the client use MusicXML. This choice does not select the editor, database storage format, audio format, option-selection payload, or learner-facing file workflow.

MusicXML represents pitch using diatonic step, chromatic alteration, and octave. This can retain spelling and register, including C-sharp versus D-flat. The design implication is to keep original notation distinctions available for evaluation rather than discard them before AI review. Exact equivalence and internal comparison rules are TBD. See the [MusicXML pitch reference](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/pitch/).

The standard distinguishes uncompressed MusicXML from compressed MXL containers. The project has not selected compression support or a MusicXML version. The linked 4.0 documentation is reference material rather than an adopted version. See the [compressed MXL tutorial](https://www.w3.org/2021/06/musicxml40/tutorial/compressed-mxl-files/).

Before a concrete file contract is approved, the developers need agreement on version/profile, root structure, supported elements, validation, size limits, file transfer, and associated metadata. Melody order must remain available, and rhythm answers represent the requested single-line pattern. Pitch, duration, rests, ties, and accidental entry remain input-design decisions.

## 5. Interface responsibilities and API capabilities

### 5.1 Client/backend responsibility boundary

| Area | Client responsibility | Backend/content responsibility | Shared decision |
| --- | --- | --- | --- |
| Accounts | Collect credentials and expose login/logout. | Authenticate and support account access. | Credential rules, authentication protocol, access lifecycle, and errors. |
| Playback | Present audio and learner controls. | Supply or identify registered playback content. | Audio format, synthesis/files, caching, and replay enforcement. |
| Score exchange | Receive MusicXML and submit notation answers as MusicXML. | Deliver and receive score files for learning and evaluation. | Support profile, validation, transport, metadata, and submission granularity. |
| Sessions | Present stages and reveal evaluation only at permitted times. | Support session operations and completed review/history. | State authority, transitions, completion, and interruption detection. |
| Grading | Display initial Daily correctness at game end. | Support the mechanical evaluation responsibility. | Execution location, comparison, partial credit, and score formula. |
| AI review | Present adjusted evaluation and feedback. | Coordinate review that can adjust scores/correctness. | Inputs, correction limits, output structure, failures, and access control. |
| Content preparation | No learner-triggered live generation action. | Prepare, check, review, and register content. | Tooling, publication permissions, and version/audit model. |

### 5.2 API capability map

These are logical capabilities, not approved HTTP paths, verbs, JSON fields, or status codes. Each contract depends on the associated product decisions.

| Capability and related stories | Logical input | Logical output | Contract decisions |
| --- | --- | --- | --- |
| Register, log in, log out: US-A01/A02 | Credentials or current authentication context. | Access outcome or ended access. | Validation, authentication/session model, errors, and account lifecycle. |
| List available learning content: US-P01/X01/X02 | Mode and approved selection conditions. | Registered content or available selections. | Filters, pagination, device access, media, and no-content behavior. |
| Start learning session: US-D01/P01/X01 | Mode, configuration, and selected content. | Session context and ordered material. | State authority, identifiers, bank selection, and interruption rules. |
| Submit answers or complete a stage: US-I01/M01/R01/E01/F01/MX01 | Session context and option selections or MusicXML score files. | Submission outcome and permitted initial evaluation. | File/metadata contract, validation, ordering, repeated submissions, and grading. |
| Complete or review session: US-F02/X01 | Completed or submitted session and evaluation evidence. | AI-adjusted outcome and mode-specific feedback. | Review timing, correction limits, versions, failures, and access protections. |
| Browse learning history: US-H01 | Authenticated learner context and any approved filters. | Completed entries and access to recorded reviews. | Fields, ordering, retention, pagination, and cross-device behavior. |
| Register reviewed content: US-C01 | Draft content, automatic checks, and team review. | Content available for learner delivery. | Reviewer tooling, permissions, revision, registration, and version rules. |

Interruption behavior in US-S01 affects session operations across modes. The contract must also respect tablet access and evaluation-visibility restrictions. Payment, entitlement purchase, live learner-triggered generation, diagnostic assessment, and a separate AI recommendation service are outside the current API scope.

## 6. Evaluation, content validation, and AI

### 6.1 Mechanical first-pass grading

Mechanical grading produces the initial score and correctness before AI review. It does not establish raw XML string comparison or a rule that every enharmonic spelling difference is wrong.

The following algorithm choices are TBD: comparison dimensions, pitch and duration representation, note/sequence alignment, partial credit, octave treatment, enharmonic treatment, rhythmic tolerance, error locations, and numeric score formula. The execution location and intermediate data structures are also open.

### 6.2 AI review and score correction

AI receives the mechanical outcome and the musical evidence selected by the eventual contract. It may adjust scores and correctness and explain nuanced differences. Daily review follows all three games; Exam review follows submission. Practice also uses the same two-stage evaluation pipeline.

Correction criteria, adjustment limits, required evidence, contradictory outcomes, result versions, and failure handling are TBD. No specific provider, model, prompt, queue, polling process, streaming connection, retry strategy, or fallback message is selected.

Daily feedback is concise; Exam feedback is deeper; Practice feedback must be meaningful for the selected task. Exact lengths, categories, output schema, and generation timing are open. Earlier-session comparisons appear in the wireframe, but historical input selection and comparison windows are not confirmed. Diagnostic feedback is conditional on future introduction of that deferred feature.

### 6.3 Question validation and registration

Advance generation, automatic checks, team review, and registration form the publication boundary for generated content. A draft becomes learner-deliverable only after the required checks and review. Acceptance thresholds, validation algorithms, review criteria, rejected-draft handling, edits, and re-registration require design decisions.

The workflow also needs a source-aware intake design for actual past questions. It must preserve the distinction between actual past content and generated mock content without assuming an acquisition source or storage format.

## 7. Implementation decisions still open

| Area | Current position | Decisions required |
| --- | --- | --- |
| Android structure | Kotlin fixed. | UI toolkit, presentation pattern, navigation, notation rendering/editor, accessibility, and supported devices. |
| Backend structure | Django fixed. | Project organization, API framework, authentication, and session-state authority. |
| Persistence and media | Bank content and completed history are required. | Database, schema, file/media storage, content snapshots, retention, and deletion. |
| Audio and notation | MusicXML exchange fixed. | Support profile, validation, synthesis or recorded audio, playback formats, and caching strategy. |
| Execution and concurrency | Responsibilities are identified. | Hosting, processing boundaries, generation tooling, concurrent submissions, AI processing, and failure recovery. |
| Security and privacy | Accounts and AI review are in scope. | Access rules, credential policy, answer protections, AI data sharing, and lifecycle controls. |
| Quality targets | No numerical target selected. | Latency, audio quality, AI turnaround, load, capacity, availability, and minimum device configurations. |
| Repository workflow | GitHub and separate frontend/backend ownership fixed. | Repository structure, branch/PR policy, dependency management, and automation. |

The full product decision register is [Requirements & Specifications, Section 8](Requirements-and-Specifications.md#8-open-product-and-technical-decisions). Open implementation choices are not approved defaults.

## 8. Development responsibilities and dependency order

| Owner | Main responsibilities | Shared agreements |
| --- | --- | --- |
| Frontend developer | Android/Kotlin screens, navigation, playback, notation input, MusicXML exchange, evaluation presentation, and history UI. | MusicXML profile, API behavior, input rules, session transitions, and device classification. |
| Backend developer | Django application boundary, accounts, reviewed content delivery, content preparation support, session/review/history support, and AI integration. | Evaluation policy, content model, API contract, persistence, and feedback data. |
| Both developers | Resolve product gaps, review content, establish the repository, and keep requirements and design consistent. | Product policies, data contracts, and cross-component behavior. |

A proposed dependency order is:

1. Agree on notation-input requirements, the MusicXML support profile, mechanical comparison rules, and AI correction policy.
2. Agree on a small complete client/backend contract, including authentication, content delivery, submissions, evaluation visibility, and failure behavior.
3. Define the necessary persistence and asset representation, then implement a complete learner path using reviewed bank content.
4. Extend the agreed behavior across Daily, Practice, Exam, and history, resolving each mode's remaining decisions.
5. Align wireframe text and controls with bank delivery, free Exam access, input decisions, two-stage evaluation, and interruption rules.

This is a dependency-oriented planning proposal. It does not assign dates, claim completed tasks, or settle the remaining choices.

## 9. References

- [solfege Figma wireframe](https://www.figma.com/design/6gHXiynAfsGJqwGIGrGjjZ): visual reference and screen identifiers.
- [MusicXML pitch reference](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/pitch/): pitch spelling and register representation.
- [MusicXML compressed MXL tutorial](https://www.w3.org/2021/06/musicxml40/tutorial/compressed-mxl-files/): compressed and uncompressed score interchange reference.
