# solfege - Requirements & Specifications

Version 0.1 | 21 October 2026 | Product baseline draft

## 1. Document revision history and interpretation

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Initial product baseline covering customers, scope, mandatory user stories, acceptance criteria, quality constraints, interface behavior, and open decisions. |

This document describes what solfege must do for learners and content reviewers. Confirmed requirements define the product baseline; **TBD** identifies a decision that remains open. Acceptance criteria describe expected behavior, not completed implementation or executed tests. The companion [Design Documentation](Design-Documentation.md) describes the system responsibilities and technical decisions.

A wireframe screen is a design reference. Its sample scores, question counts, replay counts, melody lengths, and time limits are not fixed requirements. Where a wireframe conflicts with the requirements below, this baseline takes precedence.

## 2. Project abstract

solfege is an Android ear training application for music college applicants, arts middle and high school applicants, and music teacher certification candidates. It combines Daily Training, focused Practice, tablet examination preparation, and learning history. Daily Training follows three games: finding target notes from directed intervals, remembering multiple melodies and reproducing them in order, and recognizing and notating rhythm patterns. Questions are prepared before learning sessions through AI generation, automatic checks, development team review, and registration in a question bank. Learners receive registered content rather than requesting live generation. The Android client and server exchange score files in MusicXML, while the notation input interface remains undecided. Evaluation starts with mechanical grading, followed by AI review that can adjust scores and correctness and explain nuanced musical differences. Daily presents initial correctness after each game and concise AI feedback after all three games. Exam offers mock and past questions on supported Android tablets, with deeper feedback after submission and no purchase requirement. Completed sessions can be revisited through learning history. Active sessions end on app closure or network disconnection, and subsequent attempts begin from the start. Diagnostic assessment, engagement features, aggregate statistics, general settings, and payment are deferred beyond the current product scope.

## 3. Customers and product scope

### 3.1 Target customers

The general audience is learners preparing for music entrance examinations and music teacher certification. The current product focuses on three customer groups:

| Customer | Main use case |
| --- | --- |
| Music college entrance applicant | Repeated ear training and examination preparation using Daily, Practice, and Exam. |
| Arts middle-school or high-school entrance applicant | Practice of interval relationships, auditory memory, and rhythm for entrance preparation. |
| Music teacher certification candidate | Focused ear training and examination preparation, including available past questions. |

No priority ranking among these groups has been agreed. Hobby learners are a later audience. Classroom management, institutional administration, and public content creation are outside the confirmed customer scope. Development-team reviewers support content preparation; they are not a separate public authoring product.

### 3.2 Scope boundaries

| Status | Features |
| --- | --- |
| Mandatory | Email/password signup, login, and logout; Daily Training; Practice; tablet-only Exam with mock and actual past questions; learning history; AI review and feedback for all three learning modes; supporting question generation, validation, review, and bank registration. |
| Deferred | Diagnostic assessment; quests and streaks; aggregate statistics; general settings; actual payment and paid entitlements; a hobby-focused experience. |
| Conditional future behavior | If diagnostic assessment is introduced, it also receives AI feedback. |
| Open | Notation input UI, grading and AI correction rules, question parameters, content sourcing, account policies, detailed technical contracts, and decisions O-01 through O-12. |

Logout remains mandatory even though general settings are deferred. Exam currently requires no purchase or paid entitlement. Practice and mock Exam use previously generated and reviewed bank content. Detailed goal onboarding and a separate AI recommendation service are not confirmed mandatory features.

## 4. Competitive landscape

The comparison uses official product descriptions checked on 21 October 2026. Competitor capabilities are vendor descriptions; solfege capabilities are planned requirements.

