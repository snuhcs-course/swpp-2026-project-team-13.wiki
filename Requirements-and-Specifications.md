# solfège - Requirements & Specifications

Version 0.3 | 6 November 2026 | Iteration 3 update

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Initial product baseline: Android client, Daily/Practice/Exam modes, mandatory user stories, open decisions O-01 to O-12. |
| 0.2 | 2026-10-26 | Iteration 2 update. Product named SORI. Platform changed to iPad with Apple Pencil. Scope narrowed to exam-style melodic dictation with AI evaluation. Wireframe replaced by screen captures. |
| 0.3 | 2026-11-06 | Iteration 3 update. Product renamed to **solfège**. Added username and password accounts, learning goal onboarding and account deletion. Split dictation into **Practice** (self-grading) and **Exam** (recommended question, AI evaluation). Added the **Drill** mini-games Memory run and Rhythm puzzle, level-based question lists with key and meter filters, and a classical melody library. New piano-key home. User stories rewritten and renumbered (section 5.3 maps the old IDs). Key stories proposed for the user acceptance test. New wireframe. |

This document describes what solfège does for learners. The [Design Documentation](Design-Document) covers how it is built, and the [Testing Documentation](Testing-Documentation) covers how it is verified.

"Implemented" means the behavior exists on `main` at commit `fb60d33` plus the Heuristic Evaluation fixes in [PR #12](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/12). It does not mean the acceptance criteria have been formally tested.

## 2. Project abstract

solfège is an iPad app for melodic dictation, the skill of hearing a melody and writing it down in staff notation. Dictation is part of Korean music entrance and teacher-certification exams. The app recreates that exam: a scale for orientation, a count-in, and an 8-bar melody played in fixed segments with timed writing pauses, while the learner writes freely with Apple Pencil on a blank staff. In Practice, the learner chooses a question by level, compares the answer with the correct score, and marks wrong measures. In Exam, the app recommends a question and a server-side AI model returns a score, pitch and rhythm estimates, measure-level notes, and feedback in Korean. Two Drill mini-games train smaller skills: Memory run restores a melody on a piano keyboard, and Rhythm puzzle rebuilds a heard rhythm from notation pieces. Both are graded exactly, without AI. Accounts use a username and password. Submissions survive network loss without being lost or graded twice, and an offline demo shows the main flows without a server.

## 3. Customers and product scope

### 3.1 Target customers

The general audience is students preparing for Korean music exams that include melodic dictation. The learning-goal options in the app follow these groups.

| Customer | Main use case |
| --- | --- |
| Music college entrance applicant (음대 입시) | Timed dictation in the exam format, with feedback when no teacher is present. |
| Arts middle or high school applicant (예중·예고 입시) | Building dictation skill step by step, from beginner questions upward. |
| Arts middle or high school student (예중·예고 재학생) | Regular practice alongside school lessons. |
| Secondary music teacher-certification candidate (중등 음악 임용) | Exam-style dictation drills alongside other preparation. |
| Other learners (기타) | Beginner questions and mini-games for hobby or basic study. |

Teachers who manage classes and outside content authors are not target customers in the current scope.

### 3.2 Scope

| Status | Features |
| --- | --- |
| **Implemented** | Sign-up, login, logout, account switch and account deletion; learning goal; piano-key home; Practice with level selection, key and meter filters, a next-question suggestion and self-grading; classical melody library in Practice; Exam with a recommended question and AI evaluation; exam-format playback with pause and segment skipping; Apple Pencil handwriting; safe submission and recovery; correct score comparison; Memory run; Rhythm puzzle; on-device history; instrument voice selection; offline demo. |
| **Under discussion (not committed)** | Daily Training (shown on the home screen as "개발 중"); tag-based statistics and weakness analysis; practice time chosen during onboarding; adaptive question recommendation (the current Exam recommendation is random); note-level error positions on the answer image; generated questions. |
| **Not planned** | Payment; Android client; archive of actual past exam papers; tempo selection by the learner; history shared across devices. |

The course requires every feature in the user stories to be implemented by the end of the project. Items under discussion therefore stay out of section 5 until the team commits to them.

**What changed from v0.2.** The Iteration 3 kickoff fixed the menu as Daily Training, Drill, Practice and Exam. Practice uses self-grading and Exam keeps the AI evaluation. Mini-games returned as Drill, implemented without AI. The team dropped past exam papers and built the question bank from other sources. At the 2026-11-03 meeting, Daily Training was left out of the Heuristic Evaluation version.

## 4. Competitive landscape

| Feature | EarMaster | Complete Ear Trainer | Paper workbook + audio | **solfège** |
| --- | :---: | :---: | :---: | :---: |
| Melodic dictation exercises | O | O | O | O |
| Free handwriting answer on a staff (stylus) | X | X | O | O |
| Korean entrance-exam playback schedule (segments + timed writing pauses) | X | X | △ (depends on the material) | O |
| Automatic evaluation of the written answer | O (on-screen note input) | O (on-screen input) | X | O (AI, advisory; Exam only) |
| Natural-language feedback in Korean that refers to measures | X | X | X | O |
| Measure-by-measure self-grading against the correct score | X | X | △ (manual) | O |
| Short skill drills | O | O | △ | O (melody memory, rhythm) |
| Works offline | O | O | O | △ (Memory run and demo only) |
| Interval and chord drills | O | O | △ | X |
| Progress statistics | O | O | X | X (on-device history only) |

O = provided, X = not provided, △ = partial. Competitor capabilities come from the official product descriptions ([EarMaster](https://www.earmaster.com/), [Complete Ear Trainer](https://completeeartrainer.com/), checked on 2026-10-21). An X means the capability was not found in that description, not that it is proven absent. solfège stands out by combining handwritten answers, the exam-style schedule and Korean AI feedback. It is weaker in interval and chord drills and in statistics.

## 5. Functional requirements

Screen IDs (S1-S23) refer to the wireframe in section 7. Quoted Korean text is the exact text shown in the app.

### 5.1 User acceptance test

The course requires the key stories for the user acceptance test (UAT) to be chosen by the end of Iteration 3. They cannot change afterwards.

**Proposed UAT stories:** US-01, US-08, US-09, US-14 and US-15. Together they cover the account entry point, both dictation modes and both mini-games.

### 5.2 User stories

#### Account and home

##### US-01 - Sign up (UAT, proposed)

As a new learner, I want to create an account with a username and password, so that my practice records belong to me.

**AC 1. Given** I enter a username that follows the format (starts with a lowercase letter; lowercase letters, digits and `_`; 4-20 characters), **when** typing pauses, **then** the app checks availability and opens the nickname field. If the username is taken, it shows "이미 사용 중인 아이디예요. 다른 아이디를 입력해 주세요." and does not open the next field.

**AC 2. Given** I am typing a password, **when** it has fewer than 8 characters, **then** the red line "8자 이상 입력해 주세요" appears. **When** it has at least 8 characters but lacks a letter or a digit, **then** the red line "영문과 숫자를 함께 넣어 주세요" appears. **When** it meets both rules, **then** the green line "사용할 수 있는 비밀번호예요" appears. Common passwords and passwords similar to the username are allowed.

**AC 3. Given** I have typed the password confirmation, **when** it differs from the password, **then** the red line "비밀번호가 일치하지 않아요" appears and "회원가입" stays disabled. **When** it matches, **then** the green line "비밀번호가 일치해요" appears.

**AC 4. Given** all fields are valid, **when** I select "회원가입", **then** my account is created, I am logged in, and the learning goal screen opens.

**AC 5. Given** a sign-up request fails, **when** the app shows the error, **then** both password fields are cleared and the other fields keep their values. The notice "잊으면 복구할 수 없어요." is always visible, because passwords cannot be recovered.

Screens: S1, S2.

##### US-02 - Log in and out

As a returning learner, I want to log in and log out, so that I can use my account and protect it on a shared iPad.

**AC 1. Given** valid credentials, **when** I select "로그인", **then** the home screen opens. With "로그인 상태 유지" on (the default), I stay logged in after relaunching the app.

**AC 2. Given** a wrong username or password, **when** I select "로그인", **then** "아이디 또는 비밀번호가 맞지 않아요." appears under the password field and access is denied.

**AC 3. Given** too many login attempts, **when** the server refuses the request, **then** the button shows "N초 후 다시 시도할 수 있어요" and stays disabled until the wait ends.

**AC 4. Given** I am logged in, **when** I select "로그아웃" in settings, **then** the login screen opens. My drawings and records stay on this iPad, and the token is revoked on every device that shares the account.

**AC 5. Given** a form field has focus, **when** I tap an empty area of the sign-up or login screen, **then** the keyboard closes.

Screens: S2b, S6.

##### US-03 - Set a learning goal

As a learner, I want to choose my learning goal, so that my profile says which exam I am preparing for.

**AC 1. Given** my account has no goal, **when** I enter the app, **then** the goal screen opens instead of home, and "시작하기" stays disabled until I pick one of the five goals.

**AC 2. Given** I have a goal, **when** I change it in settings, **then** the new goal is saved to my profile and shown in the profile panel.

Screens: S2, S5, S6.

##### US-04 - Delete my account

As a learner, I want to delete my account from the app, so that my data does not stay on the server when I stop using it.

**AC 1. Given** I am logged in, **when** I select "계정 삭제" and confirm in the dialog, **then** my account, attempts, answers, results and drill records are permanently deleted from the server, and my records on this iPad are removed.

**AC 2. Given** the confirmation dialog is open, **when** I select "취소", **then** nothing is deleted.

**AC 3. Given** an administrator account, **when** deletion is requested, **then** the server refuses it.

Screens: S6.

##### US-05 - Choose what to do from home

As a learner, I want one screen that shows every study mode, so that I can start quickly.

**AC 1. Given** I am connected, **when** the home screen opens, **then** it shows four piano keys: Daily Training, Drill, Practice and Exam. It also has buttons for history, settings and my profile.

**AC 2. Given** Daily Training is still in development, **when** I look at its key, **then** it is labelled "개발 중" and cannot be selected.

**AC 3. Given** I am not connected, **when** the home screen opens, **then** Practice and Exam are disabled and show "연결 후 사용할 수 있어요", and Drill stays available.

Screens: S3, S5.

#### Dictation

##### US-06 - Choose a Practice question

As a learner, I want to choose questions by level, key and meter, so that I can practise at the right difficulty.

**AC 1. Given** I open Practice, **when** the screen loads, **then** I see 초급 (40 questions), 중급 (14) and 고급 (59), plus a link to the classical melodies.

**AC 2. Given** I select a level, **when** the list opens, **then** I can filter by key and meter. Only values that exist in the level are offered, and a filter with one value is hidden.

**AC 3. Given** no question matches the filters, **when** the list updates, **then** "조건에 맞는 문제가 없어요" is shown.

**AC 4. Given** a level is selected, **when** the list opens, **then** "다음 연습 추천" suggests the question I have completed least often at that level.

**AC 5. Given** I have an unfinished Practice attempt, **when** I open Practice, **then** "Practice 이어서 하기" offers to continue it.

Screens: S7, S8.

##### US-07 - Practise with classical melodies

As a learner, I want to take dictation from melodies by famous composers, so that practice feels closer to real music.

**AC 1. Given** I select "클래식 선율 문제", **when** the library opens, **then** I can pick a composer (9 composers, 34 melodies) and then one of that composer's melodies.

**AC 2. Given** I pick a melody, **when** it opens, **then** it follows the same Practice flow as other questions. Classical melodies are not offered in Exam.

Screens: S13, S9.

##### US-08 - Take dictation in Practice and grade myself (UAT, proposed)

As a learner, I want to compare my answer with the correct score and mark my mistakes, so that I can review without waiting for AI.

**AC 1. Given** I submit a Practice answer, **when** the result opens, **then** the correct score appears above my answer. No AI request is made and no numeric score is produced.

**AC 2. Given** the comparison is shown, **when** I tap a measure of my answer, **then** I can mark 음정, 리듬 and 기타, in any combination, and clear them again.

**AC 3. Given** I have marked measures, **when** I select "임시 저장", **then** an unfinished record is saved. **When** I select "채점 완료", **then** the record is completed.

**AC 4. Given** I found no mistakes, **when** I look at the button, **then** it reads "오류 표시 없이 채점 완료", and completing it is recorded as a choice I made.

**AC 5. Given** the response to a save is lost, **when** I return, **then** "자기채점 저장 복구" resends the same request. **Given** the record changed on another device, **when** I save, **then** I choose between "서버 표시 적용" and "내 표시를 유지하고 다시 검토"; nothing is overwritten silently.

**AC 6. Given** a completed record, **when** I edit and save it again, **then** a new revision is stored and the earlier ones are kept.

Screens: S14.

##### US-09 - Take an Exam with AI evaluation (UAT, proposed)

As a learner, I want the app to pick a question and an AI to evaluate my answer, so that I get exam-like conditions and feedback when no teacher is present.

**AC 1. Given** I select Exam, **when** the app contacts the server, **then** "적절한 문제를 고르는 중이에요" appears and the instructions for one recommended question open. I cannot choose another question. Classical melodies are excluded, and selection is random among the remaining questions until a recommendation algorithm exists.

**AC 2. Given** I submitted an answer, **when** grading is in progress, **then** the result screen shows the current stage (for example "필기를 읽는 중") and checks for a result every 2 s. After 60 s it tells me that I can leave and come back.

**AC 3. Given** grading completed, **when** the result opens, **then** I see a 0-100 score, pitch and rhythm percentages, a feedback summary with recommendations, and feedback items with their category and measure.

**AC 4. Given** a feedback item has a measure, **when** I tap it, **then** that measure is highlighted on my answer.

**AC 5. Given** my pitches and rhythms are correct but a notation convention is broken, **when** the answer is graded, **then** the problem appears as a notation item and does not lower the score.

**AC 6. Given** the AI could not read the handwriting with confidence, **when** the result opens, **then** "필기를 한 번 더 확인해 주세요" appears and no score is shown.

**AC 7. Given** grading failed with a retryable error, **when** I select "같은 답안으로 채점 재시도", **then** the same answer is graded again (at most 3 grading jobs per attempt by default). A failure never triggers an automatic paid retry.

**AC 8. Given** any AI result, **when** it is displayed, **then** it is labelled as an AI estimate for learning reference.

Screens: S15, S16, S18, S19.

##### US-10 - Prepare a question

As a learner, I want the app to explain the procedure and prepare the score and piano before I start, so that playback does not fail in the middle of an attempt.

**AC 1. Given** a question is open, **when** the intro appears, **then** I see the procedure, the tempo, the recommended time and "연습 준비하기" or "시험 준비하기".

**AC 2. Given** I select that button, **when** the app downloads the staff template and score files, **then** it checks each file's size and SHA-256 hash and the supported score profile before showing "청음 시작".

**AC 3. Given** any check fails, **when** preparation ends, **then** "청음 시작" is not shown and "악보 준비 재시도" is offered.

Screens: S9, S10, S16.

##### US-11 - Listen in the exam format

As a learner, I want the melody played with the same segments and writing pauses as the real exam, so that my practice matches exam conditions.

**AC 1. Given** I select "청음 시작", **when** playback begins, **then** the app waits 2 s, plays the scale of the question's key while a banner names it, waits 2 s, plays a count-in, and then plays the whole melody.

**AC 2. Given** the first full playback has ended, **when** the schedule continues, **then** measures 1-2, 1-2, 1-4, 3-4, 3-6, 5-6, 5-8, 7-8 and 7-8 are played with a 20 s writing pause after each. After a count-in, a final full playback is followed by 120 s of writing time.

**AC 3. Given** a segment or pause is running, **when** I select "다음 구간", **then** the next segment starts 1.5 s later. Pressing again moves one more segment ahead.

**AC 4. Given** playback is running, **when** I select "일시 정지" and later "재생 계속", **then** playback restarts from the beginning of the interrupted segment. A writing pause resumes with its remaining time. Replaying an earlier segment is not available.

**AC 5. Given** the recommended time has elapsed, **when** I am still writing, **then** "권장 시간이 지났어요. 답안을 제출해 주세요." appears. Writing and submission remain possible; nothing is submitted automatically.

Screens: S10, S11, S17.

##### US-12 - Write the answer by hand

As a learner, I want to write notes freely on a staff with Apple Pencil, so that I answer the way I would on paper.

**AC 1. Given** the attempt has started, **when** I write on the staff, **then** the strokes appear and are saved automatically on this iPad.

**AC 2. Given** I am writing, **when** I use the toolbar, **then** I can switch between pen and eraser, choose one of three pen widths, zoom to 100/150/200 %, and turn on finger drawing.

**AC 3. Given** the toolbar is shown, **when** there is nothing to undo or redo, **then** that button is disabled. After a stroke, undo is enabled; after an undo, redo is enabled.

**AC 4. Given** the attempt has not started or has been submitted, **when** I try to write, **then** the canvas does not accept input.

**AC 5. Given** saving the drawing fails, **when** the error occurs, **then** editing locks, playback pauses, and "필기 저장 재시도" is offered.

Screens: S10, S11.

##### US-13 - Submit safely and compare with the correct score

As a learner, I want my submission to survive network problems, and I want to see the correct score afterwards, so that I can trust the result and learn from it.

**AC 1. Given** I select "답안 제출", **when** "이 답안으로 제출할까요?" appears and I confirm, **then** the drawing is frozen, exported as a 2660 × 1692 PNG, uploaded and submitted.

**AC 2. Given** the connection fails after the answer was frozen, **when** I return to the attempt, **then** the button reads "제출 복구" and resends exactly the same image with the same request keys. The server returns the original receipt instead of creating a second answer or grading job.

**AC 3. Given** my attempt is not submitted, **when** I am on the writing screen, **then** the correct score is never displayed.

**AC 4. Given** my attempt is submitted, **when** the result opens, **then** the correct score appears directly above my answer. "제출 원본 전체 보기" shows the unmodified submitted image.

Screens: S11, S12, S14, S18, S19.

#### Drill

##### US-14 - Train melody memory with Memory run (UAT, proposed)

As a learner, I want to restore a melody I just heard on a piano keyboard, so that I can train my musical memory in a few minutes.

**AC 1. Given** I open Memory run, **when** the setup appears, **then** I choose a mode (메모리 or 그루브) and a level (초급, 중급, 고급), and "4문제 시작" starts a set of four melodies.

**AC 2. Given** Memory mode, **when** a melody starts, **then** a one-bar count-in and the whole melody play, and I then enter notes with no time limit. "다시 듣기" replays it and keeps my answer.

**AC 3. Given** Groove mode, **when** a round runs, **then** one bar is played, one count-in bar follows, and I enter the notes within two bars.

**AC 4. Given** any round, **when** it starts, **then** the first note is given and not graded. Rhythm, rests and ties are given, and only the order of pitches, including the octave, is graded.

**AC 5. Given** I select "제출", **when** the result opens, **then** I see the accuracy, the number of correct notes, the correct and entered notation by measure, and playback of both.

**AC 6. Given** the fourth melody is finished, **when** I continue, **then** the set summary opens with "네 문제를 모두 풀었어요".

**AC 7. Given** I am offline, **when** I open Memory run, **then** it works without a server.

Screens: S20, S21, S22.

##### US-15 - Train rhythm with Rhythm puzzle (UAT, proposed)

As a learner, I want to rebuild a rhythm I hear from notation pieces, so that I can practise reading and hearing rhythm.

**AC 1. Given** I open Rhythm puzzle, **when** I choose 초급, 중급 or 고급 and select "5문제 시작", **then** a set of five two-measure excerpts starts, each with 12 rhythm pieces to choose from.

**AC 2. Given** a question starts or I select "다시 듣기", **when** playback begins, **then** a 1 s wait, a one-bar count-in and the two measures are played.

**AC 3. Given** a question is open, **when** I tap or drag a piece, **then** it is placed on the staff. I can remove a piece, undo, and tie neighboring notes with "타이".

**AC 4. Given** the board is not full, or the melody has not been heard to the end, **when** I look at "제출", **then** it is disabled.

**AC 5. Given** I submit, **when** the answer is graded, **then** only the sounding rhythm counts: onset times, durations and rests. Two tied quarter notes and one half note are equally correct.

**AC 6. Given** a wrong answer, **when** it is the first, **then** I am told only that it is wrong. **When** it is the second, **then** I get a measure and beat hint. **When** it is the third, **then** my answer stays and the correct rhythm and its playback appear.

**AC 7. Given** I close a question midway, **when** I return, **then** "이어서 풀기" continues it. Finished questions are stored for my account on a live server.

**AC 8. Given** the app has no server or demo connection, **when** I look at the Drill screen, **then** Rhythm puzzle is disabled.

Screens: S20, S23.

#### Records and settings

##### US-16 - Review history on this iPad

As a learner, I want to see my past attempts, so that I can reopen results or continue an unfinished attempt.

**AC 1. Given** I have attempts on this iPad, **when** I open "연습 기록", **then** each one shows its title, time and mode, and its state: a score, "자기채점 중", "자기채점 완료", "결과 확인" or "이어서 연습". Demo attempts are labelled "데모 연습".

**AC 2. Given** an attempt is not submitted, **when** I open it, **then** the writing screen reopens with my saved drawing.

**AC 3. Given** I have no attempts, **when** I open the screen, **then** "첫 연습을 시작해 보세요" appears.

Screens: S4.

##### US-17 - Try the app without a server

As a prospective learner, I want to try the app offline, so that I can see how it works before connecting.

**AC 1. Given** I turn on "로컬 데모 사용" in settings, **when** the switch changes, **then** the app changes mode at once and keeps the choice. Practice and Exam use bundled questions, and drawings and self-grading are saved on this iPad.

**AC 2. Given** a demo Exam is submitted, **when** the result opens, **then** a fixed example result appears with the label "예시 결과 · 실제 필기 채점 아님". The handwriting is not recognized.

**AC 3. Given** demo mode is off, **when** I enter a server address and select "서버 연결", **then** the app connects to that server. A wrong address shows the alert "확인이 필요해요".

Screens: S6.

##### US-18 - Choose the instrument sound

As a learner, I want to choose the instrument that plays the melody, so that I can practise with a familiar or unfamiliar timbre.

**AC 1. Given** I open settings, **when** I pick 클래식 그랜드 피아노, 전기 피아노, 하프시코드 or 비브라폰, **then** the choice is saved on this iPad and used for the scale and melody from the next prepared playback. Tempo and schedule do not change.

**AC 2. Given** I want to know where the sounds come from, **when** I select "음원 출처와 이용 조건", **then** the licence text is shown.

Screens: S6.

### 5.3 Story changes from v0.2

| v0.2 | v0.3 | Change |
| --- | --- | --- |
| US-01 Browse questions | US-06 | Now by level, with filters and a suggestion. |
| US-02 Prepare a question | US-10 | Same behavior. |
| US-03 Listen in the exam format | US-11 | Added segment skipping and the scale banner. |
| US-04 Write by hand | US-12 | Undo and redo are enabled only when possible. |
| US-05 Submit safely, US-07 Compare | US-13 | Merged. |
| US-06 AI evaluation | US-09 | Exam only; the question is now recommended. |
| US-08 History | US-16 | Shows mode and self-grading state. |
| US-09 Offline demo, US-10 Connect | US-17 | Merged. Developer tokens are gone. |
| US-11 Learning goal | US-03 | Now part of onboarding. |
| US-12 Instrument | US-18 | Same behavior. |
| US-P1 Accounts | US-01, US-02, US-04 | Implemented, with usernames instead of email. |
| US-P2 More questions | US-06, US-07 | Implemented through the larger question bank. |
| US-P3 History across devices | - | Removed; not planned. |
| US-P4 Tempo selection | - | Removed; not planned. |

New in v0.3: US-05, US-07, US-08, US-14 and US-15.

## 6. Non-functional requirements

| ID | Area | Requirement | Current evidence |
| --- | --- | --- | --- |
| NFR-01 | Platform | iPad with iPadOS 17.0 or later. Apple Pencil recommended; finger drawing is optional. Portrait and landscape. | Deployment target 17.0, device family iPad only. |
| NFR-02 | Exam fidelity | Playback follows the schedule in US-11 exactly as planned by the server. Count-in and melody share one timeline with no audible gap. | Playback plan v4 stored with each attempt. |
| NFR-03 | AI turnaround | A grading job finishes or fails within 240 s. Target: a typical result within 120 s. | Iteration 2: 3 live runs took 47 s, 60 s and 115 s. Not re-measured with the current question bank. |
| NFR-04 | AI cost control | No automatic paid retries. At most 3 grading jobs per attempt by default. Practice and Drill never call the AI. **Daily per-user and whole-server limits are specified in the API contract but not enforced yet.** | Server settings. Iteration 2: USD 0.057-0.095 per grading. |
| NFR-05 | Submission reliability | Every create, upload, submit, save and retry request can be repeated safely. The answer is stored before success is returned, and grading survives app closure or a server restart. | Idempotency keys and worker leases. |
| NFR-06 | Data integrity | Score and template files are verified by size and SHA-256 before use. Published question versions never change, and earlier attempts keep their own snapshot. | Asset checks in the app and server. |
| NFR-07 | Security and privacy | The AI key exists only on the server. Tokens are stored in the Keychain, and passwords are never stored on the device. Another user's attempts return 404. Release builds require HTTPS. Login, sign-up and username checks are limited per IP address. Learners can delete their account and its server data. | API contract v0.13.0. |
| NFR-08 | Password policy | At least 8 characters, with at least one letter (A-Z, a-z) and one digit (0-9). The app shows the same rules the server enforces. | PR #12. |
| NFR-09 | Size limits | Answer PNG 2660 × 1692 px, at most 10 MiB. Score file (MXL) at most 1 MiB compressed and 4 MiB uncompressed. | Server and client validation. |
| NFR-10 | Honesty of results | AI scores are labelled as advisory. Demo results are always labelled as examples. A failed live grading is never replaced by a demo result. Difficulty scores for drills are experimental and are not presented as skill measures. | UI labels and game documentation. |
| NFR-11 | AI accuracy | **No accuracy is claimed yet.** The team still has to declare a threshold and measure it on a fixed evaluation set. | To be reported in the Testing Documentation. |
| NFR-12 | Offline use | Memory run and demo mode work with no network after installation. Practice, Exam and Rhythm puzzle need a server or demo connection. | US-14, US-17. |
| NFR-13 | Licensing | Every bundled third-party asset ships with its original licence or credit, viewable in the app. | GeneralUser GS, FreePats YDP Grand Piano, The Trained Ear (CC BY-SA 4.0), GTTM Database excerpts (CC BY-NC-SA 4.0). |

## 7. User interface requirements

### 7.1 Screen flow and failure handling

The wireframe uses captures of the current iPad build. Purple arrows show the user input or system event that moves to the next screen. Red boxes show failure cases and input that is not allowed.

![solfège UI flow with inputs and failure handling](images/ui-flow-v0.3.png)

### 7.2 Screen behavior

| Screen | Allowed input | Result | Not allowed / failure |
| --- | --- | --- | --- |
| S1 Sign up | Username, nickname, password, confirmation; "회원가입"; "로그인" link; settings icon; tap outside to close the keyboard. | Fields open one at a time; success opens S2. | One red rule line under the password. Taken username keeps the next field closed. Failed request clears the passwords. Rate limit shows the wait on the button. |
| S2 Learning goal | One of five goals; "시작하기". | Saves the goal and opens S3. | Button disabled until a goal is picked. Save failure keeps the screen and shows an alert. |
| S2b Log in | Username, password, "로그인 상태 유지", "로그인", "회원가입" link, settings icon. | Opens S3, or S2 if no goal is set. | Red message under the password. Rate limit shows the wait on the button. |
| S3 Home | Drill, Practice, Exam keys; history, settings, profile. | Opens S20, S7, S15, S4, S6, S5. | Daily Training disabled. Offline: Practice, Exam disabled. |
| S4 History | Tap a record. | Opens the result or the unfinished attempt. | Records are local to this iPad. Empty state shown when there are none. |
| S5 Profile panel | "프로필과 계정 설정". | Opens S6. | - |
| S6 Settings | Demo switch; demo outcome; server address; "서버 연결"; instrument; licence; goal; "계정 전환"; "로그아웃"; "계정 삭제". | Applies the change. | Connection failure shows an alert. Deletion needs confirmation. Logout that the server cannot confirm asks before logging out locally. |
| S7 Practice levels | Level card; "클래식 선율 문제"; "계속하기". | Opens S8, S13, or the unfinished attempt. | Not connected: a card links to S6. |
| S8 Question list | Key filter; meter filter; "이 문제 연습하기"; question card. | Opens S9. | No match: empty state. |
| S9 Question intro | "연습 준비하기"; back. | Creates an attempt, verifies files and opens S10. | Question version changed on the server: reloads and retries once. |
| S10 Ready | "청음 시작". | Starts the timer and playback; opens S11. | Toolbar and canvas locked. Failed check: "악보 준비 재시도". |
| S11 Writing | Pencil or finger strokes; pen, eraser, width, undo, redo, zoom; "일시 정지"; "다음 구간"; "답안 제출". | Strokes save automatically; submit opens S12. | Undo and redo disabled when unavailable. Save failure locks editing. No replay of earlier segments. Timer at 0 only warns. |
| S12 Confirm submit | "답안 제출"; tap outside to cancel. | Freezes and sends the answer; opens S14 or S18. | After confirming, the answer cannot be edited. Network loss: "제출 복구". |
| S13 Classical | Composer; melody; credits. | Opens S9. | Load failure: "다시 불러오기". Not available in Exam. |
| S14 Self-grading | Tap a measure; 음정, 리듬, 기타; "임시 저장"; "채점 완료"; "제출 원본 전체 보기"; "새 Practice 시작하기". | Saves marks; a new attempt starts from S9. | Save response lost: "자기채점 저장 복구". Conflict: choose which marks to keep. |
| S15 Recommending | None. | Opens S16. | Failure returns to S3 with an alert. |
| S16 Exam intro | "시험 준비하기"; back. | Same as S9 for the recommended question. | Another question cannot be chosen. |
| S17 Scale banner | Same as S11. | The banner shows the key and progress, then folds away. | - |
| S18 Grading | "결과 새로고침"; leave the screen. | Checks every 2 s; opens S19 when finished. | After 60 s, a message says I can leave and come back later. |
| S19 AI result | Scroll; tap a feedback item; "제출 원본 전체 보기"; "같은 답안으로 채점 재시도". | Highlights the measure, or opens the original image. | Needs review: no score. Failed: message, plus retry if retryable. |
| S20 Drill | Memory run; Rhythm puzzle. | Opens S21 or the Rhythm puzzle setup. | No connection: Rhythm puzzle disabled. |
| S21 Memory run setup | Mode; level; "4문제 시작"; help; close. | Opens S22. | The first launch shows a tutorial. |
| S22 Memory run round | Piano keys; tap a measure; undo; clear measure; "다시 듣기"; "제출"; pause; help; close. | Result, then the next melody. | Input disabled while the melody plays. The first note cannot be removed. |
| S23 Rhythm puzzle round | Tap or drag a piece; remove; undo; "타이"; "다시 듣기"; "제출"; help; close. | Feedback and the next question. | "제출" disabled until the board is full and the melody was heard to the end. Playback start requests during the 1 s wait are refused. |

## 8. Status of v0.1 open decisions

| ID | v0.1 open decision | Status in v0.3 |
| --- | --- | --- |
| O-01 | Notation input UI | **Resolved:** free handwriting with Apple Pencil. |
| O-02 | Grading rules | **Resolved:** AI evaluation in Exam, self-grading in Practice, exact automatic grading in drills. Accuracy threshold still open (NFR-11). |
| O-03 | Question parameters | **Resolved:** 8 bars and treble clef. Multiple keys and meters are now supported. Three levels. |
| O-04 | Past-exam acquisition | **Closed:** dropped; other sources are used instead. |
| O-05 | Content review workflow | Partly resolved: imported questions pass automatic checks. There is no formal review step. |
| O-06 | AI provider, output, failures | **Resolved:** OpenRouter, fixed JSON schema, explicit retry only. |
| O-07 | Exam timer and device | **Resolved:** advisory timer, no auto-submit, iPad only. |
| O-08 | Interruption | **Resolved:** the attempt is kept, and the drawing and playback position are restored. |
| O-09 | Account policies | **Resolved:** username and password, no email, no password recovery, single token per user, in-app deletion. |
| O-10 | Goal onboarding | **Resolved:** goal selection after sign-up. Using the goal for recommendations is under discussion. |
| O-11 | History | **Resolved:** on-device only. |
| O-12 | Technical stack | **Resolved:** see the Design Documentation. |

## 9. References

- [Design Documentation](Design-Document)
- API contract v0.13.0: [`docs/solfege-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/API-CONTRACT.md)
- Onboarding: [`docs/ONBOARDING.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/ONBOARDING.md)
- Practice and Exam: [`docs/PRACTICE-EXAM.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/PRACTICE-EXAM.md)
- Memory run: [`docs/MELODY-RUN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/MELODY-RUN.md)
- Rhythm puzzle: [`docs/RHYTHM-PUZZLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/RHYTHM-PUZZLE.md)
- [EarMaster](https://www.earmaster.com/) and [Complete Ear Trainer](https://completeeartrainer.com/) official websites
