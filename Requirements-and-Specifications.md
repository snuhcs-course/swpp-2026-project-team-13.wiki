# SORI - Requirements & Specifications

Version 0.2 | 26 October 2026 | Iteration 2 update

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Initial product baseline ("solfege"): Android client, Daily/Practice/Exam modes, mandatory user stories, open decisions O-01 to O-12. |
| 0.2 | 2026-10-26 | Iteration 2 update. Product renamed to **SORI**. Platform changed from Android to **iPad (SwiftUI + Apple Pencil)**. Scope narrowed to exam-style **melodic dictation**: the learner listens to an 8-bar melody on a fixed playback schedule, writes it by hand on a staff, and receives AI evaluation and Korean feedback. User stories rewritten to match the implemented features; features not yet built are split into *Planned* (still committed) and *Deferred*. Wireframe replaced by screen captures of the working app. Includes the features merged on 2026-10-26: notation-convention feedback, the engraved correct score shown above the answer, and instrument voice selection (US-12). Non-functional requirements now carry measured values. Open decisions O-01 to O-12 updated with their resolution. |

This document describes what SORI does for learners. The [Design Documentation](Design-Document) covers how it is built, and the [Testing Documentation](Testing-Documentation) covers how it is verified. "Implemented" means the feature exists on `main` at commit `5899806` (merge of PR #5, 2026-10-26). It does not mean the acceptance criteria have been formally tested; acceptance testing starts in Iteration 3.

## 2. Project abstract

SORI is an iPad app for melodic dictation practice. Melodic dictation means hearing a melody and writing it down in staff notation. It is a standard part of Korean music entrance and teacher-certification exams. SORI recreates the exam format. After a scale for orientation and a one-bar count-in, an 8-bar melody is played in fixed segments with timed writing pauses. The learner writes the answer freely with Apple Pencil on a blank staff, the same way they would on paper, and there is no note-picker UI. On submission, the handwritten page goes to a Django server. The server sends it to a vision-capable AI model together with the registered correct score. The model returns a score, separate pitch and rhythm estimates, measure-level error markers, notation-convention advice, and encouraging feedback in Korean. The engraved correct score then appears above the answer. Submissions are protected against network loss: the answer is frozen locally and resent with the same request keys, so it is never lost or graded twice. An offline demo mode shows the full flow without a server. Practice history is kept on the device. Accounts, a larger reviewed question bank, and cross-device history are planned for later iterations.

## 3. Customers and product scope

### 3.1 Target customers

The general audience is students preparing for Korean music entrance and certification exams that include melodic dictation. The learning-goal options in the app follow these groups.

| Customer | Main use case |
| --- | --- |
| Music college entrance applicant (음대 입시) | Repeated, timed dictation practice in the exam format, with immediate feedback when no teacher is present. |
| Arts middle/high school applicant or student (예중·예고 입시/재학생) | Building dictation skill on shorter, simpler melodies at a slower tempo. |
| Secondary music teacher-certification candidate (중등 음악 임용) | Exam-style dictation drills alongside other preparation. |

Hobby learners, teachers who manage classes, and content authors outside the team are not target customers in the current scope.

### 3.2 Scope

| Status | Features |
| --- | --- |
| **Implemented (Iteration 2)** | Question list; question intro; exam-style playback schedule; Apple Pencil handwriting on a staff template; safe submission and recovery; AI evaluation with Korean feedback, measure annotations and notation-convention advice; side-by-side comparison of the engraved correct score and the submitted answer; on-device practice history; offline demo mode; server connection with a developer token; learning-goal setting; instrument voice selection. |
| **Planned (committed, Iterations 3-5)** | Email/password account sign-up, login and logout (replaces developer tokens); more questions, prepared through a content review workflow; server-side practice history visible across devices; tempo/difficulty selection. |
| **Deferred (not committed)** | The three Daily minigames from v0.1 (interval target finding, Melody Memory, rhythm recognition); diagnostic assessment; quests and streaks; aggregate statistics; payment; Android client; archive of actual past exam papers. |

**Why the scope changed (v0.1 → v0.2).** The team decided that a single exam-relevant task that works end to end gives more learner value than three partial modes. Handwriting matches how the real exam is taken and removes the open notation-input decision (O-01). A tablet-only exam was already part of v0.1, and an iPad with Apple Pencil gives reliable stylus input.

## 4. Competitive landscape

| Feature | EarMaster | Complete Ear Trainer | Paper workbook + audio | **SORI** |
| --- | :---: | :---: | :---: | :---: |
| Melodic dictation exercises | O | O | O | O |
| Free handwriting answer on a staff (stylus) | X | X | O | O |
| Korean entrance-exam playback schedule (segments + timed writing pauses) | X | X | △ (depends on the material) | O |
| Automatic evaluation of the written answer | O (on-screen note input) | O (on-screen input) | X | O (AI, advisory) |
| Natural-language feedback in Korean that refers to measures | X | X | X | O |
| Works offline | O | O | O | △ (demo mode only; grading needs the server) |
| Interval / rhythm / chord drills | O | O | △ | X (deferred) |
| Progress statistics | O | O | X | X (on-device history only) |

O = provided, X = not provided, △ = partial. Competitor capabilities come from the official product descriptions ([EarMaster](https://www.earmaster.com/), [Complete Ear Trainer](https://completeeartrainer.com/), checked for v0.1 on 2026-10-21). An X means the capability was not found in that description, not that it is proven absent. SORI's differentiators are the combination of handwritten answers, the exam-style schedule, and Korean AI feedback. SORI is weaker in drill variety and statistics.

## 5. Functional requirements

Stories with status **Implemented** describe current behavior. **Planned** stories are committed features for later iterations; their criteria may still be refined. The user stories for the user acceptance test (UAT) will be chosen and frozen in Iteration 3.

### US-01 - Browse practice questions (Implemented)

As a learner, I want to see the available dictation questions with their key, meter, length and expected duration, so that I can choose what to practise.

**AC 1. Given** I am connected (demo or server), **when** I open "나의 연습실" (Home), **then** each published question is shown as a card with its title, key, meter, number of measures and recommended duration (for example "C Major · 6/8 · 8마디 · 7분 3초").

**AC 2. Given** no question is published, **when** I open Home, **then** the empty state "아직 등록된 문제가 없어요" is shown instead of a list.

**AC 3. Given** more questions exist than fit one page (page size 20), **when** I select "문제 더 보기", **then** the next page is appended without duplicates.

Screens: S1.

### US-02 - Prepare a question (Implemented)

As a learner, I want the app to explain the procedure and prepare the score and piano before I start, so that playback does not fail in the middle of the exam.

**AC 1. Given** I tap a question card, **when** the intro opens, **then** I see the procedure (listen → write with Pencil → submit and review), the tempo and the recommended time.

**AC 2. Given** I select "연습 준비하기", **when** the app downloads the staff template and the score files, **then** it checks each file's size and SHA-256 hash and the supported score profile before showing "청음 시작".

**AC 3. Given** any check fails, **when** preparation ends, **then** "청음 시작" is not shown and "악보 준비 재시도" is offered instead.

Screens: S2, S3.

### US-03 - Listen in the exam format (Implemented)

As a learner, I want the melody played in the same segments and with the same writing pauses as the real exam, so that my practice matches exam conditions.

**AC 1. Given** I select "청음 시작", **when** playback begins, **then** the app waits 2 s, plays the C-major scale, waits 2 s, plays a one-bar count-in (accented first click) and then plays measures 1-8.

**AC 2. Given** the first full playback has ended, **when** the schedule continues, **then** the segments 1-2, 1-2, 1-4, 3-4, 3-6, 5-6, 5-8, 7-8, 7-8 are played with a 20 s writing pause after each. After a count-in, a final full playback is followed by 120 s of writing time.

**AC 3. Given** playback is running, **when** I select "일시 정지" and later "재생 계속", **then** playback restarts from the beginning of the interrupted segment (with the count-in again for a full playback). A writing pause resumes with its remaining time. Manual replay of an earlier segment is not available.

**AC 4. Given** the recommended time has elapsed, **when** I am still writing, **then** the timer turns orange and a message asks me to submit. Writing and submission remain possible; there is no automatic submission.

Screens: S3, S4.

### US-04 - Write the answer by hand (Implemented)

As a learner, I want to write notes freely on a staff with Apple Pencil, so that I answer the way I would on a paper exam.

**AC 1. Given** the attempt has started, **when** I write with Apple Pencil on the staff template, **then** the strokes appear and are automatically saved on the iPad.

**AC 2. Given** I am writing, **when** I use the toolbar, **then** I can switch between pen and eraser, choose one of three pen widths, undo/redo, zoom to 100/150/200 %, and turn on finger drawing.

**AC 3. Given** the attempt has not started or has been submitted, **when** I try to write, **then** the canvas does not accept input.

**AC 4. Given** saving the drawing on the device fails, **when** the error occurs, **then** editing is locked, playback pauses, and "필기 저장 재시도" is offered.

Screens: S3, S4.

### US-05 - Submit safely (Implemented)

As a learner, I want my submission to survive network problems without being lost or graded twice, so that I can trust the result.

**AC 1. Given** I select "답안 제출", **when** the confirmation "이 답안으로 제출할까요?" appears and I confirm, **then** the current drawing is frozen and exported as a 2660 × 1692 PNG, uploaded and submitted.

**AC 2. Given** the connection fails after the answer was frozen, **when** I return to the attempt, **then** the button reads "제출 복구" and resends exactly the same image with the same request keys. The server returns the original receipt instead of creating a second answer or grading job.

**AC 3. Given** the server already recorded the submission, **when** the app reconciles before resending, **then** it opens the result instead of submitting again.

Screens: S4, S5, S6.

### US-06 - Receive AI evaluation and feedback (Implemented)

As a learner, I want a score, pitch and rhythm estimates and specific feedback in Korean, so that I know what to practise next.

**AC 1. Given** I submitted an answer, **when** grading is in progress, **then** the result screen shows "필기를 읽는 중" and checks for a result every 2 s. After 60 s it tells me I can leave and come back later.

**AC 2. Given** grading completed, **when** the result opens, **then** I see a 0-100 score, pitch and rhythm percentages, a feedback summary with recommendations, and a list of feedback items. Each item shows its category (pitch, rhythm, missing note, extra note, recognition check, notation convention, recommended notation), its measure and, where known, the position of the note or rest within the measure (e.g. "3마디 · 2–4번째 음표·쉼표").

**AC 3. Given** a feedback item has a measure, **when** I tap it, **then** that measure is highlighted on my answer (red for pitch/rhythm errors, orange for notation errors and uncertain reading, teal for recommendations).

**AC 4. Given** my answer has correct pitches and rhythms but a notation-convention problem (for example 6/8 eighth notes beamed 2+2+2 instead of 3+3, or a missing courtesy natural), **when** it is graded, **then** the problem is reported as a notation item and does not lower the score.

**AC 5. Given** the AI could not read the handwriting with confidence, **when** the result opens, **then** the status is "필기를 한 번 더 확인해 주세요" and no score is shown.

**AC 6. Given** grading failed with a retryable error, **when** I select "같은 답안으로 채점 재시도", **then** the same answer is graded again (at most 3 grading jobs per attempt by default; server setting `AI_MAX_JOBS_PER_ATTEMPT`). A failure never triggers an automatic paid retry.

**AC 7. Given** any AI result, **when** it is displayed, **then** it is labelled as an AI estimate for learning reference, not an official score.

Screens: S6, S7.

### US-07 - Compare with the correct score (Implemented)

As a learner, I want to see the correct score right above my own answer after submitting, so that I can compare them measure by measure.

**AC 1. Given** my attempt is submitted, **when** the result opens, **then** the correct melody is shown as an engraved score (two lines of four measures) directly above my answer, which is shown as its two staff lines without the empty margins.

**AC 2. Given** I want to see exactly what I submitted, **when** I select "제출 원본 전체 보기", **then** the unmodified full-page PNG is shown.

**AC 3. Given** the engraved image cannot be loaded or fails its hash/size check, **when** the result opens, **then** a message is shown instead of the image (and for questions without a pre-rendered image, the app draws the score itself).

**AC 4. Given** my attempt is not submitted, **when** I am on the exam screen, **then** the correct score is never displayed.

**AC 5. Given** I am on a result, **when** I select "새 응시로 다시 연습하기", **then** a new attempt for the same question is prepared; the previous attempt stays unchanged.

Screens: S7, S8.

### US-08 - Review practice history on this iPad (Implemented)

As a learner, I want to see my past attempts, so that I can reopen results or continue an unfinished attempt.

**AC 1. Given** I have attempts on this iPad, **when** I open "연습 기록", **then** each attempt is listed with its title and time, its score if completed, a "데모 연습" label for demo attempts, and otherwise "결과 확인" or "이어서 연습".

**AC 2. Given** an attempt is not submitted, **when** I open it, **then** the exam screen reopens with my saved drawing.

Screens: S9.

### US-09 - Try the app offline (Implemented)

As a prospective learner, I want to try the whole flow without a server, so that I can see how SORI works before connecting.

**AC 1. Given** "로컬 데모 사용" is on, **when** I select "데모 시작", **then** the three bundled questions, playback, handwriting and submission work without a network.

**AC 2. Given** a demo attempt is submitted, **when** the result opens, **then** a fixed example result (completed 81 points, needs review, or failed, chosen in settings) is shown with the label "예시 결과 · 실제 필기 채점 아님". The handwriting is not recognized.

Screens: S10, S1-S8.

### US-10 - Connect to the SORI server (Implemented, temporary)

As a learner in the pilot, I want to connect the app to the team's server with an issued token, so that my answers are actually graded.

**AC 1. Given** demo mode is off, **when** I enter the API base URL and a developer token and select "서버 연결", **then** the app loads my profile and the question list. The token is stored in the iOS Keychain.

**AC 2. Given** the URL or token is wrong, **when** I connect, **then** the alert "확인이 필요해요" explains the problem and no data is shown.

This story will be replaced by US-P1 (accounts).

Screens: S10.

### US-11 - Set a learning goal (Implemented)

As a learner, I want to choose my learning goal, so that the app knows which exam I am preparing for.

**AC 1. Given** I am connected, **when** I pick a goal (예중·예고 입시, 예중·예고 재학생, 음대 입시, 중등 음악 임용, 기타) on Home or in settings, **then** it is saved to my profile.

Screens: S1, S10.

### US-12 - Choose the instrument sound (Implemented)

As a learner, I want to choose the instrument that plays the melody, so that I can practise with the timbre I am used to or train with a less familiar one.

**AC 1. Given** I open settings, **when** I pick one of the voices (그랜드 피아노, 전기 피아노, 하프시코드, 비브라폰), **then** the choice is saved on this iPad and used for the scale and the melody from the next prepared playback. Tempo, count-in sound and the schedule do not change.

**AC 2. Given** I want to know where the sounds come from, **when** I select "음원 출처와 이용 조건", **then** the original licence text of the sound bank (GeneralUser GS) is shown.

Screens: S10.

### US-P1 - Account access (Planned)

As a learner, I want to sign up, log in and log out with my email and password, so that I do not need a developer token and my data belongs to my account.

**AC 1. Given** I have no account, **when** I submit a valid email and a password that satisfies the password rules, **then** an account is created and I am logged in.

**AC 2. Given** I enter wrong credentials, **when** I submit the login form, **then** access is denied with an error message.

**AC 3. Given** I am logged in, **when** I select logout, **then** the token is removed from the device and the connection screen is shown.

### US-P2 - More reviewed questions (Planned)

As a learner, I want a larger set of questions in different meters and difficulties, so that I do not memorize the three current melodies.

**AC 1. Given** a new question is prepared by the team, **when** it is registered, **then** it has passed the automatic checks (`scripts/test_content.py`) and a review by a team member before learners can see it.

### US-P3 - History across devices (Planned)

As a learner, I want my completed results stored on the server, so that I can see them after reinstalling the app or on another iPad.

**AC 1. Given** I log in on a new device, **when** I open "연습 기록", **then** my submitted attempts and their results are listed. Editable drawings stay device-only.

### US-P4 - Tempo selection (Planned)

As a learner, I want to choose a slower or faster tempo within the allowed range, so that difficulty matches my level.

**AC 1. Given** a question in 4/4 or 3/4 (range 72-96 quarter-note BPM) or in 6/8 (range 48-66 dotted-quarter BPM), **when** I choose a tempo before starting, **then** the attempt uses and records that tempo.

## 6. Non-functional requirements

| ID | Area | Requirement | Current evidence |
| --- | --- | --- | --- |
| NFR-01 | Platform | iPad with iPadOS 17.0 or later, Apple Pencil recommended (finger drawing optional). Portrait and landscape. | Deployment target 17.0, device family iPad only. |
| NFR-02 | Exam fidelity | Playback follows the schedule in US-03 to the millisecond plan sent by the server. Total duration at default tempo: 4/4 456 s, 3/4 426 s, 6/8 423 s. Count-in and melody share one MIDI timeline (no gap). | Playback plan v4; Swift timing tests. |
| NFR-03 | AI turnaround | A grading job either finishes or fails within 240 s (server timeout; a stuck job is marked failed after the lease expires). Target: typical result within 120 s. | 3 live runs on 2026-10-25: 47 s, 60 s, 115 s. |
| NFR-04 | AI cost control | No automatic paid retries; at most 3 grading jobs per attempt; identical resubmissions do not create new jobs. | Observed cost USD 0.057-0.095 per grading. |
| NFR-05 | Reliability of submission | Every create/upload/submit/retry request is idempotent (Idempotency-Key). The submitted answer is stored before success is returned, and grading survives app closure or server restart. | Backend idempotency and worker lease design. |
| NFR-06 | Data integrity | Score and template files are verified by size and SHA-256 hash before use. Question versions are immutable once published. | `seed_questions`, client hash checks. |
| NFR-07 | Security and privacy | The AI provider key exists only on the server. Tokens are stored in the Keychain. Private resources return `Cache-Control: private, no-store`, and another user's attempts return 404. Release builds require HTTPS; Debug allows LAN HTTP. Learner drawings are not stored in Git or in hand-off packages. | Settings and API contract v0.6.0. |
| NFR-08 | Size limits | Answer PNG 2660 × 1692 px, at most 10 MiB. Score file (MXL) at most 1 MiB compressed / 4 MiB uncompressed. | Server and client validation. |
| NFR-09 | Honesty of results | AI scores are labelled as advisory. Demo results are always labelled as examples. A failed live grading is never replaced by a demo result. | UI labels on S6-S8. |
| NFR-10 | AI accuracy | A measurable accuracy threshold will be declared before the Iteration 3 evaluation (frozen set of at least 30 cases). Until then, accuracy is **not** claimed, including for the new notation-convention rules. | Early runs (prompt v1): 1 of 3 exact, 1 needs_review, 1 with a misread beam. Prompt v2 not yet measured; test cases listed in `docs/NOTATION-REVIEW.md`. |
| NFR-11 | Licensing | Every bundled third-party asset ships with its original licence, viewable in the app. The app runs offline after installation (sound bank and reference images are bundled or cached). | GeneralUser GS 2.0.3 at a pinned commit, SHA-256 checked at build and at load. |

## 7. User interface requirements

### 7.1 Screen flow and failure handling

The wireframe below uses captures of the current iPad build in local demo mode. Purple arrows show the user input or system event that moves to the next screen. Red boxes show failure cases and disallowed input.

![SORI UI flow with inputs and failure handling]
<img width="2400" height="1620" alt="ui-flow" src="https://github.com/user-attachments/assets/ae5fc68a-f2a4-4b5d-8aa6-ba175dbb5bb4" />

### 7.2 Screen behavior

| Screen | Allowed input | Result | Not allowed / failure |
| --- | --- | --- | --- |
| S1 Home | Tap a question card; change goal; "이어서 연습하기"; "문제 더 보기"; pull to refresh. | Opens S2; or reopens the unfinished attempt. | Not connected → card that opens S10. No questions → empty state. |
| S2 Question intro | "연습 준비하기"; back. | Creates an attempt, downloads and verifies assets, opens S3. | Version changed on the server (409) → reloads the question and retries once. |
| S3 Exam (ready) | "청음 시작". | Starts the timer and playback, opens S4. | Toolbar and canvas disabled. Asset check failed → "악보 준비 재시도"; start hidden. |
| S4 Exam (writing) | Pencil/finger strokes; pen, eraser, width, undo, redo, zoom; pause/resume; "답안 제출". | Strokes saved automatically; submit opens S5. | Sidebar hidden. Save failure → locked + "필기 저장 재시도". No manual replay. Timer 0 → warning only. |
| S5 Submit confirmation | "답안 제출" or "계속 작성하기". | Freezes and sends the answer, opens S6. | After confirmation the answer cannot be edited. Network loss → "제출 복구". |
| S6 Result (grading) | "결과 새로고침"; leave the screen. | Polls every 2 s; opens S7 when finished. | needs_review → message, no score. failed → message + retry if retryable. |
| S7 Result (completed) | Scroll; "새 응시로 다시 연습하기"; back to Home. | Shows score, pitch/rhythm, correct score above the compact answer, and the feedback summary. | Correct-score image fails its check → message instead of image. Submitted image unavailable → "결과 새로고침". |
| S8 Feedback items | Tap a feedback item; "제출 원본 전체 보기". | Scrolls up and highlights that measure on the answer; or opens the full original PNG. | Items without a measure ("위치 확인 필요") highlight nothing. Only reachable after submission. |
| S9 History | Tap a record. | Submitted → S6/S7; unfinished → S3/S4. | Records are local to this iPad (cross-device history is US-P3). |
| S10 Settings | Demo toggle; demo outcome; API URL; token; connect; instrument voice; sound licence; goal. | Reloads Home in the chosen mode. | Wrong URL/token, 401, unreachable → alert "확인이 필요해요". |

## 8. Status of v0.1 open decisions

| ID | v0.1 open decision | Status in v0.2 |
| --- | --- | --- |
| O-01 | Notation input UI | **Resolved:** free handwriting with Apple Pencil on a fixed staff template; answer sent as PNG. |
| O-02 | Grading rules | **Resolved for now:** a single AI evaluation (vision model compares the image with the correct MusicXML) guided by written notation rules N1-N8 (accidentals, courtesy naturals, beaming by beat, rhythm notation). Notation-convention issues are reported but not deducted. The rule-based first pass from v0.1 was dropped. Accuracy thresholds: Iteration 3. |
| O-03 | Question parameters | **Resolved for current content:** 8 bars, treble clef, C major, meters 4/4, 3/4, 6/8, fixed segment schedule. Difficulty levels: US-P4. |
| O-04 | Past-exam acquisition | Deferred. |
| O-05 | Content review workflow | Partly resolved: automatic checks exist (`test_content.py`, hash checks). The review step is part of US-P2. |
| O-06 | AI provider, output, failures | **Resolved:** OpenRouter, model fixed per job, JSON schema output, explicit retry only. |
| O-07 | Exam timer and device | **Resolved:** advisory timer, no auto-submit; iPad only. |
| O-08 | Interruption | **Changed:** v0.1 ended a session on app closure. v0.2 keeps the attempt; the drawing and playback position are restored and the timer keeps running. |
| O-09 | Account policies | Open; part of US-P1. |
| O-10 | Goal onboarding | Partly resolved: goal selection exists (US-11); recommendations are deferred. |
| O-11 | History | Local history implemented (US-08); server history is US-P3. |
| O-12 | Technical stack | **Resolved:** see Design Documentation. |

## 9. References

- [Design Documentation](Design-Document)
- API contract v0.6.0: [`docs/sori-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/sori-api/API-CONTRACT.md)
- Notation feedback rules and review cases: [`backend/sori/notation-rules-v1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/backend/sori/notation-rules-v1.txt), [`docs/NOTATION-REVIEW.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/NOTATION-REVIEW.md)
- [EarMaster](https://www.earmaster.com/) and [Complete Ear Trainer](https://completeeartrainer.com/) official websites