| Product | Relevant capabilities | solfege's planned emphasis |
| --- | --- | --- |
| [EarMaster](https://www.earmaster.com/) | Interval recognition, melodic and rhythmic dictation, progress tracking, and examination preparation courses. | Entrance and certification audiences, a fixed three-game Daily sequence, tablet Exam, and AI review with mode-specific depth. |
| [Complete Ear Trainer](https://completeeartrainer.com/) | Interval exercises, melodic dictations, progressive drills, custom training, and progress statistics. | A combined Daily, Practice, and Exam workflow using reviewed bank content and AI-adjusted evaluation. |

These comparisons describe the intended product positioning. An unlisted competitor capability is not evidence that the competitor lacks it. No claim of exclusive functionality or proven learning effectiveness is made.

## 5. Mandatory functional requirements

Each story states the user, capability, and benefit. Each acceptance criterion uses Given-When-Then to describe a specific scenario. All stories in this section are mandatory; their open details must be resolved before the affected behavior can be fully specified.

### US-A01 - Account access

As a learner, I want to register and log in with an email address and password, so that I can access my learning account.

**AC 1. Given** I have no account and my email address and password satisfy the agreed signup rules, **when** I submit registration, **then** a new account is created; the detailed signup rules remain TBD.

**AC 2. Given** I have registered an account, **when** I submit its correct email address and password, **then** I can access the account.

**AC 3. Given** I enter credentials that do not authenticate an account, **when** I submit the login form, **then** access is denied; error wording and retry policy remain TBD.

**Wireframe:** 01.

**Open details:** Email validation, password rules, duplicate signup handling, recovery and verification: TBD.

### US-A02 - Logout

As a learner, I want to log out, so that I can end access to my account on a device.

**AC 1. Given** I am logged in, **when** I select logout, **then** the app ends my signed-in access.

**Wireframe:** 24 (account entry).

**Open details:** Post-logout navigation and token/session mechanics: TBD.

### US-D01 - Daily routine

As a learner, I want to complete the three Daily minigames in sequence, so that I can practice interval relationships, auditory memory and rhythm in one session.

**AC 1. Given** a Daily session is ready, **when** I start and complete its games, **then** the games proceed as interval target finding, Melody Memory, then rhythm training.

**Wireframe:** 09, 30-34, 11-14, 17.

**Open details:** Question counts, difficulty, replay limits and daily availability rules: TBD.

### US-I01 - Interval target recognition and notation

As a learner, I want to answer interval tasks through note-name choices and notation answers, so that I can practice finding a target relative to a reference note.

**AC 1. Given** an interval prompt is presented, **when** I inspect it and play its reference tone, **then** I see the reference note name, upward/downward direction and a specified major, minor, perfect, augmented or diminished interval.

**AC 2. Given** I complete the interval game, **when** I review the answer methods it included, **then** both note-name multiple choice and notation-answer tasks have been presented.

**AC 3. Given** a notation-answer task is open, **when** I enter a target note through the eventual input interface, **then** the app represents the target note as a notation answer; the input gesture or control is TBD.

**Wireframe:** 30, 31.

**Open details:** The input UI, clef, octave, pitch range, accidentals, detailed evaluation and ordering of the two formats are TBD. Staff touch in the wireframe is a draft interaction.

### US-M01 - Melody Memory

As a learner, I want to hear several melodies before reproducing them in their original order, so that I can exercise auditory memory.

**AC 1. Given** a Melody Memory game contains multiple melodies, **when** the listening stage runs, **then** all melodies are presented before answer entry becomes available.

**AC 2. Given** the listening stage has ended, **when** I enter the remembered melodies, **then** I reproduce them in their original presentation order as notation answers.

**Wireframe:** 11, 12, 15, 25.

**Open details:** Input UI, melody count, length, duration entry, replay behavior and completion conditions: TBD.

### US-R01 - Rhythm recognition and notation

As a learner, I want to choose a heard rhythm pattern and write a rhythm pattern on a single-line staff, so that I can practice recognition and notation.

**AC 1. Given** I complete the Daily rhythm game, **when** the game presents its answer tasks, **then** both pattern multiple choice and single-line notation are included.

**Wireframe:** 13, 14.

**Open details:** Duration entry, rests, meters, length, replay limits, scoring and format order: TBD.

### US-E01 - Notation correction

As a learner, I want to delete the last entered note or clear my answer, so that I can correct entry mistakes.

**AC 1. Given** my notation answer contains notes, **when** I select delete last note, **then** the most recently entered note is removed.

**AC 2. Given** my notation answer contains notes, **when** I select clear all, **then** the notes within the clear-all scope are removed; the scope is an explicit open decision.

**Wireframe:** 12, 14-16, 25, 31.

**Open details:** Clear-all scope and confirmation behavior: TBD. Arbitrary note editing is outside the agreed correction controls.

### US-F01 - Game-end correctness

As a learner, I want correctness results at the end of each Daily minigame, so that I can check my answers before continuing.

**AC 1. Given** a Daily minigame is still in progress, **when** I submit an individual answer, **then** the app does not reveal correctness yet.

**AC 2. Given** I finish a Daily minigame, **when** its result screen opens, **then** it shows the initial mechanical correctness result; AI correction and consolidated feedback follow after the entire Daily session.

**Wireframe:** 32-34.

**Open details:** Correctness granularity, detailed mechanical rules and wording that distinguishes initial/adjusted results: TBD.

### US-F02 - AI feedback

As a learner, I want feedback suited to the learning mode, so that I can understand my performance after completing a session or examination.

**AC 1. Given** all three Daily minigames are complete and mechanical grading results exist, **when** AI reviews the session, **then** AI may adjust scores and correctness for nuanced musical differences and provides concise Daily feedback.

**AC 2. Given** an Exam has been submitted, **when** I open its review, **then** I receive deeper AI feedback than the Daily summary.

**AC 3. Given** a Practice or Exam has been mechanically graded, **when** AI reviews nuanced musical differences such as enharmonic spellings, **then** AI can adjust scores and correctness; meaningful AI feedback is provided.

**Wireframe:** 17, 20, 29.

**Open details:** Mechanical comparison rules, AI correction criteria and limits, exact feedback structure, history use, availability timing and AI failure behavior: TBD. Diagnostic feedback is planned with the deferred feature.

### US-P01 - Focused Practice

As a learner, I want to select a Practice task and answer available bank questions, so that I can focus my ear training.

**AC 1. Given** validated questions matching an available Practice configuration exist, **when** I start Practice, **then** the session provides questions already stored in the question bank rather than generating them live.

**Wireframe:** 18-20.

**Open details:** Final filters, selection policy, no-match handling and Practice feedback timing details: TBD.

### US-X01 - Exam content

As an examination candidate, I want to take mock examinations and past examination questions, so that I can prepare in an examination environment.

**AC 1. Given** I am using a supported Android tablet and suitable content is available, **when** I choose mock or past-examination content and start, **then** the app opens an Exam using that content without requiring a paid entitlement.

**AC 2. Given** an Exam is in progress, **when** I answer questions before submission, **then** correctness and AI feedback are withheld until submission.

**Wireframe:** 26, 28, 29.

**Open details:** Past-exam source, selection filters, timing, replay limits, grading and expiry behavior: TBD. Source availability is a delivery dependency.

### US-X02 - Exam device access

As a learner, I want the app to explain the Exam device restriction, so that I understand where I can take an examination.

**AC 1. Given** I open Exam on an Android phone, **when** the app checks Exam access, **then** it presents the tablet-only guidance rather than starting an Exam.

**AC 2. Given** I open Exam on a supported Android tablet, **when** I enter the Exam flow, **then** a purchase or entitlement is not required in the current scope.

**Wireframe:** 21, 26.

**Open details:** Tablet classification and minimum supported configurations: TBD. Screen 27 is deferred.

### US-H01 - Learning history

As a learner, I want to browse completed learning sessions and open their reviews, so that I can revisit my work.

**AC 1. Given** I have completed a recorded Daily, Practice or Exam session, **when** I open learning history and select its entry, **then** I can open that session review with its recorded answer and feedback.

**Wireframe:** 23, 17, 20, 29.

**Open details:** Retention, pagination, incomplete-session records, unavailable feedback and cross-device behavior: TBD. Aggregate statistics are deferred.

### US-C01 - Reviewed question bank

As a development-team content reviewer, I want generated questions checked and reviewed before registration, so that learners receive vetted content.

**AC 1. Given** AI has produced a draft question in advance, **when** the question is considered for registration, **then** it passes automatic rule checks and development-team review before registration for learner delivery.

**Wireframe:** Supporting content workflow.

**Open details:** Validation rules, reviewer interface, rejection/revision workflow, and versioning: TBD. Live generation during learning is excluded.

### US-S01 - Interrupted sessions

As a learner, I want a consistent restart rule after interruption, so that I know how to begin again.

**AC 1. Given** a Daily, Practice or Exam session is in progress, **when** the app is closed or the network disconnects, **then** the active session ends and the next attempt begins from the start rather than resuming it.

**Wireframe:** All session screens.

**Open details:** Backgrounding, disconnection detection, termination message, quotas and abandoned-record storage: TBD.

### US-MX01 - MusicXML score exchange

As a learner, I want the app and server to exchange score files in MusicXML format, so that score content and notation answers share an agreed interchange format.

**AC 1. Given** the server sends a score file to the Android client, **when** the client receives that file, **then** the score file is in MusicXML format.

**AC 2. Given** I submit a notation answer as a score file, **when** the Android client sends it to the server, **then** the score file is in MusicXML format.

**Wireframe:** Cross-cutting score exchange.

**Open details:** The input UI is a separate decision and remains TBD. MusicXML version/profile, compression, validation, file transport and metadata are TBD. This requirement applies to score files, not automatically to audio or option-selection messages.

## 6. Non-functional requirements and constraints

The following constraints and quality areas define the present baseline. Unspecified thresholds remain open; no performance, security, or availability metric is implied.

| ID | Area | Confirmed constraint | Details still needed |
| --- | --- | --- | --- |
| NFR-01 | Platform compatibility | Android client; Exam is restricted to supported Android tablets. | Android versions, screen sizes, orientation, accessibility targets, and tablet classification. |
| NFR-02 | Technology and interchange | Kotlin frontend, Django backend, and MusicXML score-file exchange in both directions. | UI toolkit, API framework, database, hosting, and MusicXML support profile. |
| NFR-03 | Content quality | AI-generated questions pass automatic checks and development-team review before bank registration. | Validation rules, acceptance thresholds, review tooling, and version policy. |
| NFR-04 | Session continuity | App closure or network disconnection ends an active session; the next attempt starts from the beginning. | Backgrounding distinction, disconnection detection, messaging, and abandoned-attempt handling. |
| NFR-05 | Usability and audio | Learners can hear the required material, enter the agreed answer formats, delete the last note, and clear an answer within the eventual scope. | Notation interactions, accessibility, playback quality, audio latency, and device-specific behavior. |
| NFR-06 | Security and privacy | Account authentication is mandatory. | Password policy, authorization rules, retention, deletion, and the information allowed to be sent to an AI service. |
| NFR-07 | Performance and capacity | No numerical target is approved. | Response latency, concurrent users, audio delivery capacity, AI turnaround, and uptime targets. |

## 7. User interface and interaction requirements

### 7.1 Wireframe reference

The design reference is the [solfege Figma wireframe](https://www.figma.com/design/6gHXiynAfsGJqwGIGrGjjZ), page “Solfège · Ear Training v3”. Screen identifiers below refer to that design. The local overview is included for navigation; the behavior tables clarify what each screen accepts and what follows an action.

![Wireframe overview grouped by application area](assets/wireframe-overview.png)

The notation input UI remains undecided. Staff-touch gestures in the reference are proposals. MusicXML exchange does not require a learner-facing file upload control. This document does not claim that the referenced Figma file has been updated to match every requirement.

### 7.2 Daily transitions and input boundaries

![Daily Training transitions: interval, Melody Memory, rhythm, and consolidated review](assets/daily-flow.png)

Arrows describe start, completion, continue, and review actions. Both interval formats occur within the interval game, and both rhythm formats occur within the rhythm game; their internal order is TBD. The diagram describes logical progression rather than a complete interactive prototype.

| Screen | User input or event | Required outcome and boundary |
| --- | --- | --- |
| 09 - Daily overview | Start routine. | Enter the interval game. Question counts and daily availability are TBD. |
| 30 - Interval choice | Play reference; choose a note name; submit. | Show the reference note name, direction, and specified interval. Keep correctness hidden until the game ends. Empty-answer handling is TBD. |
| 31 - Interval notation | Play reference; enter and correct the target notation; submit. | Represent the target note. Input controls, clef, pitch range, accidentals, duration, and invalid-input handling are TBD. |
| 32 - Interval result | Continue. | Show initial mechanical correctness, then enter Melody Memory listening. AI may adjust the result after all three games. |
| 11 - Melody listening | Listen to all melodies. | Keep answer entry locked until every melody has been presented. Replay policy is TBD. |
| 12, 15, 25 - Melody entry | Enter notation; delete last note; clear all; submit. | Reproduce melodies in their original order. Screen 25 is the tablet presentation. Input UI, duration entry, bar completion, and advancement rules are TBD. |
| 16 - Input help | Read guidance; return. | Guidance must match the selected input UI. Return-navigation state is TBD. |
| 33 - Melody result | Continue. | Show initial mechanical correctness, then enter rhythm training. |
| 13, 14 - Rhythm answers | Listen; choose a pattern; enter single-line notation; submit. | Include both answer formats. Duration controls and incomplete or invalid pattern handling are TBD. |
| 34 - Rhythm result | Open session review. | Show initial mechanical correctness and allow consolidated review. |
| 17 - Daily review | View evaluation and feedback. | Show AI-adjusted evaluation and concise feedback after all games. Correction wording, overlays, error markers, and playback controls are TBD. |

### 7.3 Other screens and scope

| Screen | User action and expected behavior | Scope or open detail |
| --- | --- | --- |
| 01 | Register or log in with email/password. | Mandatory. Validation, duplicate registration, and error messages are TBD. |
| 02-04 | Enter purpose, school/major, or certification region. | Detailed goal onboarding and its role as a prerequisite are unconfirmed. |
| 05-07 | Start a diagnostic assessment, answer, and view results. | Deferred. Sample limits and scores are illustrative. |
| 08 | Navigate to Daily, Practice, Exam, or history. | Core navigation is required. Exact home content is TBD; streak and quest cards are deferred. |
| 10 | View daily or weekly quests. | Deferred. |
| 18-20 | Configure Practice, answer bank questions, and open review. | Mandatory mode. Filters, progression, completion conditions, and review controls are TBD. |
| 21 | Open Exam on a phone. | Explain the tablet restriction rather than starting Exam. Cross-device navigation is TBD. |
| 22 | View aggregate skill statistics. | Deferred. |
| 23 | Browse completed sessions and select a review. | Mandatory. Filters, ordering, and pagination are TBD. |
| 24 | Access account and general settings. | Logout is mandatory; its final location is TBD. General settings are deferred. |
| 26 | Choose mock or actual past-exam content and start Exam. | Mandatory on supported tablets. Available selections depend on reviewed content. Timing and replay rules are TBD. |
| 27 | Purchase or restore paid access. | Deferred. This screen must not gate Exam in the current scope. |
| 28 | Listen, enter answers, and submit Exam. | Mandatory. Correctness and AI feedback stay hidden until submission. Input controls and timer behavior are TBD. |
| 29 | Open a submitted Exam review. | Mandatory deeper AI feedback. Score presentation, overlays, history comparisons, and Practice shortcuts are TBD. |

### 7.4 Failure cases and disallowed actions

| Situation | Required behavior | Decision still needed |
| --- | --- | --- |
| App closes or network disconnects during Daily, Practice, or Exam. | End the active session; start the next attempt from the beginning. | Detection threshold, backgrounding distinction, message, and record retention. |
| Login credentials do not authenticate an account. | Deny account access. | Recovery, retry limits, and error presentation. |
| Learner tries to enter a melody before all listening is complete. | Keep answer entry unavailable. | Presentation of the locked state and replay behavior. |
| Learner answers an individual Daily question. | Do not reveal correctness until that game ends. | Submission and empty-answer behavior. |
| Learner opens Exam on a phone. | Display tablet-only guidance; do not start Exam. | Tablet classification and navigation. |
| Learner is answering an Exam before submission. | Withhold correctness and AI feedback. | Submission confirmation, expiry, and incomplete-answer rules. |
| Answer is blank, invalid, or has an invalid bar duration. | Accepted/disallowed input and submission behavior are TBD. | Input design and validation rules. |
| MusicXML is malformed or unsupported. | Validation, rejection response, and retry behavior are TBD. | Supported profile, file limits, and error contract. |
| No bank content matches the selection. | No-content or fallback behavior is TBD; the request does not trigger live generation. | Selection fallback and learner guidance. |
| AI review is delayed, fails, or contradicts the mechanical result. | Waiting, retry, fallback, and adjusted-result availability are TBD. | AI failure and correction policy. |
| Actual past-exam material is unavailable. | Availability handling is TBD. Generated examples must remain identified as mock content. | Acquisition and no-content behavior. |

### 7.5 Wireframe alignment work

The wireframe needs alignment with the confirmed baseline in these areas:

- Replace wording that implies learner-triggered live generation with bank-based selection.
- Remove paid access as an Exam prerequisite.
- Treat staff-touch input, general undo, and automatic bar advancement as unconfirmed interactions.
- Distinguish game-end mechanical correctness from session-end AI-adjusted evaluation.
- Align any auto-save wording with the rule that interrupted sessions cannot resume.
- Treat displayed counts, lengths, scores, and time limits as examples until agreed.

## 8. Open product and technical decisions

| ID | Decision needed | Affected behavior |
| --- | --- | --- |
| O-01 | Pitch/duration input UI; correction controls; rests, ties, accidentals, staff, clef, and pitch range. | Notation entry and answer creation. MusicXML exchange is already confirmed. |
| O-02 | Mechanical comparison, alignment, partial credit, octaves, enharmonic treatment, rhythmic tolerance, score formula, and AI correction criteria/limits. | Initial results, AI-adjusted evaluation, explanations, and result presentation. |
| O-03 | Question counts, lengths, meters, difficulties, replay limits, daily availability, and the order of answer formats. | Bank content and session configuration. |
| O-04 | Past-exam acquisition, source metadata, representation, and registration. | Mandatory actual past-question delivery. |
| O-05 | Automatic checks, acceptance thresholds, reviewer interface, and rejection/revision/version policy. | Question-bank publication. |
| O-06 | AI provider/model, input data, history selection/window, output structure, availability, retries, and failure handling. | Review, feedback, and privacy. |
| O-07 | Exam timer, expiry, playback rules, tablet classification, and supported configurations. | Examination flow and access. |
| O-08 | App closure versus backgrounding, network-loss detection, termination messaging, and abandoned-attempt treatment. | Interruption handling. |
| O-09 | Signup validation, passwords, duplicate registration, recovery, verification, account deletion, and logout location. | Account access and lifecycle. |
| O-10 | Goal onboarding and recommendation/selection rules. | Target matching. A separate AI recommendation service is unconfirmed. |
| O-11 | History fields, ordering, retention, review availability, and cross-device behavior. | Completed-session access. |
| O-12 | UI toolkit, API framework/contracts, MusicXML version/profile/compression/validation, database/media storage, deployment, and measurable quality targets. | Technical implementation and interoperability. |

TBD entries remain unresolved decisions rather than defaults. Affected stories need the relevant product and technical agreements before their detailed implementation can be considered specified.

## 9. References

- [solfege Figma wireframe](https://www.figma.com/design/6gHXiynAfsGJqwGIGrGjjZ): screen identifiers and visual design reference.
- [EarMaster official website](https://www.earmaster.com/): competitor description, checked 21 October 2026.
- [Complete Ear Trainer official website](https://completeeartrainer.com/): competitor description, checked 21 October 2026.
