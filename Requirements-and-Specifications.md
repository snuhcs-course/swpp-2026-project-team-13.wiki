# solfège - Requirements & Specifications

Version 0.5 | 4 December 2026 | Iteration 5 update

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Initial product baseline: Android client, Daily/Practice/Exam modes, mandatory user stories, open decisions O-01 to O-12. |
| 0.2 | 2026-10-26 | Iteration 2 update. Product named SORI. Platform changed to iPad with Apple Pencil. Scope narrowed to exam-style melodic dictation with AI evaluation. Wireframe replaced by screen captures. |
| 0.3 | 2026-11-06 | Iteration 3 update. Product renamed to **solfège**. Added username and password accounts, learning goal onboarding and account deletion. Split dictation into **Practice** (self-grading) and **Exam** (recommended question, AI evaluation). Added the **Drill** mini-games Memory run and Rhythm puzzle, level-based question lists with key and meter filters, and a classical melody library. New piano-key home. User stories rewritten and renumbered (section 5.3 maps the old IDs). Key stories proposed for the user acceptance test. New wireframe. |
| 0.4 | 2026-11-20 | Iteration 4 update. **Daily Training** implemented (US-19). **Drill** is now a 30-key staircase (US-21) with a third mini-game, **Echo Dragon** (US-20). **Practice** has an entry screen, nine difficulty levels over a 1,550-question bank, grouped key filters, sorting, a completed-question toggle and a single resume slot; the self-grading screen was redesigned with measure playback. **Exam** offers three questions (challenge, matched, easy) chosen for the learner's **rating**, uses a separate 387-question pool, never repeats a question, and shows the rating change; the Exam result marks errors on the correct score and gives a short AI coaching text, with an optional beta survey on the feedback. Redesigned question intro, writing screen and submit confirmation (Practice can pause and jump to a segment; Exam cannot pause). Content is served online to device builds. The UAT stories are fixed and the first UAT session was held (section 5.1). Section 5.3 lists every story change. |
| 0.5 | 2026-12-04 | Iteration 5 update for the closed beta (2026-12-07 to 12-13), written against the TestFlight build 0.1.0 (1). **Learning goals removed** (US-03 retired); sign-up now asks for **service consents** (age 14+, terms and privacy required, usage and error analysis optional), and the **AI answer-sharing consent** is asked before the first Exam (new US-23). New **first-Exam level test** that places the starting rating (US-22). Exam: an unfinished or unviewed Exam always comes back first, a "진행 중" badge on home, results count as seen only when shown, one AI request per grading, a server switch that pauses AI grading. Practice: leaving an unfinished question discards it, the resume slot and "풀던 문제 이어서 하기" are gone, questions are named "Level N-M". Classical melodies use the Practice question-bank screen with tempo-aware difficulty. Drill renamed **Minigames**: fixed stages (Memory run 4, Rhythm puzzle 5, Echo Dragon 10 questions), a new Echo Dragon game with three shared hearts, first-run overlay tutorials, and an exam-mode tutorial on the writing screen. Daily Training gains a **streak**, whole mini-game sets and its own question pool. History and profile come from the server. Optional **finger writing**, menu key sounds, a contact form (new US-24), a fixed ♩ = 80 scale, red note-level error marks. The offline demo is no longer reachable in release builds (US-17 rewritten). Second UAT session (2026-11-23) recorded in 5.1. Section 5.3 lists every story change. |

This document describes what solfège does for learners. The [Design Documentation](Design-Document) covers how it is built, and the [Testing Documentation](Testing-Documentation) covers how it is verified.

"Implemented" means the behavior is in the **TestFlight build 0.1.0 (1)**, archived on 2026-12-03 from branch `testflight` at commit `fed02e5c`. That commit is `main` at `31aa17c` (all merged PRs up to [PR #32](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/32)) plus the commits of the open [PR #34](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/34) (`fix/telemetry-and-misc`, head `1949db5`) and `fed02e5c` (source references removed). The archive also contains local changes that are **not committed yet**: the "손가락으로 쓰기" (finger writing) toggle (US-12) and the in-app links to privacy policy v2 (US-23), together with the matching privacy manifest entries. Behavior that is only on `main` therefore lacks those two items until they are committed. "Implemented" does not mean the acceptance criteria have been formally tested; the UAT sessions used earlier builds (section 5.1; results in the Testing Documentation, section 5.2).

## 2. Project abstract

solfège is an iPad app for melodic dictation, the skill of hearing a melody and writing it down in staff notation. Dictation is part of Korean music entrance and teacher-certification exams. The app recreates that exam: a scale for orientation, a count-in, and an 8-bar melody played in fixed segments with timed writing pauses, while the learner writes freely with Apple Pencil (or, if chosen, a finger) on a blank staff. In **Practice**, the learner picks a question from nine difficulty levels or the classical library, compares the answer with the correct score, listens to any measure again and marks wrong measures. In **Exam**, a one-time level test places the starting rating; after that the app offers a challenge, a matched and an easy question for the learner's rating, a server-side AI model returns a score, error marks and short feedback in Korean, and the rating moves with the result. **Minigames** is a staircase of 30 fixed stages from three mini-games graded exactly, without AI: Memory run restores a melody on a piano keyboard, Rhythm puzzle rebuilds a heard rhythm from notation pieces, and Echo Dragon answers a heard interval from a new starting note. **Daily Training** gives two mini-game sets and two Practice questions each day and counts a streak. Accounts use a username and password, with explicit consent for the service, for optional usage analysis and for sending Exam answers to the AI. Submissions survive network loss without being lost or graded twice. The app connects to the team server (`https://team13.swpp-2026-a.snu.ac.kr/api/v1/`) and is distributed to beta testers through TestFlight.

## 3. Customers and product scope

### 3.1 Target customers

The general audience is students preparing for Korean music exams that include melodic dictation. (Until v0.4 the app's learning-goal options followed these groups; the goal was removed in v0.5.)

| Customer | Main use case |
| --- | --- |
| Music college entrance applicant (음대 입시) | Timed dictation in the exam format, with feedback and a rating when no teacher is present. |
| Arts middle or high school applicant (예중·예고 입시) | Building dictation skill step by step through the nine Practice levels. |
| Arts middle or high school student (예중·예고 재학생) | Regular practice alongside school lessons, for example with Daily Training. |
| Secondary music teacher-certification candidate (중등 음악 임용) | Exam-style dictation drills alongside other preparation. |
| Other learners (기타) | Low Practice levels and mini-games for hobby or basic study. |

Teachers who manage classes and outside content authors are not target customers in the current scope.

**Closed beta.** The free beta runs from 2026-12-07 00:00 to 2026-12-13 23:59 (KST) for music majors (undergraduate and graduate students) aged 14 or older, as stated in the in-app terms and privacy policy. There is no guardian-consent process, so learners under 14 cannot take part.

### 3.2 Scope

| Status | Features |
| --- | --- |
| **Implemented** | Sign-up with service consents, login, logout and account deletion; re-consent when a required document changes; AI answer-sharing consent before the first Exam; optional usage and error analysis, switchable in settings; piano-key home with menu key sounds, a Daily streak and an Exam "진행 중" badge; **Daily Training** with mini-game sets and a streak; **Minigames** staircase of fixed stages with Memory run, Rhythm puzzle and Echo Dragon, first-run overlay tutorials and a progress reset; Practice entry with nine levels, grouped key filter, meter filter, sorting and completed-question toggle; classical melody library on the same question-bank screen; Practice self-grading with measure playback; discarding an unfinished Practice on exit; **first-Exam level test**; **Exam with three rating-based choices**, AI evaluation, rating change and result acknowledgement; exam-format playback (Practice: pause, resume from the same position and segment jump; both modes: skip to the next segment) with an exam-mode tutorial; Apple Pencil handwriting with optional finger writing; safe submission and recovery; correct score comparison with note-level error marks; monthly history and profile summary from the server; instrument voice selection; in-app contact form; online content delivery with a bounded cache and a small installed Minigames course. |
| **Under discussion (not committed)** | Tag-based statistics and weakness analysis; practice time chosen during onboarding; note-level error positions on the answer image; generated questions; a slow-playback "hard measure" mini-game and a "find the wrong note" mini-game (Iteration 4 kickoff ideas); syncing Minigames progress and the Daily streak across devices; a fixed server-side display number for Practice questions (the app numbers "Level N-M" itself). |
| **Not planned** | Payment; Android client; archive of actual past exam papers; tempo selection by the learner; use by learners under 14; a learner-facing offline demo (the demo remains a development and test fixture). |

The course requires every feature in the user stories to be implemented by the end of the project. Items under discussion therefore stay out of section 5 until the team commits to them.

**What changed from v0.3.** At the Iteration 4 kickoff (2026-11-10) the team committed to Daily Training (two mini-games and two Practice questions, about 15 minutes), nine Practice levels with a single resume slot, an Exam selection screen with challenge, matched and easy questions and a rating, and the redesigned intro, writing and result screens. The Practice suggestion card ("다음 연습 추천") was removed with the new question list. The Exam is no longer a single random question.

**What changed from v0.4.** The team prepared the app for an outside beta. The second UAT session and the beta feedback handled in [PR #32](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/32) (`docs/BETA-FEEDBACK-2026-12-02.md`) led to removing the learning goal and the Practice resume slot, fixing the mini-games into stages with tutorials, and adding the level test, consents, the contact form and finger writing. Cross-device history moved from "Not planned" to "Implemented": the history screen now reads the account's records from the server. The Drill stage catalog is now served by the server (`drill-stage-sets-v3`), so it left "Under discussion". The Practice-list "?" placeholder was removed rather than given a tutorial.

## 4. Competitive landscape

| Feature | EarMaster | Complete Ear Trainer | Paper workbook + audio | **solfège** |
| --- | :---: | :---: | :---: | :---: |
| Melodic dictation exercises | O | O | O | O |
| Free handwriting answer on a staff (stylus) | X | X | O | O |
| Korean entrance-exam playback schedule (segments + timed writing pauses) | X | X | △ (depends on the material) | O |
| Automatic evaluation of the written answer | O (on-screen note input) | O (on-screen input) | X | O (AI, advisory; Exam only) |
| Natural-language feedback in Korean | X | X | X | O |
| Measure-by-measure self-grading against the correct score | X | X | △ (manual) | O (with measure playback) |
| Short skill drills | O | O | △ | O (melody memory, rhythm, intervals) |
| Daily routine set | - | - | X | O (Daily Training) |
| Works offline | O | O | O | △ (Memory run and Echo Dragon stages only) |
| Chord drills | O | O | △ | X |
| Progress statistics | O | O | X | △ (Exam rating, monthly record, weekly summary and Daily streak) |

O = provided, X = not provided, △ = partial, - = not checked. Competitor capabilities come from the official product descriptions ([EarMaster](https://www.earmaster.com/), [Complete Ear Trainer](https://completeeartrainer.com/), checked on 2026-10-21; not re-checked for v0.4 or v0.5). An X means the capability was not found in that description, not that it is proven absent. solfège stands out by combining handwritten answers, the exam-style schedule and Korean AI feedback. It is weaker in chord drills and in statistics.

## 5. Functional requirements

Screen IDs refer to section 7. Quoted Korean text is the exact text shown in the app.

### 5.1 User acceptance test

The key stories for the user acceptance test (UAT) were proposed at the end of Iteration 3 and fixed in the Week 12 UAT sheet (`team13-iter4-uat.xlsx`, sheet "User Story"): **US-01, US-08, US-09, US-14, US-15, US-19 and US-20**. US-19 (Daily Training) and US-20 (Echo Dragon) were added when the team committed to them at the Iteration 4 kickoff. Together they cover the account entry point, both dictation modes, the three mini-games and Daily Training.

The first UAT session was held on 2026-11-16 with one external tester on the demo build of that day (branch `iteration-4-demo`, `ab39a46`). Results and the follow-up are in the Testing Documentation (section 5.2) and the UAT analysis.

**v0.4 mismatch, resolved.** The Week 12 sheet described numbered mini-game levels that were never merged into `main` (US-14, US-15, US-20). The level maps were not merged; the second-session sheet instead tests the three mini-games together as one "Minigames" block (10 steps) reached through the staircase of US-21.

The second UAT session was held on 2026-11-23 with two testers (iPad Pro 11" and iPad Air 13", Apple Pencil) on the build of [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/28) (sheet `UAT_Team13_PR28.xlsx`, 30 steps per tester; the TA sheet was left untested). 58 of 60 steps were accepted; the two rejections were a loading message that flashed too briefly (US-09) and a history button the tester could not find (US-08). Details are in the Testing Documentation (section 5.3), the filled sheet `team13-iter5-uat.xlsx` and `UAT_Analysis_Report_Cycle2_Team13.pdf`. The build tested then already had the level test, but predates Exam result acknowledgement, the consents, the Practice discard policy and the fixed mini-game sets in Daily Training; those parts of US-01, US-08, US-09 and US-19 have not been through a UAT session.

### 5.2 User stories

#### Account and home

##### US-01 - Sign up (UAT)

As a new learner, I want to create an account with a username and password, so that my practice records belong to me.

**AC 1. Given** I enter a username that follows the format (starts with a lowercase letter; lowercase letters, digits and `_`; 4-20 characters), **when** typing pauses, **then** the app checks availability and opens the nickname field. If the username is taken, it shows "이미 사용 중인 아이디예요. 다른 아이디를 입력해 주세요." and does not open the next field.

**AC 2. Given** I am typing a password, **when** it has fewer than 8 characters, **then** the red line "8자 이상 입력해 주세요" appears. **When** it has at least 8 characters but lacks a letter or a digit, **then** the red line "영문과 숫자를 함께 넣어 주세요" appears. **When** it meets both rules, **then** the green line "사용할 수 있는 비밀번호예요" appears. Common passwords and passwords similar to the username are allowed.

**AC 3. Given** I have typed the password confirmation, **when** it differs from the password, **then** the red line "비밀번호가 일치하지 않아요" appears and "회원가입" stays disabled. **When** it matches, **then** the green line "비밀번호가 일치해요" appears.

**AC 4. Given** the sign-up form is open, **when** the consent items load from the server, **then** a checklist shows "만 14세 이상입니다", "이용약관 동의" and "개인정보 수집·이용 동의" as required ("필수") and "앱 이용·오류 분석 정보 수집 동의" as optional ("선택"). No item is checked in advance, "전체 동의" checks or clears every item including the optional one, and "보기" opens the server's document (privacy policy v2) inside the app. **When** the items cannot be loaded, **then** "동의 항목 다시 불러오기" is offered.

**AC 5. Given** all fields are valid and every required item is checked, **when** I select "회원가입", **then** my account is created with my consent choices (a declined optional item is sent as declined), I am logged in, and the home screen opens directly. "회원가입" stays disabled while a required item is unchecked.

**AC 6. Given** a sign-up request fails, **when** the app shows the error, **then** both password fields are cleared and the other fields keep their values. The notice "잊으면 복구할 수 없어요." is always visible, because passwords cannot be recovered. **Given** a consent document changed while I was signing up, **when** the server rejects the old version, **then** the items reload, their checks are cleared and I am asked to confirm again.

Screens: S1, S2b.

##### US-02 - Log in and out

As a returning learner, I want to log in and log out, so that I can use my account and protect it on a shared iPad.

**AC 1. Given** valid credentials, **when** I select "로그인", **then** the home screen opens. With "로그인 상태 유지" on (the default), I stay logged in after relaunching the app.

**AC 2. Given** a wrong username or password, **when** I select "로그인", **then** "아이디 또는 비밀번호가 맞지 않아요." appears under the password field and access is denied.

**AC 3. Given** too many login attempts, **when** the server refuses the request, **then** the button shows "N초 후 다시 시도할 수 있어요" and stays disabled until the wait ends.

**AC 4. Given** I am logged in, **when** I select "로그아웃" in settings and confirm "로그아웃할까요?", **then** the login screen opens. The dialog says that every device logged in to this account is signed out and that the drawings on this iPad are kept.

**AC 5. Given** a form field has focus, **when** I tap an empty area of the sign-up or login screen, **then** the keyboard closes.

**AC 6. Given** my login succeeded, **when** the account and its consent state are ready, **then** the home screen opens without waiting for the Practice question list, which keeps loading in the background ("문제 목록을 불러오는 중" in Practice). If the list fails to load, I stay logged in and see the error.

Screens: S2b, S3, S6.

##### US-03 - Set a learning goal (removed in v0.5)

Retired. The goal screen after sign-up, the goal card in settings and the goal row in the profile panel were removed in [PR #27](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/27) (API v0.15.0, migration `0011_remove_learning_goal`, which deletes stored goals). The goal never changed any feature. The ID is not reused.

##### US-04 - Delete my account

As a learner, I want to delete my account from the app, so that my data does not stay on the server when I stop using it.

**AC 1. Given** I am logged in, **when** I select "계정 삭제" and confirm "계정을 삭제할까요?" ("계정과 서버의 응시·답안·채점 결과, 이 iPad의 필기와 연습 기록이 삭제되며 되돌릴 수 없어요."), **then** my account, attempts, answers, results, Exam rating, level test state, consent records, contact messages and mini-game records are permanently deleted from the server, and my drawings, records, Daily Training sets and streak on this iPad are removed.

**AC 2. Given** the confirmation dialog is open, **when** I select "취소", **then** nothing is deleted.

**AC 3. Given** an administrator account, **when** deletion is requested, **then** the server refuses it.

Screens: S6.

##### US-05 - Choose what to do from home

As a learner, I want one screen that shows every study mode, so that I can start quickly.

**AC 1. Given** I am connected, **when** the home screen opens, **then** it greets me ("<nickname>님, 안녕하세요", "오늘은 무엇을 해 볼까요?") and shows four selectable piano keys: Daily Training ("미니게임 2세트와 Practice 2문제를 매일 새로 풀어요"), Minigames ("건반 계단을 한 칸씩 오르며 미니게임을 풀어요"), Practice ("정답과 비교하며 마디별로 직접 채점해요") and Exam ("추천 문제로 시험을 보고 AI 채점과 피드백을 받아요"). It also has buttons for "연습 기록", settings and "내 프로필".

**AC 2. Given** I have an Exam that is not submitted, still grading, or graded but not yet viewed (on this or another device), **when** the home screen opens, **then** a "진행 중" badge appears next to "Exam". **Given** I completed Daily Training on consecutive days, **when** the home screen opens, **then** the Daily Training key shows "🔥 N일 연속" (US-19). There is no Practice resume notice.

**AC 3. Given** "메뉴 건반 소리" is on in settings (the default), **when** I press a home key, **then** it plays F4, G4, A4 or B4 (left to right) with my chosen instrument, without stopping other playback.

**AC 4. Given** I am not connected, **when** the home screen opens, **then** Daily Training, Practice and Exam are disabled and show "연결 후 사용할 수 있어요", Minigames stays available ("Memory run은 연결 없이 할 수 있어요"), and the card "학습 공간에 연결해 주세요" points to the settings.

Screens: S3, S5.

#### Dictation

##### US-06 - Choose a Practice question

As a learner, I want to choose questions by difficulty, key and meter, so that I can practise at the right level.

**AC 1. Given** I open Practice, **when** the entry screen loads, **then** I see "새로 연습하기" with a card "Level 1–9" / "난이도 선택" and a "클래식" row. There is no resume row.

**AC 2. Given** I select "난이도 선택", **when** the grid opens, **then** it shows nine cards, Level 1 to Level 9. The levels hold 59, 253, 227, 411, 134, 44, 40, 21 and 361 Practice questions (1,550 in all).

**AC 3. Given** I select a level, **when** the list opens, **then** each row shows the question as "Level N-M" (its order within the level), the key, meter, tempo and a difficulty score with one decimal. I can filter by meter ("박자", in a fixed order 4/4, 3/4, 6/8, …), by key ("조성"; no signature is shown as "조표 없음"), and sort with "정렬": "난이도 낮은순" (the default, kept after "필터 초기화"), "난이도 높은순" or "문제번호순". **While** the list is still downloading after login, "문제 목록을 불러오는 중" is shown.

**AC 4. Given** the key filter is open, **when** I use "조표 개수로 선택", **then** I can choose "전체", "다장조 · 가단조만" or "조표 N개까지" (major and minor keys with the same signature are included together; options with no question are disabled). **When** I use "조성 직접 선택", **then** I can select several keys grouped by signature and confirm with "적용".

**AC 5. Given** "완료된 문제 표시하기" is off (the default), **when** the list updates, **then** questions I have completed (self-grading finished) are hidden. **When** I turn it on, **then** they appear with a "완료" badge.

**AC 6. Given** no question matches, **when** the list updates, **then** "조건에 맞는 문제가 없어요" with "필터 초기화" is shown; if every question of the level is completed, "이 레벨의 문제를 모두 풀었어요" with "완료된 문제 보기" is shown.

**AC 7. Given** I am writing a Practice answer, **when** I leave with the back button and confirm "연습을 그만둘까요?" ("지금 나가면 필기와 진행 상황이 저장되지 않아요. 다음에는 처음부터 다시 풀어야 해요."), **then** the attempt, its drawing and any pending save are discarded on this iPad and on the server, and it does not appear in history. "계속 풀기" keeps the screen. If I am offline, the discard is queued and sent on the next connection; the discarded attempt is never reopened.

**AC 8. Given** a Practice attempt is in progress, **when** the app goes to the background or is closed by the system, **then** this does not count as leaving: on the next launch the same Practice reopens with my drawing.

Screens: S7, S7a, S8, S11.

##### US-07 - Practise with classical melodies

As a learner, I want to take dictation from melodies by famous composers, so that practice feels closer to real music.

**AC 1. Given** I select "클래식" on the Practice entry screen, **when** the library opens, **then** I can pick a composer (9 composers, 34 melodies).

**AC 2. Given** I picked a composer, **when** the list "클래식 · <composer>" opens, **then** it uses the same question-bank screen as US-06: meter, key and sort filters and "완료된 문제 표시하기", with filter settings kept separately from the level lists. Each row shows the meter, key, actual playback tempo, a difficulty score and the completed mark. The default sort is "문제번호순".

**AC 3. Given** the list shows a difficulty score, **when** the melody has a fixed tempo, **then** the score takes that tempo into account (faster playback is harder). This score is for display and sorting only; it does not move the melody into a Practice level or the Exam pool.

**AC 4. Given** I pick a melody, **when** it opens, **then** it follows the same Practice flow as other questions, and after self-grading I return to the classical library. Classical melodies are not offered in Exam or Daily Training.

Screens: S13, S8, S9.

##### US-08 - Take dictation in Practice and grade myself (UAT)

As a learner, I want to compare my answer with the correct score, listen to measures again and mark my mistakes, so that I can review without waiting for AI.

**AC 1. Given** I submit a Practice answer, **when** "정답과 비교하기" opens, **then** "정답 악보" appears above "내 악보", the whole melody plays once automatically, and "전체 다시듣기" plays it again. No AI request is made and no numeric score is produced.

**AC 2. Given** the comparison is shown, **when** I tap a measure of "정답 악보", **then** that measure plays. **When** I tap anywhere else while something plays, **then** playback stops.

**AC 3. Given** the comparison is shown, **when** I tap a measure of "내 악보" (the header asks "내 악보에서 틀린 마디를 선택해주세요."), **then** a popover "N마디" lets me mark 음정, 리듬 and 기타, in any combination, and clear them again. The footer counts "N개 마디 표시".

**AC 4. Given** I select "채점 완료", **when** the confirmation "채점을 마칠까요?" appears, **then** it says "N개 마디의 오답 표시를 저장합니다." or, with no marks, "오답 표시 없이 채점을 완료합니다." Confirming saves the completed record and returns to Practice (to the classical library for a classical melody, or to Daily Training); "계속 채점하기" keeps the screen.

**AC 5. Given** the record changed on another device, **when** I save, **then** "채점 기록이 변경됐어요" lets me choose "서버 표시 적용" or "내 표시 유지"; nothing is overwritten silently. **Given** the response to a save is lost, **when** I select "채점 완료" again, **then** the same request is resent.

**AC 6. Given** a completed record, **when** I open it from "연습 기록", **then** it is shown read-only and the back button returns to history. **Given** a submitted Practice whose self-grading is not finished, **when** I open it from history, **then** I can finish self-grading. Every saved self-grading is stored as a revision on the server.

**AC 7. Given** I have not finished self-grading, **when** I leave with the back button, **then** "자기채점을 그만둘까요?" warns "채점 완료 전에 나가면 이 연습은 저장되지 않고 연습 기록에도 남지 않아요."; "나가기" discards the attempt as in US-06 AC 7, and "계속 채점하기" stays. A record whose self-grading was completed is never discarded.

Screens: S14.

##### US-09 - Take an Exam with AI evaluation (UAT)

As a learner, I want to choose a challenge, matched or easy question for my rating and have an AI evaluate my handwritten answer, so that I get exam-like conditions, feedback and a rating that tracks my level when no teacher is present.

**AC 1. Given** I select Exam for the first time with this account, **when** the app checks my state, **then** it asks for the AI answer-sharing consent (US-23 AC 3) and then opens the level test (US-22). Afterwards, Exam goes straight to the selection.

**AC 2. Given** I have a rating, **when** I select Exam, **then** "적절한 문제를 고르는 중이에요" appears and the selection screen shows "나의 레이팅" and three cards "도전 문제", "적정 문제" and "쉬운 문제", each with a difficulty score and its difference "내 레이팅 대비". Key, meter and tempo are not shown. The screen says "한 번 고른 문제는 바꿀 수 없어요." and "어려운 문제를 고를수록 레이팅이 조금 더 유리하게 보정돼요."

**AC 3. Given** I have not started an Exam, **when** I leave and open Exam again, **then** the same three questions are offered. **Given** no unseen question fits a card, **when** the screen opens, **then** that card shows "아직 풀지 않은 문제가 없어요" and is disabled.

**AC 4. Given** I select a card, **when** the intro opens, **then** the question is reserved and cannot be changed. Exam questions come from a pool that is separate from Practice, classical melodies are excluded, and a question I have attempted before (in Exam or Practice) is never offered again.

**AC 5. Given** I have an Exam that is not submitted, still grading, failed, or graded but not yet viewed, **when** I select Exam (on any device), **then** that Exam or its result opens instead of a new selection. **When** I leave the writing screen, **then** "시험 화면에서 나갈까요?" says "선택한 시험은 유지돼요. Exam에 다시 들어오면 같은 시험으로 돌아와요."; leaving never forfeits the Exam or changes the rating.

**AC 6. Given** I submitted an answer, **when** grading is in progress, **then** the result screen "시험 결과" shows "답안을 살펴보고 있어요" (then "피드백을 정리하고 있어요") and keeps checking for the result. "다음 시험 고르기" is grey with "채점 중" and does nothing until grading and the rating update finish ("채점과 레이팅 반영이 끝나면 새 시험을 고를 수 있어요.").

**AC 7. Given** grading completed, **when** the result is shown, **then** "정답 악보" appears above "내 악보" with my errors painted bright red on the notes of the correct score (pitch and rhythm errors alike), or as a measure box where the AI gave no exact position, and a card shows the score ("N점"), "레이팅" with the new value and the signed change (green up, red down), and "AI 피드백" in at most three lines. Tapping the feedback shows it in full. A correct answer gets a short sentence that there is no error to point out. Refreshing does not change the rating again.

**AC 8. Given** a completed result, **when** it is actually displayed on screen, **then** the app tells the server that I viewed it, and only then does the Exam appear in "연습 기록". Checking the result in the background does not count as viewing.

**AC 9. Given** the result is shown, **when** I tap a measure of "정답 악보" or "전체 다시듣기", **then** that measure or the whole melody plays; tapping elsewhere stops playback.

**AC 10. Given** some measures are unreadable or empty, **when** the answer is graded, **then** a numeric score is still produced: unreadable notes and empty measures count as wrong. A broken notation convention does not lower the score.

**AC 11. Given** I have completed earlier Exams, **when** the feedback is written, **then** it may refer to error patterns from at most eight of my earlier Exams (counts of error types only; earlier scores, ratings and advice are not used); Practice and mini-game data are not used.

**AC 12. Given** grading failed with a retryable error, **when** I select "채점 다시 시도", **then** the same answer is graded again (at most 3 grading jobs per attempt by default). A failure never triggers an automatic paid retry.

**AC 13. Given** the operators paused AI grading on the server, **when** I open Exam or my submitted result, **then** "AI 채점을 잠시 멈췄어요" explains that the answer is kept and will be graded when grading resumes; no new Exam can start meanwhile. Practice is not affected.

**AC 14. Given** grading completed and I viewed the result, **when** I select "다음 시험 고르기", **then** a new selection opens with the updated rating, without the question I just took.

**AC 15. Given** the beta survey is enabled on the server, **when** I select "평가 남기기", **then** "AI 피드백 평가" asks "AI 채점과 피드백이 도움이 되었나요?" with 1-5 stars and an optional reason ("이유를 남겨주세요 (선택)", at most 500 characters). I can edit it later. It never changes my score or rating.

Screens: S15, S15a, S16, S19, S27.

##### US-22 - Place my starting rating with a level test

As a new Exam taker, I want a short level test before my first rated Exam, so that the recommended questions match my level from the start.

**AC 1. Given** my account has never taken or reserved a rated Exam, **when** I open Exam, **then** "레벨 테스트" introduces the test ("레벨 테스트를 한번 해볼까요?") with "레벨 테스트 시작" and "건너뛰기". The test is offered once per account, on any device.

**AC 2. Given** I select "건너뛰기", **when** the warning "레벨 테스트를 건너뛸까요?" appears, **then** confirming starts my rating at 0.0 and the test can never be taken later.

**AC 3. Given** I start the test, **when** a stage opens, **then** it is a normal Exam question (intro, exam-format playback, AI grading): stage 1 easy, stage 2 medium, stage 3 advanced, each an unseen Exam-pool question near that stage's difficulty.

**AC 4. Given** a stage is graded, **when** I score 80 or more, **then** the app proposes the next stage ("잘 풀었어요! 중간 난이도에도 도전해볼까요?", "훌륭해요! 마지막으로 고급 문제도 풀어볼까요?") and also offers "여기서 마치기". **When** I score below 80 or finish stage 3, **then** the test ends ("수고했어요! 레벨 테스트는 여기까지예요"). "채점 결과 자세히 보기" opens the normal result screen.

**AC 5. Given** the test ended, **when** "나의 첫 레이팅" opens, **then** the rating counts up and settles (shown at once with "동작 줄이기"), and "시험 시작하기" opens the normal selection of US-09 AC 2. Stage scores are not applied to the rating one by one; the first rating is set once from the best stage.

**AC 6. Given** I leave during the test, **when** I return to Exam, **then** the test continues from the stage I was on.

Screens: S26, S16, S19.

##### US-10 - Prepare a question

As a learner, I want to see the key facts of a question and have the app prepare the score and piano before I start, so that playback does not fail in the middle of an attempt.

**AC 1. Given** a question is open, **when** the intro appears, **then** I see the opening staff with clef, key and time signature, the key name, the meter, the tempo ("♩ = N"), "마디 재생 순서" with the 11 segments, "이어폰과 음량을 확인해 주세요" and one button "시작하기". The title is the question title in Practice and "Exam" in Exam.

**AC 2. Given** I select "시작하기", **when** the app downloads the staff template and score files, **then** it checks each file's size and SHA-256 hash and the supported score profile before showing "청음 시작".

**AC 3. Given** any check fails, **when** preparation ends, **then** "청음 시작" is not shown and "악보 준비 재시도" is offered.

Screens: S9, S10, S16.

##### US-11 - Listen in the exam format

As a learner, I want the melody played with the same segments and writing pauses as the real exam, so that my practice matches exam conditions.

**AC 1. Given** I select "청음 시작", **when** playback begins, **then** the app waits 2 s, plays the scale of the question's key at a fixed ♩ = 80 (independent of the question's tempo), waits 2 s, plays a count-in, and then plays the whole melody. A 12-cell progress bar ("스케일" and the 11 segments) fills from the left.

**AC 2. Given** the first full playback has ended, **when** the schedule continues, **then** measures 1-2, 1-2, 1-4, 3-4, 3-6, 5-6, 5-8, 7-8 and 7-8 are played with a 20 s writing pause after each. After a count-in, a final full playback is followed by 120 s of writing time.

**AC 3. Given** a writing pause is running, **when** I look at the timer, **then** "필기 남은 시간" counts down the current pause to 0:00 (orange in the last 5 s). There is no overall time limit and nothing is submitted automatically.

**AC 4. Given** segments 1-10 are running, **when** I select "다음 구간", **then** the next segment starts 1.5 s later, in both modes.

**AC 5. Given** a Practice attempt, **when** I select "일시 정지" and later "재생", **then** playback continues from where it stopped, and a writing pause continues with its remaining time. **When** I tap a cell of the progress bar, **then** that segment plays again from its start and the schedule continues in order from there.

**AC 6. Given** an Exam attempt, **when** playback is running, **then** there is no pause and the progress bar does not react. **Given** the sound stopped because I left the app, **when** I return, **then** "이어서 재생" continues the schedule.

**AC 7. Given** this account has never seen the writing screen, **when** the first Practice or Exam attempt opens, **then** the "시험 모드" overlay tutorial walks through the segments, the writing timer, the tools, the staff, the Practice/Exam difference, "다음 구간" and submission. While it is open, playback, the writing timer, the drawing and the layout are paused and kept. It is shown once per account; "시험 모드 안내" reopens it.

Screens: S10, S11.

##### US-12 - Write the answer by hand

As a learner, I want to write notes freely on a staff with Apple Pencil (or my finger, if I choose), so that I answer the way I would on paper.

**AC 1. Given** the attempt has started, **when** I write on the staff with Apple Pencil, **then** the strokes appear and are saved automatically on this iPad (no caption is shown). All 8 measures fit on one screen without scrolling, on 11-inch and 12.9/13-inch iPads (the sheet is centred in spare height).

**AC 2. Given** I am writing, **when** I use the toolbar, **then** I can switch between "펜" and "지우개" and choose "가는 펜", "보통 펜" or "굵은 펜"; the chosen width is highlighted.

**AC 3. Given** the toolbar is shown, **when** there is nothing to undo or redo, **then** that button is disabled. After a stroke, undo is enabled; after an undo, redo is enabled.

**AC 4. Given** the attempt has not started or has been submitted, **when** I try to write, **then** the canvas does not accept input.

**AC 5. Given** saving the drawing fails, **when** the error occurs, **then** editing locks, playback pauses, and "필기 저장 재시도" is offered.

**AC 6. Given** "손가락으로 쓰기" in the toolbar is off (the default), **when** I touch the staff with a finger or palm, **then** nothing is drawn. **When** I turn it on, **then** a finger also writes, and the choice is kept on this iPad for later writing screens. *(In the TestFlight build 0.1.0 (1); not yet committed to the repository.)*

Screens: S10, S11.

##### US-13 - Submit safely and compare with the correct score

As a learner, I want my submission to survive network problems, and I want to see the correct score afterwards, so that I can trust the result and learn from it.

**AC 1. Given** I select "답안 제출", **when** the popover "이 답안으로 제출할까요?" appears directly above the button and I select "답안 제출", **then** the drawing is frozen, exported as a 2660 × 1692 PNG, uploaded and submitted. "계속 작성하기" closes the popover. In Exam the popover says that the answer cannot be changed after submission.

**AC 2. Given** the connection fails after the answer was frozen, **when** I return to the attempt, **then** the button reads "제출 복구" and resends exactly the same image with the same request keys. The server returns the original receipt instead of creating a second answer or grading job.

**AC 3. Given** my attempt is not submitted, **when** I am on the writing screen, **then** the correct score is never displayed.

**AC 4. Given** my attempt is submitted, **when** the result opens, **then** the correct score appears directly above my answer, with the barlines of both aligned. My handwriting is shown unmodified, only cropped to its staves.

Screens: S11, S12, S14, S19.

#### Minigames (called Drill until v0.4)

##### US-21 - Climb the Minigames staircase

As a learner, I want short mini-game stages laid out as piano keys, so that I can pick a quick drill and see my progress.

**AC 1. Given** I open Minigames, **when** the staircase appears, **then** it shows 30 white keys from C1 (bottom) to D5 (top). Each key is a fixed stage of Echo Dragon, Memory run or Rhythm puzzle (10 of each): an Echo Dragon stage has 10 questions, a Memory run stage 4 and a Rhythm puzzle stage 5. The same key always has the same questions; difficulty rises up the staircase.

**AC 2. Given** the staircase is shown, **when** I tap any key, **then** that stage is prepared without playing sound, and "시작" (bottom right) begins the first question; stages can be played in any order. With "메뉴 건반 소리" on, the key plays its own note.

**AC 3. Given** a stage is running, **when** I look at the progress bar, **then** each question shows correct (green), wrong or revealed (red), current (purple) or not yet played. After the last question, the stage result shows "N/M문제 정답" and "완료하기". A Memory run or Rhythm puzzle stage is cleared only when every question is answered correctly without revealing the answer; an Echo Dragon stage is cleared by finishing all 10 questions before losing three hearts (US-20). Otherwise "틀린 문제를 다시 연습해 보세요." is shown.

**AC 4. Given** I cleared a stage, **when** I return to the staircase, **then** the key stays pressed together with the black key above it and a toast "<key> 클리어!" appears. Playing a cleared stage again starts from its first question; the clear mark stays.

**AC 5. Given** a stage is running, **when** I select ✕, **then** "정말 종료하시겠습니까?" / "진행 상황이 저장되지 않습니다." asks first; leaving discards this run of the stage and does not count as solving it.

**AC 6. Given** I am not connected, **when** I tap a Rhythm puzzle key (marked with a no-wifi symbol), **then** it shakes and "서버에 연결하면 Rhythm puzzle 칸을 풀 수 있어요." appears. Echo Dragon and Memory run stages still work, because their course is installed with the app.

**AC 7. Given** I solved stages, **when** I reopen the app with the same account, **then** the progress is kept on this iPad. **When** I select "미니게임 진행 상황 초기화" in settings and confirm, **then** the cleared stages are reset; practice records and Exam results are kept.

**AC 8. Given** this account opens a mini-game for the first time, **when** its stage is prepared, **then** an overlay tutorial ("Tutorial") explains it step by step with "이전", "다음" and "건너뛰기" on a practice copy of the game; trying the controls there never changes an answer, hearts, progress or records. The "?" button reopens it, and closing it requires "계속하기" to resume play.

Screens: S20.

##### US-14 - Train melody memory with Memory run (UAT)

As a learner, I want to restore a melody I just heard on a piano keyboard, so that I can train my musical memory in a few minutes.

**AC 1. Given** I start a Memory run question in a stage or Daily Training set, **when** it plays, **then** a one-bar count-in and a two-bar melody play. The key-signature limit grows with the Memory stage (none in the first two stages, up to one, two and three in the next pairs, any in the last two).

**AC 2. Given** the melody is playing, **when** I press a key, **then** nothing is entered ("선율을 듣는 동안 건반 입력을 잠시 기다려 주세요."). **Given** it has ended, **when** I press a key other than the highlighted first note ("첫 음 <name> ↓"), **then** nothing is entered ("강조된 시작음을 먼저 눌러 주세요.").

**AC 3. Given** I am entering notes, **when** I press keys, **then** the notes fill the measures with no time limit. Rhythm, rests and ties are given, and only the order of pitches, including the octave, is graded.

**AC 4. Given** some notes are entered, **when** I select "바로 다시 듣기" or "예비박부터 다시 듣기", **then** the melody replays without or with the count-in and my notes are kept. "한 음 취소" removes the last note and "이 마디 지우기" clears the selected measure.

**AC 5. Given** I select "제출" with a wrong answer, **when** it is checked, **then** I correct it on the same staff and keyboard: the first time the app only says it is wrong, the second time it shows where, the third time it shows the correct answer. A correct answer moves on with "다음".

**AC 6. Given** a question is open, **when** I select "정답 보기", **then** the app warns "정답을 보면 이번 스테이지를 클리어할 수 없어요." and, if I confirm, shows the answer; that question counts as revealed.

**AC 7. Given** I am offline, **when** I open a Memory run stage, **then** it works without a server.

Screens: S20, S22.

##### US-15 - Train rhythm with Rhythm puzzle (UAT)

As a learner, I want to rebuild a rhythm I hear from notation pieces, so that I can practise reading and hearing rhythm.

**AC 1. Given** I start a Rhythm puzzle question in a stage or Daily Training set, **when** it plays, **then** a two-measure excerpt is played after a 1 s wait ("1초 후 재생") and a one-bar count-in, and the rhythm pieces are shown. Longer or shorter pieces than one beat appear only when the answer needs them; pieces of unusual length get a one-time hint.

**AC 2. Given** the melody has not been heard to the end, **when** I look at "제출", **then** it is disabled.

**AC 3. Given** a question is open, **when** I tap a piece, **then** it fills the earliest empty position; **when** I drag it onto a dotted blank, **then** it lands there; dragging a placed piece moves it and dropping it off the staff removes it. A drop that does not fit keeps the piece where it was. I can undo with "되돌리기" and, with "타이 연결" on, tie neighbouring notes (not rests).

**AC 4. Given** blanks remain, **when** I select "제출", **then** "<n>마디 <m>박에 빈칸이 남아 있어요." appears, the position is highlighted, and the answer is not graded.

**AC 5. Given** I submit a full board, **when** it is graded, **then** only the sounding rhythm counts: onset times, durations and rests. Two tied quarter notes and one half note are equally correct.

**AC 6. Given** a wrong answer, **when** it is the first, **then** "리듬이 일치하지 않아요. 다시 들어보세요." appears. **When** it is the second, **then** a hint names a measure and beat. **When** it is the third, **then** my answer stays and "정답을 공개했어요. 내 답과 비교해 보세요." appears with the correct rhythm and the original melody.

**AC 7. Given** a question is open, **when** I select "정답 보기" and confirm "정답을 볼까요?" ("정답을 보면 이번 스테이지는 클리어할 수 없어요."), **then** the answer is shown and the question counts as revealed.

**AC 8. Given** I finish a question, **when** the record is saved, **then** it is stored on this iPad and, if my account allows usage analysis (US-23 AC 4), also on the server. Without that consent the server refuses it and the app keeps it on the device only, without treating it as a game failure or resending it.

**AC 9. Given** I am not connected, **when** I look at the staircase, **then** Rhythm puzzle stages cannot start (US-21 AC 6).

Screens: S20, S23.

##### US-20 - Train intervals with Echo Dragon

As a learner, I want to answer a heard interval from a different starting note, so that I learn to hear intervals rather than copy pitches.

**AC 1. Given** I start an Echo Dragon stage, **when** I select "시작", **then** the dragon sings two notes ("드래곤이 두 음을 노래하고 있어요"). "드래곤 다시 듣기" replays them and clears my input.

**AC 2. Given** the call has been heard, **when** I answer, **then** the keyboard shows a different starting note; I press that note first and then a second note ("표시된 첫 음부터 눌러주세요."). Pressed keys stay coloured, and "한 음 취소" removes the last one. Pressing a wrong first note only shows a message.

**AC 3. Given** two notes are entered, **when** I select "제출", **then** my two notes are played back and, after the second note, the reply is correct if it has the same interval (in semitones) and the same direction as the dragon's call ("같은 음정이에요. 드래곤이 기뻐해요"). An inverted direction, an octave shift or another starting note is wrong ("음정이 달라서 드래곤이 고개를 갸웃해요. 다시 입력해 보세요").

**AC 4. Given** a stage, **when** I answer wrongly, **then** one of three hearts shared by the whole stage is lost (with an animation) and I retry the same question. After the third wrong answer the stage ends ("세 번 틀려서 스테이지가 끝났어요", "한 번 더 도전해 볼까요?"). Answering all 10 questions with at most two mistakes clears the stage ("10문제를 모두 맞혀서 스테이지를 클리어했어요"). There is no answer reveal or skip.

**AC 5. Given** playback is interrupted (background, audio error), **when** I return, **then** the reaction and grading are cancelled and no heart is lost.

**AC 6. Given** I am offline, **when** I open an Echo Dragon stage, **then** it works without a server; the questions are generated from fixed rules, not downloaded.

Screens: S20, S25.

#### Daily Training

##### US-19 - Keep a daily habit with Daily Training (UAT)

As a learner, I want a fixed set of four items for each day (two mini-game sets and two Practice questions) that run one after another, so that I can keep a daily habit without choosing what to do.

**AC 1. Given** I am connected, **when** I open Daily Training, **then** "오늘의 트레이닝" shows today's date, a ring "<done> / 4", a start button and four rows: a Memory run set and a Rhythm puzzle set in a random order ("미니게임"), then two Practice questions I have not completed ("Practice") from the level I practised last or nearby levels. Reopening on the same day shows the same set in the same order. If no Practice question is available, the day has only the mini-games ("풀 수 있는 Practice 문제가 없어 오늘은 미니게임만 있어요.").

**AC 2. Given** a mini-game item, **when** it runs, **then** it is a whole set (Memory run 4 questions, Rhythm puzzle up to 5) drawn from a pool that the Minigames staircase does not use. Inside the set the button reads "다음"; only after the last question does it read "다음 항목 · <next item>" (or "완료" for the last open item). Nothing moves on by itself. If the pool cannot be loaded, the set does not start and "다시 시도" reloads it.

**AC 3. Given** a Practice item, **when** I finish self-grading, **then** the item counts as done and I return to Daily Training.

**AC 4. Given** I leave an item midway with ✕, **when** a mini-game set is running, **then** "게임 종료" asks first; the item is not counted as done, and the screen shows "진행 중" and "이어서 하기". Tapping any open row starts only that item.

**AC 5. Given** all four items are done, **when** I return, **then** the screen shows "오늘 완료" and "내일 새 세트가 열려요" with no button. There is no combined result screen.

**AC 6. Given** I completed all four items on consecutive days, **when** I open home or Daily Training, **then** "🔥 N일 연속" shows the streak (purple on the home key, white under the "오늘의 트레이닝" title). If today is not finished yet, the streak up to yesterday is shown; a streak of 0 is hidden. The streak is stored on this iPad only and deleted with the account.

**AC 7. Given** the network drops after login, **when** I look at the rows, **then** Practice and Rhythm puzzle rows show "연결 후 풀 수 있어요" and the end button skips them.

Screens: S3, S24.

#### Records and settings

##### US-16 - Review my history

As a learner, I want to see my past attempts by month, so that I can reopen results and see how much I practised.

**AC 1. Given** I open "연습 기록", **when** the month loads from the server, **then** it shows "<year>년 <month>월" with "이전 달" / "다음 달", the days I practised ("연습한 날"), a "기록 종류" filter and the records of that month (50 at a time, "기록 더 보기"). Each record shows its title, time and mode, the question difficulty for an Exam, and its state: a score, "자기채점 완료", "채점 완료", "채점 중", "채점 재시도 필요" or "자가채점 대기". The records come from my account, so they are the same on every iPad.

**AC 2. Given** an attempt was never submitted, **when** I look at history, **then** it is not listed. A new Exam is listed only after I viewed its result (US-09 AC 8).

**AC 3. Given** I open a record, **when** its result appears, **then** a completed result is read-only and the back button "연습 기록" returns to the same month and filter; a Practice still waiting for self-grading can be completed (US-08 AC 6).

**AC 4. Given** I have no records, **when** I open the screen, **then** "아직 연습 기록이 없어요" appears.

**AC 5. Given** I open "내 프로필", **when** it loads, **then** it shows "현재 레이팅" with the latest change ("최근 Exam …") and this week's summary.

Screens: S4, S5.

##### US-17 - Keep training without a connection

As a learner, I want the parts of the app that do not need the server to keep working offline, so that a bad connection does not stop me.

**AC 1. Given** I am offline, **when** I open the app, **then** home shows which modes need a connection (US-05 AC 4), and Memory run and Echo Dragon stages work from the course installed with the app (US-21 AC 6).

**AC 2. Given** I wrote or submitted while the connection failed, **when** I reconnect, **then** pending saves, submissions (US-13 AC 2) and Practice discards (US-06 AC 7) are sent; nothing is lost or sent twice.

**AC 3. Given** a release build (TestFlight), **when** I open settings, **then** there is no demo switch and no server address: the app always uses the team server. The bundled demo and the server address field remain only in development builds and tests.

Screens: S3, S6, S20.

##### US-18 - Choose the instrument sound

As a learner, I want to choose the instrument that plays the melody, so that I can practise with a familiar or unfamiliar timbre.

**AC 1. Given** I open settings, **when** I pick an instrument under "악기 음색" (클래식 그랜드 피아노, 전기 피아노, 하프시코드 or 비브라폰), **then** the choice is saved on this iPad and used for the scale and melody from the next prepared playback, for measure playback in review and for the menu key sounds. Tempo and schedule do not change. The mini-games still always use the piano; this was reported in UAT cycle 2 and is not fixed yet.

**AC 2. Given** I do not want key sounds on menus, **when** I turn off "메뉴 건반 소리", **then** the home and staircase keys are silent; answer keyboards in the games always sound.

**AC 3. Given** I want to know where the sounds and melodies come from, **when** I select "출처와 라이선스", **then** the licence text is shown.

Screens: S6.

##### US-23 - Decide what I share

As a learner, I want to agree explicitly to what the service collects and to what is sent to the AI, and to change optional choices later, so that I stay in control of my data.

**AC 1. Given** I sign up, **when** I check the consent items, **then** they follow US-01 AC 4-5; the optional "앱 이용·오류 분석" item is off unless I check it.

**AC 2. Given** a required document changed or my account has no recorded consent, **when** I log in, **then** a full-screen sheet "서비스 안내가 바뀌었어요" asks me to agree ("동의하고 계속하기"). The sheet explains "필수 항목에 동의하지 않으면 서비스를 이용할 수 없어요. 이용을 마치려면 로그아웃하거나 설정에서 계정을 삭제할 수 있어요." and offers "로그아웃".

**AC 3. Given** I start my first Exam (or submit, or retry grading) without the current AI consent, **when** the app checks, **then** the sheet "AI 채점을 위한 답안 전송 안내" lists what is sent (handwritten answer image, correct score, this grading and a summary of error observations from at most eight recent Exams), the route (solfège server → OpenRouter → external AI model provider) and the purpose. "동의하고 시작하기" continues; "돌아가기" cancels and no AI request is made. Practice and the mini-games never need this consent. It is per account and per version, not a settings switch.

**AC 4. Given** I am logged in, **when** I switch "선택 정보 수집" in settings, **then** the choice is saved on my account. Only while it is on does the app send usage, crash and performance data (Firebase, no account ID attached) and store mini-game play records and Exam session statistics on the server. Turning it off stops collection at once, deletes unsent crash reports and removes my stored mini-game records; nothing collected before consent is sent later. Logged-out, offline or undecided states count as off.

**AC 5. Given** I want to read the documents, **when** I select "이용약관" or "개인정보처리방침" in settings (or "보기" during sign-up), **then** the current document opens inside the app; privacy policy v2 opens as a web page (`/legal/privacy-v2/`), with the bundled v1 copy as the offline fallback. *(The v2 link is in the TestFlight build 0.1.0 (1) but not yet committed.)*

Screens: S1, S6, S27, S28.

##### US-24 - Contact the team

As a beta tester, I want to send a question or a bug report from the app, so that I can reach the team without leaving it.

**AC 1. Given** I select "문의·버그 신고" in settings (also before logging in), **when** the form opens, **then** I can enter a title (at most 120 characters, no line breaks) and a body (at most 4,000 characters) and select "문의 보내기". The form warns not to include passwords or other sensitive data and that messages are kept for at most 90 days.

**AC 2. Given** I sent a message, **when** the server confirms it, **then** "문의를 보냈어요" appears only after the server has stored it. Sending the same message again after a lost response does not create a second message. "이메일로 문의하기" remains available.

Screens: S6, S29.

### 5.3 Story changes from v0.4

| v0.4 | v0.5 | Change |
| --- | --- | --- |
| US-01 | US-01 | Consent checklist (age 14+, terms, privacy required; usage and error analysis optional); "회원가입" needs the required items; sign-up opens home directly; reload on a changed policy version (AC 4-6). |
| US-02 | US-02 | Logout asks for confirmation; "계정 전환" removed from settings; home opens before the Practice list finishes loading (AC 6). |
| US-03 | - | **Removed:** learning goals were dropped from the app and the server. |
| US-04 | US-04 | Deletion also covers level test state, consents, contact messages, mini-game records, Daily sets and the streak. |
| US-05 | US-05 | Drill renamed Minigames, new key descriptions, menu key sounds, Exam "진행 중" badge, Daily streak; Practice resume notice removed. |
| US-06 | US-06 | Resume row and single resume slot removed; leaving an unfinished Practice discards it (offline: queued); background or closure restores it. "Level N-M" names, fixed meter order, "조표 없음", "문제번호순" sort, default "난이도 낮은순". "?" help removed. The "교체된 연습" state no longer exists. |
| US-07 | US-07 | Classical list uses the shared question-bank screen with filters, sort (default "문제번호순") and tempo-aware difficulty; self-grading returns to the composer list. |
| US-08 | US-08 | Tap elsewhere stops playback; header prompt; leaving before "채점 완료" discards the attempt (AC 7); completed records are read-only from history (AC 6). |
| US-09 | US-09 | Level test and AI consent before the first Exam; unviewed results come back first and count as viewed only when shown (AC 8); "다음 시험 고르기" disabled while grading; red note-level error marks for pitch and rhythm; one AI request per job with a short coaching text; "채점 다시 시도"; grading pause switch (AC 13). "홈으로 가도 채점은 계속돼요." is no longer shown. |
| - | US-22 | New: first-Exam level test. |
| US-11 | US-11 | Scale at a fixed ♩ = 80; exam-mode overlay tutorial on the writing screen (AC 7). |
| US-12 | US-12 | Optional "손가락으로 쓰기" (AC 6, uncommitted in the build); autosave caption removed; layouts for 11" and 12.9/13" iPads. |
| US-21 | US-21 | Fixed stages (Echo Dragon 10, Memory run 4, Rhythm puzzle 5 questions) started with "시작", per-question progress bar, clear rules, exit confirmation, progress reset in settings, first-run overlay tutorials. |
| US-14 | US-14 | Stage of four two-bar questions; corrections on the same screen with three levels of help; "정답 보기" prevents the clear. |
| US-15 | US-15 | Stage of five questions; only needed long/short pieces are shown; drag to move or remove; "정답 보기" replaces "정답 보고 넘기기" in stages; server record only with analysis consent. |
| US-20 | US-20 | Rewritten: answer the dragon's interval from a different starting note by pressing two keys; three hearts per stage; 10 questions; no stars, candidates, "건반 힌트" or mirror stage. |
| US-19 | US-19 | Mini-game items are whole sets from a Daily-only pool; "게임 종료" confirmation; streak (AC 6). |
| US-16 | US-16 | Renamed "Review my history": monthly records from the server (same on every iPad), filter, unsubmitted attempts hidden, read-only results, profile summary. |
| US-17 | US-17 | Rewritten as "Keep training without a connection": the offline demo and server address are no longer in release builds. |
| US-18 | US-18 | Menu key sound toggle; licence entry is "출처와 라이선스". |
| - | US-23 | New: service consents, re-consent, AI answer-sharing consent and the optional analysis switch. |
| - | US-24 | New: in-app contact form. |

US-10 and US-13 are unchanged. The UAT story set is unchanged (US-01, US-08, US-09, US-14, US-15, US-19, US-20).

### 5.4 Story changes from v0.3 (made in v0.4, kept for reference)

| v0.3 | v0.4 | Change |
| --- | --- | --- |
| US-03 | US-03 | Settings now say the goal does not change features. |
| US-04 | US-04 | The Exam rating is deleted with the account. |
| US-05 | US-05 | Daily Training is selectable. New resume notice. Daily Training also needs a connection. |
| US-06 | US-06 | Rewritten: entry screen, nine levels, grouped key filter, sorting, completed toggle, single resume slot. "다음 연습 추천" removed. |
| US-07 | US-07 | Entry renamed "클래식". Not used in Daily Training. |
| US-08 | US-08 | Rewritten for the new self-grading screen: automatic and per-measure playback, one "채점 완료" with confirmation. "임시 저장" and "자기채점 저장 복구" removed. |
| US-09 | US-09 | Rewritten: three rating-based choices, separate Exam pool, no repeats, one open Exam at a time, rating change, "다음 시험 고르기". Unreadable answers now get a score (AC 8) instead of "필기를 한 번 더 확인해 주세요". New result screen: error marks on the correct score, measure playback, short AI feedback using earlier Exams, optional beta survey (AC 12). Pitch and rhythm percentages, the feedback item list and the stage list are no longer shown. |
| US-10 | US-10 | Redesigned intro with the opening staff and "시작하기"; procedure text and recommended time removed. |
| US-11 | US-11 | Per-pause writing timer instead of the recommended-time warning. Practice: pause resumes from the same position, segment jump. Exam: no pause. Scale banner replaced by the progress bar. |
| US-12 | US-12 | Zoom and finger drawing removed; the sheet always fits the screen. |
| US-13 | US-13 | Confirmation is a popover above the button. "제출 원본 전체 보기" removed. |
| US-14 | US-14 | One melody per stage or Daily item, Memory mode only. The first note is entered by the learner. Two replay buttons. Setup screen, four-melody sets and Groove mode are no longer reachable. |
| US-15 | US-15 | One round per stage or Daily item. Submitting with blanks shows the position. New "정답 보고 넘기기". Set start, resume and set summary no longer reachable. |
| US-16 | US-16 | New "교체된 연습" state. |
| US-17 | US-17 | Installed builds bundle only a small sample pack. |
| US-18 | US-18 | Licence entry renamed and moved; applies to measure playback too. |
| - | US-19 | New: Daily Training. |
| - | US-21 | New: Drill staircase (replaces the Drill game cards). |
| - | US-20 | New: Echo Dragon. |

In v0.4, US-01, US-02 and the UAT status of the stories were otherwise unchanged.

## 6. Non-functional requirements

| ID | Area | Requirement | Current evidence |
| --- | --- | --- | --- |
| NFR-01 | Platform | iPad with iPadOS 17.0 or later. Answers are written with Apple Pencil by default; finger input is ignored unless the learner turns on "손가락으로 쓰기", so a resting palm leaves no marks. Portrait and landscape; layouts are checked on 11-inch and 12.9/13-inch iPads, and the staircase and writing screen also fit iPad mini. | Deployment target 17.0, device family iPad only; canvas Pencil-only unless the toggle is on (toggle uncommitted in the build); 11"/13" simulator checks in PR #27. |
| NFR-02 | Exam fidelity | Playback follows the schedule in US-11 exactly as planned by the server. Count-in and melody share one timeline with no audible gap. Exam playback cannot be paused or rewound. | Playback plan v4 stored with each attempt. |
| NFR-03 | AI turnaround | A grading job finishes or fails within 240 s. Target: a typical result within 120 s. | Iteration 2: 3 live runs took 47 s, 60 s and 115 s. Not re-measured with the current question bank or the single-request prompt (`ai-melodic-v4`). |
| NFR-04 | AI cost control | No automatic paid retries. At most 3 grading jobs per attempt by default; each job makes **one** AI request that returns recognition, score, error positions and the short coaching together (grading version `ai-melodic-v4`). No AI request is made without the account's current AI consent. Operators can pause all AI grading with one server setting (`AI_GRADING_ENABLED=false`); submitted answers then wait instead of failing. Practice, Minigames and Daily Training never call the AI. **Daily per-user and whole-server limits are specified in the API contract but not enforced yet.** | Server settings; PR #31; API v0.16.0-v0.17.0. Iteration 2: USD 0.057-0.095 per grading; cost of the single-request prompt not measured (no paid calls were made while building it). |
| NFR-05 | Submission reliability | Every create, upload, submit, save, discard, result-viewed, contact and retry request can be repeated safely. The answer is stored before success is returned, and grading survives app closure or a server restart. A rating is applied once per graded Exam (viewing the result does not apply it again). An explicit Practice discard made offline is queued and resent. | Idempotency keys, worker leases, one rating change per attempt, `pending-discards.json`. |
| NFR-06 | Data integrity | Score, template and content files are verified by size and SHA-256 before use. Published question versions never change, and earlier attempts keep their own snapshot, including the difficulty used for the rating. | Asset checks in the app and server; content manifest. |
| NFR-07 | Security and privacy | The AI key exists only on the server. Tokens are stored in the Keychain, and passwords are never stored on the device. Another user's attempts return 404. Release builds use only the team server over HTTPS (`https://team13.swpp-2026-a.snu.ac.kr/api/v1/`). Login, sign-up, username checks and contact messages are limited per IP address. Learners can delete their account and its server data. Content manifests contain no account data. Beta survey answers and contact messages are never sent to the AI and are deleted with the account. Sign-up records age confirmation (14+) without a birth date, and versioned consents for terms and privacy; Exam answers reach the AI provider only after a separate, versioned AI consent that the worker re-checks before sending. Policies are public without login at `/legal/terms/` and `/legal/privacy-v2/`. | API contract v0.17.0; `docs/SERVER-FEEDBACK-2026-12-02.md`; `docs/BETA-READINESS.md`; `PrivacyInfo.xcprivacy`. |
| NFR-08 | Password policy | At least 8 characters, with at least one letter (A-Z, a-z) and one digit (0-9). The app shows the same rules the server enforces. | PR #12. |
| NFR-09 | Size limits | Answer PNG 2660 × 1692 px, at most 10 MiB. Score file (MXL) at most 1 MiB compressed and 4 MiB uncompressed. Each downloaded content file at most 8 MiB. | Server and client validation. |
| NFR-10 | Honesty of results | AI scores are labelled as advisory. Demo results are always labelled as examples. A failed live grading is never replaced by a demo result. Difficulty scores and the rating are estimates and are presented as relative values, not certified skill measures. Uncertain AI observations are not drawn as definite errors (measure box instead of a note mark). | **Gap (still open in the build):** the advisory sentence ("AI가 제공하는 학습 참고용 평가입니다…") was dropped from the Exam result in PR #22 and has not been restored. Demo label and error-mark rules are in place. |
| NFR-11 | AI accuracy | **No accuracy is claimed yet.** The evaluation plan and thresholds are in the Testing Documentation (section 4); the evaluation has not been run. | Testing Documentation, section 4. |
| NFR-12 | Offline use | Memory run and Echo Dragon stages work with no network after installation. Practice, Exam, Daily Training and Rhythm puzzle need the server. Unsent saves, submissions and discards are kept and resent. | US-14, US-17, US-20, US-21. |
| NFR-13 | Licensing | Every bundled or served third-party asset ships with its original licence or credit, viewable in the app. | GeneralUser GS, FreePats YDP Grand Piano, The Trained Ear (CC BY-SA 4.0), GTTM Database excerpts (CC BY-NC-SA 4.0), composer portraits. |
| NFR-14 | Install size and content | Installed (device) builds do not bundle the full question bank or Practice/Exam/Daily catalogs; they download versioned, hash-verified content from the configured server and keep it in a bounded cache (100 MiB), separate from handwriting, answers and pending saves. Only the fixed Minigames course is installed (40 Memory run excerpts from 29 source files, 50 Rhythm puzzle rounds and 106 notation tiles, about 1.04 MiB), plus a small sample pack for development and tests. | Content delivery (API v0.14.0, v0.16.0); `docs/BETA-READINESS.md`; slim bundle test in CI; `scripts/check_beta_release.py`. |
| NFR-15 | Exam fairness | Exam questions are never shown in Practice, and a learner never receives the same Exam question twice. Only one rated Exam can be open at a time, and a new one cannot start before the previous result has been viewed. The level test is offered once per account. | Frozen question pools; server checks on attempt creation; `ExamRatingState.level_test`. |
| NFR-16 | Optional analytics | Usage, crash and performance data (Firebase Analytics, Crashlytics, Performance) are collected only while the logged-in account has accepted the optional analysis item; collection is off at launch, when logged out, offline, undecided or after switching accounts. No account ID is attached to Firebase data. Events from before consent are never sent later. Mini-game play records and Exam session statistics are stored on the server only with the same consent, and withdrawing it deletes them. | PR #32, PR #34; API v0.17.0; `docs/TELEMETRY.md`; `PrivacyInfo.xcprivacy` (additions uncommitted in the build). |
| NFR-17 | Responsiveness at start | After login or sign-up the home screen opens as soon as the account and consent state are ready; the Practice list (1,550 questions) loads afterwards in up to 8 requests of 200. | PR #34: on a Mac the list download fell from about 6.7 s to about 35 ms of response reading for 31 pages. **Not measured on a real iPad or against the deployed server.** |
| NFR-18 | Beta data retention | During the beta, account and learning data are kept until account deletion or 90 days after the beta, whichever comes first; optional recovery backups for at most 30 days; contact messages for at most 90 days. Staff accounts are excluded from automatic beta expiry. | Privacy policy and terms (`backend/policies/`); `docs/BETA-READINESS.md`. Automatic expiry not yet exercised (beta not started). |

## 7. User interface requirements

### 7.1 Screen flow and failure handling

The flow below reflects the TestFlight build 0.1.0 (1) (`fed02e5c` plus the uncommitted changes named at the top). Screen captures of the v0.3 build are kept below for reference; the screens marked as changed in section 7.2 look different now. Captures of the Iteration 4 screens are in `docs/screenshots/` and the current visual designs are in the team's Figma wireframe file.

```mermaid
flowchart LR
  S1["S1 Sign up + consents"] -->|"회원가입"| S3["S3 Home"]
  S2b["S2b Log in"] -->|"로그인"| S3
  S2b -. "required consent missing" .-> S28["S28 Re-consent sheet"] --> S3
  S3 --> S4["S4 History"]
  S3 --> S5["S5 Profile"]
  S3 --> S6["S6 Settings"] --> S29["S29 Contact form"]
  S3 -->|"Daily Training"| S24["S24 Daily Training"]
  S3 -->|"Minigames"| S20["S20 Minigames staircase"]
  S3 -->|"Practice"| S7["S7 Practice entry"]
  S3 -->|"Exam"| S27["S27 AI consent (once)"]
  S27 -->|"동의하고 시작하기"| S26["S26 Level test (once)"]
  S26 -->|"레벨 테스트 시작 / 다음"| S16
  S26 -->|"시험 시작하기"| S15
  S3 -->|"Exam (consent and rating exist)"| S15["S15 Choosing questions"]
  S7 -->|"난이도 선택"| S7a["S7a Level grid"] --> S8["S8 Question list"]
  S7 -->|"클래식"| S13["S13 Composers"] --> S8
  S8 --> S9["S9 Question intro"]
  S15 --> S15a["S15a Exam selection"] --> S16["S16 Exam intro"]
  S15 -->|"open or unviewed Exam"| S19
  S9 -->|"시작하기"| S10["S10 Ready"]
  S16 -->|"시작하기"| S10
  S10 -->|"청음 시작"| S11["S11 Writing"]
  S11 -->|"답안 제출"| S12["S12 Confirm popover"]
  S11 -->|"나가기 (Practice: discarded; Exam: kept, to S3)"| S8
  S12 -->|"Practice"| S14["S14 Self-grading"]
  S12 -->|"Exam"| S19["S19 Exam result (grading → result)"]
  S19 -->|"다음 시험 고르기"| S15
  S19 -->|"level test stage"| S26
  S14 -->|"채점 완료"| S7
  S20 --> S25["S25 Echo Dragon stage"]
  S20 --> S22["S22 Memory run stage"]
  S20 --> S23["S23 Rhythm puzzle stage"]
  S24 --> S22
  S24 --> S23
  S24 --> S9
  S10 -. "file check fails: 악보 준비 재시도" .-> S10
  S12 -. "network lost: 제출 복구" .-> S11
  S19 -. "failed: 채점 다시 시도" .-> S19
```

Solid arrows are user inputs; dotted arrows are automatic branches and failure handling. Disabled inputs and other failures are listed in section 7.2.

v0.3 captures (for reference only):

![solfège UI flow with inputs and failure handling, v0.3](images/ui-flow-v0.3.png)

### 7.2 Screen behavior

"Changed" marks screens that differ from v0.4. S2 (learning goal), S17 (scale banner), S18 (separate grading screen) and S21 (Memory run setup) no longer exist in the reachable flow.

| Screen | Allowed input | Result | Not allowed / failure |
| --- | --- | --- | --- |
| S1 Sign up (changed) | Username, nickname, password, confirmation; consent items, "전체 동의", "보기"; "회원가입"; "로그인" link; settings icon; tap outside to close the keyboard. | Fields open one at a time; success opens S3. | "회원가입" disabled until fields are valid and required items are checked. Items not loaded: "동의 항목 다시 불러오기". Taken username keeps the next field closed. Failed request clears the passwords. Changed policy version: items reload unchecked. Rate limit shows the wait on the button. |
| S2b Log in (changed) | Username, password, "로그인 상태 유지", "로그인", "회원가입" link, settings icon. | Opens S3 (or S28 first). | Red message under the password. Rate limit shows the wait on the button. "로그인 취소" while checking. |
| S3 Home (changed) | Daily Training, Minigames, Practice, Exam keys; "연습 기록", settings, "내 프로필". | Opens S24, S20, S7, S15 (or S27/S26/S19), S4, S6, S5. Keys play menu sounds if enabled. | Offline: Daily Training, Practice and Exam disabled with "연결 후 사용할 수 있어요". |
| S4 History (changed) | "이전 달" / "다음 달"; "기록 종류"; a record; "기록 더 보기". | Opens a read-only result, or self-grading still to finish. | Loads from the server; unsubmitted attempts and unviewed Exams are not listed. Empty state "아직 연습 기록이 없어요". |
| S5 Profile (changed) | Back. | Shows "현재 레이팅", "최근 Exam" with the latest change and the week's summary. | No "Exam으로" shortcut. |
| S6 Settings (changed) | "악기 음색"; "메뉴 건반 소리"; "미니게임 진행 상황 초기화"; "선택 정보 수집"; "이용약관", "개인정보처리방침", "출처와 라이선스", "문의·버그 신고"; "로그아웃"; "계정 삭제". | Applies the change; documents open in the app; contact opens S29. | Reset, logout and deletion need confirmation. No demo switch or server address in release builds (development builds only). Logged out: only "로그인" in the account group. |
| S7 Practice entry (changed) | "난이도 선택"; "클래식"; "홈". | Opens S7a or S13. | No resume row. |
| S7a Level grid | Level 1-9 card; back. | Opens S8 for that level. | - |
| S8 Question list (changed) | "박자" menu; "조성" popover (by signature count or by key); "정렬"; "완료된 문제 표시하기"; question row; pull to refresh; back. | Opens S9. Rows are named "Level N-M" (or the classical title). | Not connected: "학습 공간에 연결해 주세요". Still loading: "문제 목록을 불러오는 중". No match: "필터 초기화". All completed: "완료된 문제 보기". |
| S9 Question intro | "시작하기"; back. | Creates an attempt and opens S10. | Question version changed on the server: reloads and retries once. |
| S10 Ready | "청음 시작". | Starts playback; opens S11. | Toolbar and canvas locked. Failed check: "악보 준비 재시도". |
| S11 Writing (changed) | Pencil strokes; pen, eraser, three widths, undo, redo, "손가락으로 쓰기"; "다음 구간"; "답안 제출"; "시험 모드 안내"; back. Practice only: "일시 정지"/"재생", tap a progress cell. Exam only: "이어서 재생" after an interruption. | Strokes save automatically; submit opens S12. First visit per account opens the exam-mode tutorial. Back asks "연습을 그만둘까요?" (discard) or "시험 화면에서 나갈까요?" (kept). | Undo and redo disabled when unavailable. Finger input ignored unless the toggle is on. Save failure locks editing ("필기 저장 재시도"). Exam: no pause, progress bar inactive. |
| S12 Confirm submit | "답안 제출"; "계속 작성하기". | Freezes and sends the answer; opens S14 or S19. | After confirming, the answer cannot be edited. Network loss: "제출 복구". |
| S13 Composers (changed) | Composer; credits. | Opens S8 for that composer ("클래식 · <composer>"). | Load failure: "다시 불러오기". Not available in Exam. |
| S14 Self-grading (changed) | Tap a measure of "정답 악보" (play) or "내 악보" (mark 음정, 리듬, 기타); "전체 다시듣기"; "채점 완료" → "채점 완료" / "계속 채점하기"; back. | Saves marks and returns to S7 (S13 for a classical melody, S24 in Daily Training, S4 when opened from history). | Back before "채점 완료": "자기채점을 그만둘까요?" (discard). Read-only when opened completed from history. Score load failure: "다시 불러오기". Conflict: "서버 표시 적용" or "내 표시 유지". |
| S15 Choosing questions | None. | Opens S15a, or the open or unviewed Exam. | Failure returns to S3 with an alert. AI grading paused: "AI 채점을 잠시 멈췄어요". |
| S15a Exam selection (changed) | "도전 문제", "적정 문제", "쉬운 문제"; "다시 추천받기" when no offer is shown; "홈". | Reserves the question and opens S16. | Card without a candidate is disabled. Changed offer: "시험 정보가 변경되었어요. 문제를 다시 추천받아 주세요." |
| S16 Exam intro | "시작하기"; back. | Same as S9 for the reserved question; the title is "Exam". | Another question cannot be chosen. |
| S19 Exam result (changed) | Tap a measure of "정답 악보"; "전체 다시듣기"/"정지"; tap the AI feedback; "평가 남기기"; "채점 다시 시도"; "다음 시험 고르기"; "홈". In the level test: "레벨 테스트로 돌아가기". | While grading: "답안을 살펴보고 있어요". When completed and shown: marks the result as viewed; red error marks, score, rating change, short feedback; plays a measure; opens the full feedback, the beta survey sheet or S15. | "다음 시험 고르기" grey ("채점 중") until grading and the rating update finish. Failed: "채점을 완료하지 못했어요", plus retry if retryable. Paused: "AI 채점을 잠시 멈췄어요". Survey hidden when the server turns it off. |
| S20 Minigames staircase (changed) | Any of 30 keys; "홈". | Prepares S25, S22 or S23 for that stage; toast on a cleared stage. | Offline: Rhythm puzzle keys shake and show a message. |
| S22 Memory run stage (changed) | "시작"; piano keys; tap a measure; "한 음 취소"; "이 마디 지우기"; "바로 다시 듣기"; "예비박부터 다시 듣기"; "제출"; "정답 보기"; "다음"; "?"; ✕. | Next question, then the stage result with "완료하기" (or "다음 항목" in Daily Training). | Input disabled while the melody plays. Only the highlighted first note is accepted first. ✕ asks "게임 종료". |
| S23 Rhythm puzzle stage (changed) | "시작"; tap, drag or remove a piece; "되돌리기"; "타이 연결"; "바로 다시 듣기"; "예비박부터 다시 듣기"; "제출"; "정답 보기"; "다음"; "?"; ✕. | Feedback, next question, then the stage result. | "제출" disabled until the melody was heard to the end. Blanks: position shown, not graded. Drop that does not fit: piece stays. ✕ asks "게임 종료". |
| S24 Daily Training (changed) | "시작하기" / "이어서 하기"; a row; back. | Opens the item (S22 set, S23 set or S9). Shows the streak. | Offline: Practice and Rhythm puzzle rows disabled with "연결 후 풀 수 있어요". Pool not loaded: "다시 시도". All done: no button. |
| S25 Echo Dragon stage (changed) | "시작"; "드래곤 다시 듣기"; two keys from the shown starting note; "한 음 취소"; "제출"; "다음"; "?"; ✕. | Reply played back, dragon reacts; next question or stage result. | Wrong answer loses a heart; third loses the stage. Wrong first note only shows a message. ✕ asks "정말 종료하시겠습니까?". |
| S26 Level test (new) | "레벨 테스트 시작"; "건너뛰기" → confirm; "다음"; "여기서 마치기"; "채점 결과 자세히 보기"; "결과 보기"; "시험 시작하기"; "홈". | Opens the next stage (S16), the full result (S19), "나의 첫 레이팅", then S15. | Skipping needs a second confirmation and sets the rating to 0.0. Next stage offered only at 80 points or more. |
| S27 AI consent sheet (new) | "개인정보처리방침"; "동의하고 시작하기"; "돌아가기". | Records the consent and continues the Exam action. | Without consent no Exam, submission or retry is sent. |
| S28 Re-consent sheet (new) | Consent items, "보기", "전체 동의"; "동의하고 계속하기"; "로그아웃". | Saves the consents and opens S3. | Required items unchecked: the service cannot be used; the sheet explains logout or account deletion. |
| S29 Contact form (new) | "제목", "내용"; "문의 보내기"; "이메일로 문의하기"; "닫기". | "문의를 보냈어요" after the server stores it. | Title over 120 or body over 4,000 characters is refused. |

## 8. Status of v0.1 open decisions

| ID | v0.1 open decision | Status in v0.5 |
| --- | --- | --- |
| O-01 | Notation input UI | **Resolved:** free handwriting with Apple Pencil (Pencil only in v0.4; optional finger writing since v0.5). |
| O-02 | Grading rules | **Resolved:** AI evaluation in Exam (one request per job since v0.5), self-grading in Practice, exact automatic grading in the mini-games. Unreadable notes are graded wrong. Accuracy threshold declared but not measured (NFR-11). |
| O-03 | Question parameters | **Resolved:** 8 bars and treble clef; 16 meters and key signatures up to six sharps or flats. Nine difficulty levels from a versioned difficulty score. |
| O-04 | Past-exam acquisition | **Closed:** dropped; other sources are used instead. |
| O-05 | Content review workflow | Partly resolved: imported and generated questions pass automatic checks and are published as immutable versions. There is no formal human review step. |
| O-06 | AI provider, output, failures | **Resolved:** OpenRouter, fixed JSON schema, explicit retry only. |
| O-07 | Exam timer and device | **Resolved:** per-pause writing timer, no overall limit, no auto-submit, iPad only. |
| O-08 | Interruption | **Resolved:** the attempt is kept, and the drawing and playback position are restored. Practice resumes from the same position; Exam needs "이어서 재생". |
| O-09 | Account policies | **Resolved:** username and password, no email, no password recovery, single token per user, in-app deletion; since v0.5 age 14+ confirmation and versioned consents (terms, privacy, optional analysis, AI answer sharing). |
| O-10 | Goal onboarding | **Closed in v0.5:** the learning goal was removed (it never changed features). The Exam level test now sets the starting point instead. |
| O-11 | History | **Resolved:** monthly records and the profile summary come from the server since v0.5 (same on every iPad). Minigames progress and the Daily streak stay on the device. |
| O-12 | Technical stack | **Resolved:** see the Design Documentation. |

## 9. References

- [Design Documentation](Design-Document)
- API contract v0.17.0: [`docs/solfege-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/fix/telemetry-and-misc/docs/solfege-api/API-CONTRACT.md) (on branch `fix/telemetry-and-misc`, PR #34; `main` has v0.16.0)
- Onboarding: [`docs/ONBOARDING.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/ONBOARDING.md)
- Practice and Exam: [`docs/PRACTICE-EXAM.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/PRACTICE-EXAM.md), [`docs/PRACTICE-LEVELS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/PRACTICE-LEVELS.md), [`docs/EXAM-RATING-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/EXAM-RATING-V1.txt)
- Mini-games: [`docs/MELODY-RUN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/MELODY-RUN.md), [`docs/RHYTHM-PUZZLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/RHYTHM-PUZZLE.md), [`docs/ECHO-DRAGON.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/ECHO-DRAGON.md)
- Content delivery: [`docs/CONTENT-DELIVERY.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/CONTENT-DELIVERY.md)
- Level test: [`docs/LEVEL-TEST-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/LEVEL-TEST-V1.txt)
- Minigames stages and tutorials: [`docs/DRILL-STAGE-SETS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/DRILL-STAGE-SETS.md), [`docs/TUTORIAL-OVERLAYS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/TUTORIAL-OVERLAYS.md)
- Beta preparation: [`docs/BETA-READINESS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/BETA-READINESS.md), [`docs/BETA-FEEDBACK-2026-12-02.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/BETA-FEEDBACK-2026-12-02.md), [`docs/SERVER-FEEDBACK-2026-12-02.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/SERVER-FEEDBACK-2026-12-02.md)
- Telemetry: [`docs/TELEMETRY.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/TELEMETRY.md), [`docs/TELEMETRY-DESIGN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/fix/telemetry-and-misc/docs/TELEMETRY-DESIGN.md) (PR #34)
- Second UAT session: `UAT_Analysis_Report_Cycle2_Team13.pdf` (team files)
- [EarMaster](https://www.earmaster.com/) and [Complete Ear Trainer](https://completeeartrainer.com/) official websites
