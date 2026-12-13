# solfège - Requirements & Specifications

Version 0.6 | 13 December 2026 | Final update

**At a glance**

- **Product:** an iPad app for melodic dictation, the skill tested in Korean music entrance and teacher-certification exams.
- **Platform:** iPadOS 17 or later, Apple Pencil (finger writing optional). Online app on the team server `https://team13.swpp-2026-a.snu.ac.kr/api/v1/`.
- **Target users:** students preparing for Korean music exams; the closed beta (2026-12-07 to 12-13) mainly reached composition undergraduates aged 14 or older.
- **Modes:** Daily Training; Minigames (30 fixed stages of Memory run, Rhythm puzzle and Echo Dragon); Practice with self-grading (1,550 questions in nine levels, plus 34 classical melodies); Exam with AI evaluation and a rating (387 questions, first-Exam level test).
- **Final build:** `main` at `b5fe7ccd` (merge of PR #36, 2026-12-06; CI run 47648929095 passed), the same app code as **TestFlight 0.1.0 (2)**, which the beta testers received.
- **Validation:** UAT acceptance rose from 76 % to 96.7 % (section 5.1); alpha SUS mean 74.2 (3 testers); beta results not yet aggregated.
- **Open gaps:** AI accuracy not measured (NFR-11), advisory label missing on the Exam result (NFR-10), daily AI limits not enforced (NFR-04).

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-21 | Baseline: Android client, Daily/Practice/Exam modes, mandatory stories, open decisions O-01 to O-12. |
| 0.2 | 2026-10-26 | Named SORI; moved to iPad with Apple Pencil; scope narrowed to exam-style dictation with AI evaluation. |
| 0.3 | 2026-11-06 | Renamed **solfège**. Accounts, Practice (self-grading) vs Exam (AI), Drill mini-games, level lists, classical library; stories renumbered. |
| 0.4 | 2026-11-20 | Daily Training, 30-key Drill staircase with Echo Dragon, nine Practice levels, rating-based Exam with its own pool; first UAT session. |
| 0.5 | 2026-12-04 | Beta preparation on TestFlight 0.1.0 (1): learning goals removed (US-03), consents (US-23), level test (US-22), contact form (US-24), fixed Minigames stages with tutorials, Daily streak, Practice discard on exit; second UAT session. |
| 0.6 | 2026-12-13 | Final update for `main` `b5fe7ccd` = TestFlight 0.1.0 (2). Eleven stories updated for the post-12-04 changes (section 5.3). UAT outcome, findings table, expert interviews and alpha SUS added. Text shortened; old story-change tables condensed (5.4). |

This document states what solfège does for learners. The [Design Documentation](Design-Document) covers how it is built; the [Testing Documentation](Testing-Documentation) covers how it is verified.

**"Implemented"** means the behaviour is in `main` at `b5fe7ccd944efc4d5da41b8b9d76bb2b3dcf1b64`. TestFlight 0.1.0 (2), archived on 2026-12-06, has the same app code (only `scripts/check_beta_release.py` changed afterwards). Build 1 (2026-12-03) came from an uncommitted working tree; commit `38ecdb81` added its release fixes, so build 2 is reproducible from `main`. "Implemented" does not mean formally accepted: the UAT sessions used earlier builds (section 5.1).

## 2. Project abstract

solfège recreates the Korean melodic dictation exam on an iPad. The learner hears a scale, a count-in and an 8-bar melody in fixed segments with timed writing pauses, and writes the answer freely on a blank staff with Apple Pencil (or a finger).

- **Practice:** choose a question by level or from the classical library, compare the answer with the correct score, replay measures and mark mistakes.
- **Exam:** a one-time level test sets the starting rating. The app then offers a challenge, a matched and an easy question; a server-side AI returns a score, error marks and Korean feedback, and the rating moves.
- **Minigames:** 30 fixed stages graded exactly, without AI: Memory run (restore a melody on a keyboard), Rhythm puzzle (rebuild a rhythm from notation pieces), Echo Dragon (answer an interval from a new starting note).
- **Daily Training:** two mini-game sets and two Practice questions per day, with a streak.

Accounts need explicit consent for the service, optional analysis and AI answer sharing. Submissions survive network loss without loss or double grading.

## 3. Customers and product scope

### 3.1 Target customers

The target customers are Korean students preparing for music exams with melodic dictation. Teachers who manage classes and outside content authors are out of scope.

| Customer | Main use case |
| --- | --- |
| Music college entrance applicant (음대 입시) | Timed dictation in the exam format, with feedback and a rating when no teacher is present. |
| Arts middle or high school applicant (예중·예고 입시) | Building skill step by step through the nine Practice levels. |
| Arts middle or high school student (예중·예고 재학생) | Regular practice alongside lessons, for example Daily Training. |
| Secondary music teacher-certification candidate (중등 음악 임용) | Exam-style dictation drills. |
| Other learners (기타) | Low Practice levels and mini-games. |

**Expert interviews** (a music educator, about 30 min; a composition major, about 53 min) confirmed the core need: a review loop of *listen again → fix the answer → compare with the reference*, automatic segment replay, separate pitch and rhythm training, and varied rhythm and meter questions. This supports self-grading with measure playback (US-08), the exam-format segments (US-11) and separate Memory run and Rhythm puzzle games (US-14, US-15).

**Closed beta.** Free, 2026-12-07 00:00 to 2026-12-13 23:59 KST, on TestFlight 0.1.0 (2) against the team server. Open to music majors aged 14 or older (per the in-app terms and privacy policy); mainly composition undergraduates took part. There is no guardian consent, so under-14s are excluded. AI feedback star ratings were collected; results are not yet aggregated.

### 3.2 Scope

Every feature in section 5 is implemented in the final build. Uncommitted ideas stay out of section 5.

| Status | Features |
| --- | --- |
| **Implemented** | Accounts with service, analysis and AI consents (US-01 to US-04, US-23); home (US-05); Practice with levels, filters, classical library and self-grading (US-06 to US-08); level test and rating-based Exam with AI evaluation (US-09, US-22); exam-format playback, handwriting and safe submission (US-10 to US-13); Minigames staircase with three games (US-14, US-15, US-20, US-21); Daily Training (US-19); server history, offline use, instrument choice and contact form (US-16 to US-18, US-24); online content delivery with a bounded cache and a small installed Minigames course. |
| **Under discussion (not committed)** | Weakness statistics; onboarding practice time; error positions on the answer image; generated questions; "hard measure" and "find the wrong note" games; cross-device Minigames progress and streak; server-side Practice numbers. |
| **Not planned** | Payment; Android client; archive of actual past exam papers; learner-chosen tempo; use by learners under 14; a learner-facing offline demo (development and test fixture only). |

**Scope changes.** v0.6 adds no feature; section 5.3 lists the final behaviour changes. Earlier changes are in section 1.

## 4. Competitive landscape

solfège is the only option found that combines handwritten answers, the exam-style playback schedule and Korean AI feedback. It is weaker in chord drills and statistics.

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

O = provided, X = not provided, △ = partial, - = not checked. Competitor data come from the official descriptions ([EarMaster](https://www.earmaster.com/), [Complete Ear Trainer](https://completeeartrainer.com/)), checked on 2026-10-21 and not re-checked. An X means not found there, not proven absent. The experts' core need (section 3.1), a review loop with segment replay, is where solfège differs most.

## 5. Functional requirements

Screen IDs refer to section 7. Quoted Korean text is the exact text shown in the app.

### 5.1 User acceptance test

**Result: acceptance rose from 76 % in cycle 1 (56 of 74 steps, 2026-11-16) to 96.7 % in cycle 2 (58 of 60 steps, 2026-11-23).** One cycle-2 tester gave 5 on every step. Details: Testing Documentation, sections 5.2-5.3.

- **UAT stories:** US-01, US-08, US-09, US-14, US-15, US-19, US-20 (Week 12 sheet `team13-iter4-uat.xlsx`): sign-up, both dictation modes, the three mini-games and Daily Training. Cycle 2 tests the mini-games as one "Minigames" block (10 steps) via US-21, because the numbered levels of the Week 12 sheet were never merged.
- **Cycle 1:** one external tester, demo build `ab39a46` (branch `iteration-4-demo`).
- **Cycle 2:** two testers (iPad Pro 11", iPad Air 13", Apple Pencil), [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/28) build, 30 steps each (`UAT_Team13_PR28.xlsx`). Rejected: a loading message that flashed too briefly (US-09) and a history button the tester could not find (US-08).
- **Not yet through UAT:** behaviour added after the PR #28 build, including consents, Practice discard and the v0.6 changes.

Findings from heuristic evaluation (HE), UAT and alpha, and the fixes in the build:

| Source | Finding | Fix (story) |
| --- | --- | --- |
| HE | Text-heavy tutorial; grading progress invisible | Overlay tutorials (US-11, US-21); grading stage display and retry of the same answer (US-09) |
| UAT 1 | Tutorial did not appear; self-grading popover position and result saving unclear | Tutorial runs on first use; self-grading redesigned with a single save (US-08) |
| UAT 2 | AI feedback truncated; no feedback when an Echo Dragon heart is lost | Full feedback text (US-09 AC 7); heart-loss animation (US-20 AC 4) |
| Alpha (3 testers, SUS 85 / 77.5 / 60, mean 74.2) | Crash during playback on the self-grading screen | Audio lifecycle restructured; 50 repetitions on the real audio path; 12 ms fade before pause (US-08) |

### 5.2 User stories

#### Account and home

##### US-01 - Sign up (UAT)

As a new learner, I want to create an account with a username and password, so that my practice records belong to me.

**AC 1. Given** a valid username (lowercase letter first; lowercase letters, digits, `_`; 4-20 characters), **when** typing pauses, **then** availability is checked and the nickname field opens. A taken username shows "이미 사용 중인 아이디예요. 다른 아이디를 입력해 주세요." and the next field stays closed.

**AC 2. Given** I type a password, **when** it is shorter than 8 characters, **then** "8자 이상 입력해 주세요" appears (red); without a letter or digit, "영문과 숫자를 함께 넣어 주세요" (red); otherwise "사용할 수 있는 비밀번호예요" (green). Common or username-like passwords are allowed.

**AC 3. Given** the confirmation differs, **when** I type it, **then** "비밀번호가 일치하지 않아요" (red) appears and "회원가입" stays disabled; a match shows "비밀번호가 일치해요" (green).

**AC 4. Given** the form is open, **when** consent items load, **then** "만 14세 이상입니다", "이용약관 동의" and "개인정보 수집·이용 동의" are "필수" and "앱 이용·오류 분석 정보 수집 동의" is "선택". Nothing is pre-checked; "전체 동의" checks or clears all; "보기" opens the server document (privacy policy v2) in the app. A load failure offers "동의 항목 다시 불러오기".

**AC 5. Given** valid fields and all required items checked, **when** I select "회원가입", **then** the account is created with my choices (declined optional item sent as declined), I am logged in and home opens.

**AC 6. Given** sign-up fails, **when** the error shows, **then** only the password fields clear; "잊으면 복구할 수 없어요." is always visible. A changed consent version reloads the items unchecked.

Screens: S1, S2b.

##### US-02 - Log in and out

As a returning learner, I want to log in and log out, so that I can use my account and protect it on a shared iPad.

**AC 1. Given** valid credentials, **when** I select "로그인", **then** home opens; with "로그인 상태 유지" on (default) I stay logged in after relaunch.

**AC 2. Given** wrong credentials, **when** I select "로그인", **then** "아이디 또는 비밀번호가 맞지 않아요." appears under the password.

**AC 3. Given** too many attempts, **when** the server refuses, **then** the button shows "N초 후 다시 시도할 수 있어요" and stays disabled until then.

**AC 4. Given** I am logged in, **when** I confirm "로그아웃할까요?", **then** all devices on the account are signed out; drawings on this iPad are kept.

**AC 5. Given** a field has focus, **when** I tap an empty area, **then** the keyboard closes.

**AC 6. Given** login succeeded, **when** the account is ready, **then** home opens without waiting for the consents lookup or the Practice list, which continue in the background ("문제 목록을 불러오는 중" in Practice). Analytics stays off until my consent choice arrives; a missing required consent opens its sheet when the lookup answers (US-23 AC 2). A list failure keeps me logged in and shows the error.

Screens: S2b, S3, S6.

##### US-03 - Set a learning goal (removed in v0.5)

Retired in [PR #27](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/27) (API v0.15.0, migration `0011_remove_learning_goal`, which deletes stored goals). The goal never changed any feature. The ID is not reused.

##### US-04 - Delete my account

As a learner, I want to delete my account from the app, so that my data does not stay on the server when I stop using it.

**AC 1. Given** I am logged in, **when** I confirm "계정을 삭제할까요?" after "계정 삭제", **then** my account, attempts, answers, results, rating, level test state, consents, contact messages and mini-game records are deleted from the server, and drawings, records, Daily sets and streak are removed from this iPad. The dialog warns that this cannot be undone.

**AC 2. Given** the dialog is open, **when** I select "취소", **then** nothing is deleted.

**AC 3. Given** an administrator account, **when** deletion is requested, **then** the server refuses.

Screens: S6.

##### US-05 - Choose what to do from home

As a learner, I want one screen that shows every study mode, so that I can start quickly.

**AC 1. Given** I am connected, **when** home opens, **then** it greets me and shows four piano keys (Daily Training, Minigames, Practice, Exam) plus "연습 기록", settings and "내 프로필".

**AC 2. Given** an Exam that is not submitted, grading, or not yet viewed (any device), **when** home opens, **then** "진행 중" appears next to "Exam". A Daily streak shows "🔥 N일 연속" on the Daily key (US-19). There is no Practice resume notice.

**AC 3. Given** "메뉴 건반 소리" is on (default), **when** I press a home key, **then** it plays F4, G4, A4 or B4 in a fixed marimba-like menu voice with a short room reverb, without stopping other playback. It does not follow the chosen instrument.

**AC 4. Given** I am offline, **when** home opens, **then** Daily Training, Practice and Exam are disabled ("연결 후 사용할 수 있어요") and Minigames stays available.

Screens: S3, S5.

#### Dictation

##### US-06 - Choose a Practice question

As a learner, I want to choose questions by difficulty, key and meter, so that I can practise at the right level.

**AC 1. Given** I open Practice, **when** the entry loads, **then** I see "새로 연습하기" with "Level 1–9" / "난이도 선택" and a "클래식" row; no resume row.

**AC 2. Given** I select "난이도 선택", **when** the grid opens, **then** Level 1-9 hold 59, 253, 227, 411, 134, 44, 40, 21 and 361 questions (1,550).

**AC 3. Given** a level, **when** the list shows, **then** rows show "Level N-M", key, meter, tempo and difficulty (one decimal), with filters "박자" and "조성" ("조표 없음" for none) and "정렬": "난이도 낮은순" (default), "난이도 높은순", "문제번호순". While downloading: "문제 목록을 불러오는 중".

**AC 4. Given** the key filter, **when** I open it, **then** "조표 개수로 선택" offers "전체", "다장조 · 가단조만" or "조표 N개까지" (empty options disabled), and "조성 직접 선택" selects several keys, confirmed with "적용".

**AC 5. Given** "완료된 문제 표시하기" is off (default), **when** the list updates, **then** completed questions are hidden; on, they show "완료".

**AC 6. Given** no match, **when** the list updates, **then** "조건에 맞는 문제가 없어요" with "필터 초기화"; all completed: "이 레벨의 문제를 모두 풀었어요" with "완료된 문제 보기".

**AC 7. Given** I am writing a Practice answer, **when** I go back and confirm "연습을 그만둘까요?", **then** the attempt, drawing and pending saves are discarded on the iPad and server and never appear in history; "계속 풀기" stays. Offline, the discard is queued; the attempt is never reopened.

**AC 8. Given** an attempt in progress, **when** the app is backgrounded or closed by the system, **then** it is kept and reopens with my drawing.

Screens: S7, S7a, S8, S11.

##### US-07 - Practise with classical melodies

As a learner, I want to take dictation from melodies by famous composers, so that practice feels closer to real music.

**AC 1. Given** I select "클래식", **when** the library opens, **then** I can pick one of 9 composers (34 melodies).

**AC 2. Given** a composer, **when** "클래식 · <composer>" opens, **then** it uses the US-06 list with its own filter settings; rows show meter, key, actual tempo, difficulty and completed mark. Default sort "문제번호순".

**AC 3. Given** a fixed tempo, **when** difficulty is shown, **then** faster playback scores harder. The score only sorts and displays; it does not place the melody in a level or the Exam pool.

**AC 4. Given** I pick a melody, **when** it opens, **then** it follows the Practice flow and returns to the library after self-grading. Not used in Exam or Daily Training.

Screens: S13, S8, S9.

##### US-08 - Take dictation in Practice and grade myself (UAT)

As a learner, I want to compare my answer with the correct score, listen to measures again and mark my mistakes, so that I can review without waiting for AI.

**AC 1. Given** I submit, **when** "정답과 비교하기" opens, **then** "정답 악보" is above "내 악보", the melody plays once automatically and "전체 다시듣기" replays it. No AI request, no numeric score.

**AC 2. Given** the comparison, **when** I tap a "정답 악보" measure, **then** it plays; tapping elsewhere stops playback.

**AC 3. Given** the comparison, **when** I tap a "내 악보" measure ("내 악보에서 틀린 마디를 선택해주세요."), **then** a popover "N마디" marks or clears 음정, 리듬, 기타 in any combination; the footer counts "N개 마디 표시".

**AC 4. Given** I select "채점 완료", **when** "채점을 마칠까요?" appears, **then** it states "N개 마디의 오답 표시를 저장합니다." or "오답 표시 없이 채점을 완료합니다."; confirming saves and returns to Practice (or the classical library, or Daily Training); "계속 채점하기" stays.

**AC 5. Given** the record changed elsewhere, **when** I save, **then** I choose "서버 표시 적용" or "내 표시 유지"; a lost response is resent as the same request.

**AC 6. Given** a completed record, **when** opened from "연습 기록", **then** it is read-only; an unfinished self-grading can be completed there. Each save is stored as a server revision.

**AC 7. Given** self-grading is unfinished, **when** I go back, **then** "자기채점을 그만둘까요?" warns that the practice will not be saved; "나가기" discards as in US-06 AC 7, "계속 채점하기" stays. A completed record is never discarded.

Screens: S14.

##### US-09 - Take an Exam with AI evaluation (UAT)

As a learner, I want to choose a challenge, matched or easy question for my rating and have an AI evaluate my handwritten answer, so that I get exam-like conditions, feedback and a rating that tracks my level when no teacher is present.

**AC 1. Given** my first Exam on this account, **when** I select Exam, **then** the AI consent (US-23 AC 3) and the level test (US-22) come first; afterwards Exam goes straight to the selection.

**AC 2. Given** I have a rating, **when** I select Exam, **then** "나의 레이팅" and three cards "도전 문제", "적정 문제", "쉬운 문제" show difficulty and "내 레이팅 대비", without key, meter or tempo. "한 번 고른 문제는 바꿀 수 없어요."

**AC 3. Given** no Exam started, **when** I reopen Exam, **then** the same three questions are offered. A card without an unseen question shows "아직 풀지 않은 문제가 없어요" and is disabled.

**AC 4. Given** I select a card, **when** the intro opens, **then** the question is reserved. Exam questions come from a pool separate from Practice, without classical melodies, and a previously attempted question is never offered again.

**AC 5. Given** an Exam not submitted, grading, failed or unviewed, **when** I select Exam (any device), **then** it or its result opens instead. Leaving the writing screen ("시험 화면에서 나갈까요?") keeps the Exam and never changes the rating.

**AC 6. Given** I submitted, **when** grading runs, **then** "답안을 살펴보고 있어요" (then "피드백을 정리하고 있어요") and "채점에는 약 1분이 걸려요." are shown while polling. "다음 시험 고르기" is grey ("채점 중") until grading and the rating update finish.

**AC 7. Given** grading completed, **when** the result shows, **then** my errors are painted red on the exact notes of "정답 악보" (pitch and rhythm alike), or outlined as a measure where no exact position was given; marks open no popover. A card shows "N점", "레이팅" with the new value and signed change (green up, red down), and the complete "AI 피드백" text (scrollable, not truncated). A correct answer gets a short sentence. Refreshing never re-applies the rating.

**AC 8. Given** a completed result, **when** it is actually displayed, **then** the app reports it as viewed and only then lists the Exam in "연습 기록".

**AC 9. Given** a fresh result (not from history), **when** the screen and correct score are ready, **then** the whole melody plays once automatically after about 0.7 s, even while grading continues, unless I already played or stopped playback. Tapping a "정답 악보" measure (marked ones included) or "전체 다시듣기"/"정지" plays or stops; tapping elsewhere stops.

**AC 10. Given** unreadable or empty measures, **when** graded, **then** a score is still produced with those notes counted wrong. A broken notation convention does not lower the score.

**AC 11. Given** earlier completed Exams, **when** feedback is written, **then** it may use at most eight of them: error-type counts, earlier AI error descriptions (up to 12 per Exam) and each Exam's key, meter and tempo. Earlier scores and ratings are not sent; Practice and mini-game data are not used.

**AC 12. Given** a retryable failure, **when** I select "채점 다시 시도", **then** the same answer is regraded (at most 3 jobs per attempt by default). No automatic paid retry.

**AC 13. Given** operators paused AI grading, **when** I open Exam or a result, **then** "AI 채점을 잠시 멈췄어요" says the answer waits; no new Exam can start.

**AC 14. Given** I viewed a completed result, **when** I select "다음 시험 고르기", **then** a new selection opens with the updated rating, without that question.

**AC 15. Given** the beta survey is on, **when** I select "평가 남기기", **then** I give 1-5 stars and an optional reason (≤ 500 characters), editable later, without effect on score or rating.

Screens: S15, S15a, S16, S19, S27.

##### US-22 - Place my starting rating with a level test

As a new Exam taker, I want a short level test before my first rated Exam, so that the recommended questions match my level from the start.

**AC 1. Given** my account never took or reserved a rated Exam, **when** I open Exam, **then** "레벨 테스트" offers "레벨 테스트 시작" and "건너뛰기", once per account on any device.

**AC 2. Given** I confirm "레벨 테스트를 건너뛸까요?", **when** I skip, **then** my rating starts at 0.0 and the test is never offered again.

**AC 3. Given** I start, **when** a stage opens, **then** it is a normal Exam question: stage 1 easy, 2 medium, 3 advanced, each an unseen Exam-pool question near that difficulty.

**AC 4. Given** a graded stage, **when** I score 80 or more, **then** the next stage is proposed with "여기서 마치기" as an alternative, which asks "레벨 테스트를 여기서 마칠까요?" ("여기서 마치기" / "계속 도전하기"). **When** I score below 80 or finish stage 3, the test ends ("수고했어요! 레벨 테스트는 여기까지예요"). "채점 결과 자세히 보기" opens the normal result.

**AC 5. Given** the test ended, **when** "나의 첫 레이팅" opens, **then** the rating, set once from the best stage, counts up, and "시험 시작하기" opens the US-09 selection.

**AC 6. Given** I leave mid-test, **when** I return, **then** it continues from the same stage.

Screens: S26, S16, S19.

##### US-10 - Prepare a question

As a learner, I want to see the key facts of a question and have the app prepare the score and piano before I start, so that playback does not fail in the middle of an attempt.

**AC 1. Given** a question, **when** the intro appears, **then** it shows the opening staff, key, meter, tempo ("♩ = N"), "마디 재생 순서" (11 segments), "이어폰과 음량을 확인해 주세요" and "시작하기". The title is the question title, or "Exam".

**AC 2. Given** I select "시작하기", **when** the files download, **then** size, SHA-256 and score profile are checked before "청음 시작" appears.

**AC 3. Given** a check fails, **when** preparation ends, **then** "악보 준비 재시도" is offered instead of "청음 시작".

Screens: S9, S10, S16.

##### US-11 - Listen in the exam format

As a learner, I want the melody played with the same segments and writing pauses as the real exam, so that my practice matches exam conditions.

**AC 1. Given** I select "청음 시작", **when** playback begins, **then** after 2 s the key's scale plays at a fixed ♩ = 80, then after 2 s a count-in and the whole melody. A 12-cell progress bar ("스케일" + 11 segments) fills from the left.

**AC 2. Given** the first full playback ended, **when** the schedule continues, **then** measures 1-2, 1-2, 1-4, 3-4, 3-6, 5-6, 5-8, 7-8, 7-8 play, each with a 20 s writing pause; after a count-in, a final full playback is followed by 120 s of writing.

**AC 3. Given** a writing pause, **when** I look at "필기 남은 시간", **then** it counts down to 0:00 (orange in the last 5 s). No overall limit, no automatic submission.

**AC 4. Given** playback is running, **when** I select "다음 구간", **then** (both modes) the next segment starts 1.5 s later, whether the current segment is sounding or pausing; repeated taps move further. During the scale it jumps to the first full playback; during the final playback it goes to the 120 s writing time.

**AC 5. Given** Practice, **when** I select "일시 정지" and "재생", **then** playback and any pause resume where they stopped; tapping a progress cell replays that segment and continues from there.

**AC 6. Given** Exam, **when** playback runs, **then** there is no pause and the progress bar does not react. After leaving the app, "이어서 재생" continues.

**AC 7. Given** the account has never seen the writing screen, **when** the first attempt opens, **then** the "시험 모드" overlay tutorial explains the screen, including "손가락으로 쓰기" for learners without a Pencil, with playback paused. Shown once per account; "시험 모드 안내" reopens it.

Screens: S10, S11.

##### US-12 - Write the answer by hand

As a learner, I want to write notes freely on a staff with Apple Pencil (or my finger, if I choose), so that I answer the way I would on paper.

**AC 1. Given** the attempt started, **when** I write with Apple Pencil, **then** strokes appear and save automatically on this iPad. All 8 measures fit one screen on 11-inch and 12.9/13-inch iPads.

**AC 2. Given** the toolbar, **when** I use it, **then** I switch "펜"/"지우개" and choose "가는 펜", "보통 펜" or "굵은 펜" (highlighted).

**AC 3. Given** nothing to undo or redo, **when** I look at the toolbar, **then** that button is disabled.

**AC 4. Given** the attempt has not started or was submitted, **when** I write, **then** the canvas ignores input.

**AC 5. Given** a drawing save fails, **when** it occurs, **then** editing locks, playback pauses and "필기 저장 재시도" appears.

**AC 6. Given** "손가락으로 쓰기" is off (default), **when** a finger or palm touches the staff, **then** nothing is drawn; turned on, a finger writes too. The choice is kept on this iPad.

Screens: S10, S11.

##### US-13 - Submit safely and compare with the correct score

As a learner, I want my submission to survive network problems, and I want to see the correct score afterwards, so that I can trust the result and learn from it.

**AC 1. Given** I select "답안 제출", **when** I confirm the popover "이 답안으로 제출할까요?", **then** the drawing is frozen, exported as a 2660 × 1692 PNG, uploaded and submitted; "계속 작성하기" closes it. In Exam the popover says the answer cannot be changed later.

**AC 2. Given** the connection fails after freezing, **when** I return, **then** "제출 복구" resends the same image with the same request keys; the server returns the original receipt, never a second answer or job.

**AC 3. Given** an unsubmitted attempt, **when** I am writing, **then** the correct score is never shown.

**AC 4. Given** a submitted attempt, **when** the result opens, **then** the correct score sits above my unmodified handwriting with aligned barlines.

Screens: S11, S12, S14, S19.

#### Minigames (called Drill until v0.4)

##### US-21 - Climb the Minigames staircase

As a learner, I want short mini-game stages laid out as piano keys, so that I can pick a quick drill and see my progress.

**AC 1. Given** I open Minigames, **when** the staircase appears, **then** 30 white keys from C1 to D5 each hold a fixed stage: 10 Echo Dragon (10 questions), 10 Memory run (4) and 10 Rhythm puzzle (5). Questions never change; difficulty rises upwards.

**AC 2. Given** the staircase, **when** I tap any key, **then** that stage is prepared and "시작" begins it; any order is allowed.

**AC 3. Given** a running stage, **when** I look at the progress bar, **then** questions show green (correct), red (wrong or revealed), purple (current) or blank. The result shows "N/M문제 정답". Memory run and Rhythm puzzle clear only with all correct and none revealed; Echo Dragon with 10 questions before three hearts are lost.

**AC 4. Given** a cleared stage, **when** I return, **then** the key stays pressed and "<key> 클리어!" appears; replays keep the clear.

**AC 5. Given** a running stage, **when** I select ✕, **then** "정말 종료하시겠습니까?" asks first; leaving discards this run.

**AC 6. Given** I am offline, **when** I tap a Rhythm puzzle key (no-wifi symbol), **then** it shakes with "서버에 연결하면 Rhythm puzzle 칸을 풀 수 있어요."; Echo Dragon and Memory run work from the installed course.

**AC 7. Given** solved stages, **when** I reopen the app, **then** progress is kept on this iPad until "미니게임 진행 상황 초기화" in settings.

**AC 8. Given** a mini-game's first use on this account, **when** its stage is prepared, **then** an overlay "Tutorial" runs on a practice copy that changes no answers, hearts or progress. "?" reopens it.

Screens: S20.

##### US-14 - Train melody memory with Memory run (UAT)

As a learner, I want to restore a melody I just heard on a piano keyboard, so that I can train my musical memory in a few minutes.

**AC 1. Given** a Memory run question, **when** it plays, **then** a one-bar count-in and a two-bar melody play; allowed key signatures grow by stage (none in stages 1-2, any in the last two).

**AC 2. Given** the melody is sounding, **when** I press keys, **then** the notes are entered silently so they do not mask it. During the count-in input waits ("선율을 듣는 동안 건반 입력을 잠시 기다려 주세요."). Only the highlighted first note ("첫 음 <name> ↓") is accepted first ("강조된 시작음을 먼저 눌러 주세요.").

**AC 3. Given** I enter notes, **when** I press keys, **then** they fill the measures without a time limit. Rhythm, rests and ties are given; only pitch order including octave is graded.

**AC 4. Given** the melody ended, **when** I select "바로 다시 듣기" or "예비박부터 다시 듣기", **then** it replays (without or with count-in) and my notes stay. "한 음 취소" removes the last note; "이 마디 지우기" clears a measure.

**AC 5. Given** a wrong "제출", **when** checked, **then** I correct it in place: first it says wrong, second it shows where, third it shows the answer. Correct moves on with "다음".

**AC 6. Given** a question, **when** I select "정답 보기" and confirm, **then** the answer is shown and the question counts as revealed. A stage asks once ("정답을 보면 이번 스테이지를 클리어할 수 없어요."); a Daily item asks once ("정답을 보면 이 문제는 바로 끝나고 다시 풀 수 없어요.").

**AC 7. Given** I am offline, **when** I open a Memory run stage, **then** it works.

Screens: S20, S22.

##### US-15 - Train rhythm with Rhythm puzzle (UAT)

As a learner, I want to rebuild a rhythm I hear from notation pieces, so that I can practise reading and hearing rhythm.

**AC 1. Given** a Rhythm puzzle question, **when** it plays, **then** a two-measure excerpt follows "1초 후 재생" and a count-in, and the needed pieces appear (unusual lengths get a one-time hint).

**AC 2. Given** the melody has not been heard to the end, **when** I look at "제출", **then** it is disabled.

**AC 3. Given** a question, **when** I tap a piece, **then** it fills the earliest blank; dragging places, moves or removes pieces, and an unfitting drop is ignored. "되돌리기" undoes; "타이 연결" ties neighbouring notes.

**AC 4. Given** blanks remain, **when** I select "제출", **then** "<n>마디 <m>박에 빈칸이 남아 있어요." highlights the position and nothing is graded.

**AC 5. Given** a full board, **when** graded, **then** only the sounding rhythm counts (onsets, durations, rests); two tied quarters equal a half note.

**AC 6. Given** a wrong answer, **when** it is the first, **then** "리듬이 일치하지 않아요. 다시 들어보세요."; the second gives a measure-and-beat hint; the third shows "정답을 공개했어요. 내 답과 비교해 보세요." with the correct rhythm.

**AC 7. Given** a question, **when** I select "정답 보기" and confirm "정답을 볼까요?", **then** the answer is shown and counts as revealed. It asks once per stage ("정답을 보면 이번 스테이지는 클리어할 수 없어요.") or once per Daily item (as US-14 AC 6).

**AC 8. Given** a finished question, **when** saved, **then** it is kept on this iPad and, only with analysis consent (US-23 AC 4), on the server; a refusal is not treated as a failure.

**AC 9. Given** I am offline, **when** I look at the staircase, **then** Rhythm puzzle stages cannot start (US-21 AC 6).

Screens: S20, S23.

##### US-20 - Train intervals with Echo Dragon

As a learner, I want to answer a heard interval from a different starting note, so that I learn to hear intervals rather than copy pitches.

**AC 1. Given** an Echo Dragon stage, **when** I select "시작", **then** the dragon sings two notes; "드래곤 다시 듣기" replays them and clears my input.

**AC 2. Given** the call was heard, **when** I answer, **then** the keyboard shows a different starting note, which I press first, then a second note ("표시된 첫 음부터 눌러주세요."). "한 음 취소" removes the last; a wrong first note only shows a message.

**AC 3. Given** two notes, **when** I select "제출", **then** my notes play back; same interval (semitones) and direction is correct ("같은 음정이에요. 드래곤이 기뻐해요"); inverted direction, octave shift or another start is wrong.

**AC 4. Given** a wrong answer, **when** checked, **then** one of three stage-wide hearts is lost (animated) and I retry. The third mistake ends the stage ("세 번 틀려서 스테이지가 끝났어요"); 10 questions with at most two mistakes clears it. No reveal or skip.

**AC 5. Given** playback is interrupted, **when** I return, **then** no heart is lost.

**AC 6. Given** I am offline, **when** I open a stage, **then** it works (rule-generated questions).

Screens: S20, S25.

#### Daily Training

##### US-19 - Keep a daily habit with Daily Training (UAT)

As a learner, I want a fixed set of four items for each day (two mini-game sets and two Practice questions) that run one after another, so that I can keep a daily habit without choosing what to do.

**AC 1. Given** I am connected, **when** I open "오늘의 트레이닝", **then** it shows the date, a ring "<done> / 4" and four rows: Memory run and Rhythm puzzle sets in random order, then two uncompleted Practice questions near my last level. The set stays the same all day; without a Practice question, only mini-games.

**AC 2. Given** a mini-game item, **when** it runs, **then** it is a whole set (Memory run 4, Rhythm puzzle up to 5) from a Daily-only pool; after the last question "다음 항목 · <next item>" (or "완료") appears and nothing advances by itself. "정답 보기" asks once per item (US-14 AC 6). A load failure offers "다시 시도".

**AC 3. Given** a Practice item, **when** self-grading finishes, **then** it counts as done and I return.

**AC 4. Given** I leave a set with ✕, **when** "게임 종료" is confirmed, **then** the item stays open ("진행 중", "이어서 하기"). Tapping an open row starts only that item.

**AC 5. Given** all four are done, **when** I return, **then** "오늘 완료" and "내일 새 세트가 열려요" appear with no button.

**AC 6. Given** consecutive completed days, **when** I open home or Daily Training, **then** "🔥 N일 연속" shows the streak (0 hidden), stored only on this iPad.

**AC 7. Given** the network drops, **when** I look at the rows, **then** Practice and Rhythm puzzle rows show "연결 후 풀 수 있어요" and are skipped.

Screens: S3, S24.

#### Records and settings

##### US-16 - Review my history

As a learner, I want to see my past attempts by month, so that I can reopen results and see how much I practised.

**AC 1. Given** I open "연습 기록", **when** a month loads from the server, **then** it shows "연습한 날", a "기록 종류" filter and records (50 at a time) with title, time, mode, Exam difficulty and state (score, "자기채점 완료", "채점 중", "채점 재시도 필요", …), the same on every iPad.

**AC 2. Given** an unsubmitted attempt, **when** I look at history, **then** it is not listed; a new Exam appears only after its result was viewed (US-09 AC 8).

**AC 3. Given** I open a record, **when** it appears, **then** a completed result is read-only and back returns to the same month and filter; a pending self-grading can be completed.

**AC 4. Given** no records, **when** I open the screen, **then** "아직 연습 기록이 없어요" appears.

**AC 5. Given** I open "내 프로필", **when** it loads, **then** it shows "현재 레이팅", the latest change and this week's summary.

Screens: S4, S5.

##### US-17 - Keep training without a connection

As a learner, I want the parts of the app that do not need the server to keep working offline, so that a bad connection does not stop me.

**AC 1. Given** I am offline, **when** I open the app, **then** home marks the online modes (US-05 AC 4) and Memory run and Echo Dragon stages work (US-21 AC 6).

**AC 2. Given** I wrote or submitted offline, **when** I reconnect, **then** pending saves, submissions and Practice discards are sent, none lost or duplicated.

**AC 3. Given** a release (TestFlight) build, **when** I open settings, **then** there is no demo switch or server address; both exist only in development builds and tests.

Screens: S3, S6, S20.

##### US-18 - Choose the instrument sound

As a learner, I want to choose the instrument that plays the melody, so that I can practise with a familiar or unfamiliar timbre.

**AC 1. Given** settings, **when** I pick "악기 음색" (클래식 그랜드 피아노, 전기 피아노, 하프시코드, 비브라폰), **then** it is saved on this iPad and used from the next prepared playback for scale, melody and review measures; tempo and schedule do not change. Menu keys keep the fixed menu voice. Mini-games always use the piano (reported in UAT cycle 2, not fixed).

**AC 2. Given** "메뉴 건반 소리" is off, **when** I press home or staircase keys, **then** they are silent; game answer keyboards always sound.

**AC 3. Given** I select "출처와 라이선스", **when** it opens, **then** content attribution and licences are shown; the attribution names no YouTube channels or Naver blog.

Screens: S6.

##### US-23 - Decide what I share

As a learner, I want to agree explicitly to what the service collects and to what is sent to the AI, and to change optional choices later, so that I stay in control of my data.

**AC 1. Given** I sign up, **when** I check consents, **then** they follow US-01 AC 4-5; the optional item stays off unless checked.

**AC 2. Given** a required document changed or no consent is recorded, **when** the consents lookup after login answers, **then** the full-screen sheet "서비스 안내가 바뀌었어요" asks for "동의하고 계속하기", explains that the service needs the required items and offers "로그아웃" (or account deletion in settings).

**AC 3. Given** no current AI consent, **when** I start my first Exam, submit or retry grading, **then** "AI 채점을 위한 답안 전송 안내" lists what is sent (answer image, correct score, this grading, observations from at most eight recent Exams), the route (solfège server → OpenRouter → external AI model provider) and the purpose. "동의하고 시작하기" continues; "돌아가기" cancels with no AI request. Per account and version; Practice and mini-games never need it.

**AC 4. Given** I am logged in, **when** I switch "선택 정보 수집", **then** the choice is saved on my account and governs analytics and server-side play statistics (NFR-16). Turning it off deletes unsent crash reports and stored mini-game records. Logged-out, offline or undecided counts as off.

**AC 5. Given** I want the documents, **when** I select "이용약관" or "개인정보처리방침" (settings), "보기" (sign-up) or "개인정보처리방침" (AI consent sheet), **then** the current document opens in the app; privacy policy v2 opens as the web page `/legal/privacy-v2/`, with the bundled v1 as offline fallback.

Screens: S1, S6, S27, S28.

##### US-24 - Contact the team

As a beta tester, I want to send a question or a bug report from the app, so that I can reach the team without leaving it.

**AC 1. Given** I select "문의·버그 신고" (also before login), **when** the form opens, **then** I enter a one-line title (at most 120 characters) and a body (at most 4,000) and select "문의 보내기". It warns against sensitive data and says messages are kept at most 90 days.

**AC 2. Given** I sent a message, **when** the server stores it, **then** "문의를 보냈어요" appears; a resend after a lost response creates no duplicate. "이메일로 문의하기" stays available.

Screens: S6, S29.

### 5.3 Story changes from v0.5

The final build changes eleven stories; none was added or removed. The UAT story set is unchanged.

| Story | Change in v0.6 |
| --- | --- |
| US-02 | Home opens without waiting for the consents lookup (AC 6); analytics stays off until the choice arrives. |
| US-05 | Menu keys use a fixed marimba-like voice with a short room reverb (AC 3). |
| US-09 | "채점에는 약 1분이 걸려요." (AC 6); full scrollable feedback, no mark popovers (AC 7); one automatic replay of a fresh result (AC 9); coaching history adds error descriptions and key, meter, tempo (AC 11). |
| US-11 | "다음 구간" also during a sounding segment, the scale and the final playback (AC 4); tutorial mentions finger writing (AC 7). |
| US-12 | "손가락으로 쓰기" committed (AC 6). |
| US-14 | Silent note entry while the melody plays (AC 2); Daily reveal confirmation (AC 6). |
| US-15 | Daily reveal confirmation (AC 7). |
| US-18 | Menu voice independent of the instrument (AC 1); attribution without YouTube channels or Naver blog (AC 3). |
| US-19 | "정답 보기" asks once per Daily item (AC 2). |
| US-22 | "여기서 마치기" asks for confirmation (AC 4). |
| US-23 | Re-consent sheet appears once the background lookup answers (AC 2); AI consent sheet opens privacy v2 (AC 5). |

### 5.4 Earlier story changes

The v0.4 → v0.5 changes (consents, level test, Practice discard, fixed mini-game stages, US-03 removed, US-22 to US-24 added) and v0.3 → v0.4 changes (Daily Training, staircase, Echo Dragon, rating-based Exam) are summarised in section 1. The full tables are in the v0.5 version of this page (wiki page history, 2026-12-04).

## 6. Non-functional requirements

Most requirements are met. Open: daily AI limits (NFR-04), the advisory sentence (NFR-10), AI accuracy (NFR-11) and turnaround on the deployed server (NFR-03).

| ID | Area | Requirement | Current evidence |
| --- | --- | --- | --- |
| NFR-01 | Platform | iPadOS 17.0+, iPad only. Pencil by default; finger input only with "손가락으로 쓰기" on, so a resting palm leaves no marks. Portrait and landscape on 11-inch and 12.9/13-inch iPads. | Deployment target 17.0; simulator checks in PR #27. |
| NFR-02 | Exam fidelity | Playback follows the server's US-11 plan; count-in and melody share one gapless timeline; Exam playback cannot be paused or rewound. | Playback plan v4 stored with each attempt. |
| NFR-03 | AI turnaround | A job finishes or fails within 240 s; target: typical result within 120 s. | Iteration 2: 47, 60 and 115 s. Exploratory: mean 56.7 s over 9 repeated medium-reasoning runs on 3 development excerpts (not production latency). Not measured on the deployed server. |
| NFR-04 | AI cost control | No automatic paid retries; at most 3 jobs per attempt; **one** image-aware request per job for recognition, score, errors and coaching (`ai-melodic-v4`, prompt `exam-single-v4-teacher-1`, default GPT-6.1 Sol via OpenRouter, reasoning medium). No request without AI consent. `AI_GRADING_ENABLED=false` pauses grading. Only Exam calls the AI. **Daily per-user and server-wide limits are specified but not enforced.** | `backend/config/settings.py`; PR #31. Iteration 2: USD 0.057-0.095 per grading; current cost not measured. |
| NFR-05 | Submission reliability | All write requests are idempotent. Answers are stored before success; grading survives app closure and server restarts; a rating is applied once per Exam; offline discards are queued. A transient TLS failure is retried once on a fresh session (GET/HEAD or idempotent requests); certificate errors are not. | Idempotency keys, worker leases, `pending-discards.json`; `ExamAPI.swift`, `NetworkDiagnostics.swift`. |
| NFR-06 | Data integrity | Content files are verified by size and SHA-256. Published question versions never change; attempts keep their own snapshot, including the rating difficulty. | Asset checks in app and server; content manifest. |
| NFR-07 | Security and privacy | AI key only on the server; tokens in the Keychain; no passwords on the device; other users' attempts return 404; release builds use only the team server over HTTPS; per-IP rate limits on account and contact endpoints. Manifests hold no account data; survey answers and contact messages never reach the AI. Age 14+ confirmed without a birth date; versioned consents for terms, privacy and AI sharing (re-checked by the worker). Public policies at `/legal/terms/` and `/legal/privacy-v2/`. | API contract v0.17.0; `backend/policies/service-information.json`; `docs/SERVER-FEEDBACK-2026-12-02.md`; `docs/BETA-READINESS.md`; `PrivacyInfo.xcprivacy`. |
| NFR-08 | Password policy | At least 8 characters with a letter and a digit; the app shows the server's rules. | PR #12. |
| NFR-09 | Size limits | Answer PNG 2660 × 1692 px, ≤ 10 MiB; MXL ≤ 1 MiB compressed, 4 MiB uncompressed; each content file ≤ 8 MiB. | Server and client validation. |
| NFR-10 | Honesty of results | AI scores labelled advisory; demo results labelled and never replace failed grading; difficulty and rating shown as relative estimates; uncertain observations drawn as measure outlines. | **Gap (open):** the advisory sentence ("AI가 제공하는 학습 참고용 평가입니다…") was dropped in PR #22 and not restored. |
| NFR-11 | AI accuracy | **No accuracy is claimed.** The formal evaluation (Testing Documentation 4.1) was never run. | Exploratory runs only, e.g. 6 model configurations on 3 handwritten excerpts (30 calls, 2026-10); see Testing Documentation 4. |
| NFR-12 | Offline use | Memory run and Echo Dragon stages work offline; Practice, Exam, Daily Training and Rhythm puzzle need the server; unsent work is kept and resent. | US-14, US-17, US-20, US-21. |
| NFR-13 | Licensing | Every third-party asset ships with its licence or credit, viewable in the app. | GeneralUser GS, FreePats YDP Grand Piano, The Trained Ear (CC BY-SA 4.0), GTTM excerpts (CC BY-NC-SA 4.0), Leland (OFL 1.1), composer portraits; `content-attribution-v1.txt` (no YouTube or Naver names; no published question asset changed). |
| NFR-14 | Install size and content | Installed builds download versioned, hash-verified content into a 100 MiB cache, separate from handwriting, answers and pending saves; the full bank is not bundled. Installed: the Minigames course (`drill-stage-sets-4`: 40 Memory run excerpts, 50 Rhythm rounds, 106 tiles; about 1.06 MiB in 34 files) and a small dev/test sample pack. | API v0.14.0, v0.16.0; `installed-minigames-v2.json`; slim bundle test in CI; `scripts/check_beta_release.py` checks the installed pack, sound fonts and `GoogleService-Info.plist`. |
| NFR-15 | Exam fairness | Exam questions never appear in Practice or twice for a learner; one rated Exam at a time, the next only after viewing the result; one level test per account. | Frozen pools; server checks on attempt creation; `ExamRatingState.level_test`. |
| NFR-16 | Optional analytics | Firebase Analytics, Crashlytics and Performance run only with the account's optional consent (off until the consents lookup answers). No account ID; no pre-consent events. Server-side mini-game records and Exam statistics follow the same consent; withdrawal deletes them. | PR #32, PR #34; API v0.17.0; `docs/TELEMETRY.md`; `PrivacyInfo.xcprivacy`. |
| NFR-17 | Responsiveness at start | Home opens as soon as the account is ready; the consents lookup (up to about 50 s on a slow network) and the Practice list (1,550 questions, up to 8 requests of 200) load afterwards. | PR #34: list reading on a Mac fell from about 6.7 s to 35 ms for 31 pages; commit `e4089dce`. **Not measured on a real iPad or the deployed server.** |
| NFR-18 | Beta data retention | Beta data kept until deletion or 90 days after the beta, whichever is first; recovery backups ≤ 30 days; contact messages ≤ 90 days; staff accounts exempt. | `backend/policies/`; `docs/BETA-READINESS.md`. Automatic expiry not yet exercised (due 90 days after the beta). |

## 7. User interface requirements

### 7.1 Screen flow and failure handling

The flow matches the final build (`b5fe7ccd`, TestFlight 0.1.0 (2)). The v0.3 captures below are for reference only; current captures are in `docs/screenshots/` and the designs in the team's Figma wireframe file.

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

Solid arrows are user inputs; dotted arrows are automatic branches and failure handling (details in 7.2).

v0.3 captures (for reference only):

![solfège UI flow with inputs and failure handling, v0.3](images/ui-flow-v0.3.png)

### 7.2 Screen behavior

Each screen's inputs, results and failures are below; exact texts are in the referenced stories. "Changed" marks screens that differ from v0.5. S2, S17, S18 and S21 are no longer reachable.

| Screen | Allowed input | Result | Not allowed / failure |
| --- | --- | --- | --- |
| S1 Sign up (changed) | Fields, consent items (titles only), "전체 동의", "보기", "회원가입", "로그인" link, settings icon ("설정"). | Fields open one at a time; success opens S3. | US-01: disabled until valid; consent reload; taken username; passwords cleared on failure; rate limit. |
| S2b Log in (changed) | Username, password, "로그인 상태 유지", "로그인", "회원가입", settings icon ("설정"). | Opens S3 at once; S28 if the lookup finds a missing consent. | Wrong credentials, rate limit (US-02); "로그인 취소" while checking. |
| S3 Home (changed) | Four mode keys; "연습 기록", settings, "내 프로필". | Opens S24, S20, S7, S15 (or S27/S26/S19), S4, S6, S5; fixed menu voice. | Offline: online modes disabled (US-05 AC 4). |
| S4 History | Month buttons, "기록 종류", a record, "기록 더 보기". | Read-only result or pending self-grading. | Unsubmitted and unviewed attempts hidden; empty state. |
| S5 Profile | Back. | Rating, latest change, week's summary. | - |
| S6 Settings | Instrument, menu sounds, progress reset, "선택 정보 수집", documents, contact, logout, deletion. | Applies; documents in app; S29. | Destructive actions confirmed; no server address in release builds. |
| S7 Practice entry | "난이도 선택", "클래식", "홈". | S7a or S13. | No resume row. |
| S7a Level grid | Level 1-9; back. | S8 for that level. | - |
| S8 Question list | "박자", "조성", "정렬", completed toggle, a row, pull to refresh, back. | S9. | Offline, loading, no match, all completed (US-06). |
| S9 Question intro | "시작하기"; back. | Creates an attempt; S10. | Changed question version: reload and one retry. |
| S10 Ready | "청음 시작". | Playback; S11. | Canvas locked. Failed check: "악보 준비 재시도". |
| S11 Writing (changed) | Strokes, tools incl. "손가락으로 쓰기", "다음 구간" (also while sounding), "답안 제출", "시험 모드 안내", back; Practice: pause, progress cells; Exam: "이어서 재생". | Autosave; S12; first-visit tutorial; back discards (Practice) or keeps (Exam). | Pencil or palm contact on footer buttons absorbed; save failure locks editing; Exam: no pause. |
| S12 Confirm submit | "답안 제출", "계속 작성하기". | Freezes and sends; S14 or S19. | No edits after confirming. Network loss: "제출 복구". |
| S13 Composers | Composer; credits. | S8 ("클래식 · <composer>"). | Load failure: "다시 불러오기". |
| S14 Self-grading | Measure taps (play or mark), "전체 다시듣기", "채점 완료", back. | Saves; returns to S7, S13, S24 or S4. | Back before completion discards; read-only when completed; conflict choice (US-08 AC 5). |
| S15 Choosing questions | None. | S15a, or the open or unviewed Exam. | Failure returns to S3; grading paused message. |
| S15a Exam selection | Three cards; "다시 추천받기"; "홈". | Reserves the question; S16. | Empty card disabled; changed offer asks to re-recommend. |
| S16 Exam intro | "시작하기"; back. | As S9; title "Exam". | Question fixed. |
| S19 Exam result (changed) | Measure taps, "전체 다시듣기"/"정지", feedback scroll, "평가 남기기", "채점 다시 시도", "다음 시험 고르기" (or "레벨 테스트로 돌아가기"), "홈". | Fresh result autoplays once; marks, score, rating change, full feedback (US-09 AC 6-9). | Next Exam blocked while grading; no mark popovers; retry on failure; pause message. |
| S20 Minigames staircase (changed) | 30 keys; "홈". | Prepares S25, S22 or S23; clear toast; fixed menu voice. | Offline: Rhythm puzzle keys shake. |
| S22 Memory run stage (changed) | Keys (silent while the melody sounds), measure tap, edit and replay buttons, "제출", "정답 보기", "다음", "?", ✕. | Next question; stage result or "다음 항목". | Count-in wait; first note enforced; reveal confirmed once per stage or Daily item (US-14). |
| S23 Rhythm puzzle stage (changed) | Piece tap/drag/remove, "되돌리기", "타이 연결", replay buttons, "제출", "정답 보기", "다음", "?", ✕. | Feedback; next question; stage result. | "제출" disabled until heard; blanks shown; reveal confirmed once per stage or Daily item (US-15). |
| S24 Daily Training | "시작하기"/"이어서 하기", a row, back. | S22 set, S23 set or S9; streak. | Offline rows disabled; "다시 시도"; all done: no button. |
| S25 Echo Dragon stage | "시작", "드래곤 다시 듣기", two keys, "한 음 취소", "제출", "다음", "?", ✕. | Reply played; dragon reacts; next or result. | Hearts (US-20 AC 4); wrong first note message; ✕ confirms. |
| S26 Level test (changed) | Start, skip, next, "여기서 마치기", result buttons, "시험 시작하기", "홈". | Next stage (S16), result (S19), "나의 첫 레이팅", S15. | Skip and early stop confirmed; next stage only at 80+. |
| S27 AI consent sheet (changed) | "개인정보처리방침" (v2 page), "동의하고 시작하기", "돌아가기". | Records consent; continues. | No Exam, submission or retry without consent. |
| S28 Re-consent sheet | Items, "보기", "전체 동의", "동의하고 계속하기", "로그아웃". | Saves; S3. | Required items unchecked: service unavailable. |
| S29 Contact form | "제목", "내용", "문의 보내기", "이메일로 문의하기", "닫기". | "문의를 보냈어요" after storage. | Over-length title or body refused. |

## 8. Status of v0.1 open decisions

Nine of the twelve v0.1 decisions are resolved, two are closed and one (O-05) is partly resolved.

| ID | v0.1 open decision | Status in v0.6 (final) |
| --- | --- | --- |
| O-01 | Notation input UI | **Resolved:** Apple Pencil handwriting; optional finger writing. |
| O-02 | Grading rules | **Resolved:** AI in Exam (one image-aware request per job), self-grading in Practice, exact grading in mini-games; unreadable notes count wrong. Accuracy not measured (NFR-11). |
| O-03 | Question parameters | **Resolved:** 8 bars, treble clef, 16 meters, up to six sharps or flats. 1,937 questions (Practice 1,550, Exam 387) mapped to Level 1-9 by a versioned difficulty score, fitted to development cohorts, not yet calibrated with learners. |
| O-04 | Past-exam acquisition | **Closed:** dropped. |
| O-05 | Content review workflow | **Partly resolved:** automatic checks and immutable versions; no formal human review. |
| O-06 | AI provider, output, failures | **Resolved:** OpenRouter (default GPT-6.1 Sol, reasoning medium), fixed JSON schema, explicit retry only. |
| O-07 | Exam timer and device | **Resolved:** per-pause timer, no overall limit, no auto-submit, iPad only. |
| O-08 | Interruption | **Resolved:** attempt, drawing and position restored; Exam needs "이어서 재생". |
| O-09 | Account policies | **Resolved:** username and password, no recovery, in-app deletion, age 14+ and versioned consents. |
| O-10 | Goal onboarding | **Closed in v0.5:** goal removed; the level test sets the starting point. |
| O-11 | History | **Resolved:** records and profile from the server; Minigames progress and streak on the device. |
| O-12 | Technical stack | **Resolved:** see the Design Documentation. |

## 9. References

- [Design Documentation](Design-Document), [Testing Documentation](Testing-Documentation)
- API contract v0.17.0: [`docs/solfege-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/API-CONTRACT.md)
- Onboarding: [`docs/ONBOARDING.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/ONBOARDING.md)
- Practice and Exam: [`docs/PRACTICE-EXAM.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/PRACTICE-EXAM.md), [`docs/PRACTICE-LEVELS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/PRACTICE-LEVELS.md), [`docs/EXAM-RATING-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/EXAM-RATING-V1.txt)
- Mini-games: [`docs/MELODY-RUN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/MELODY-RUN.md), [`docs/RHYTHM-PUZZLE.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/RHYTHM-PUZZLE.md), [`docs/ECHO-DRAGON.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/ECHO-DRAGON.md)
- Content delivery: [`docs/CONTENT-DELIVERY.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/CONTENT-DELIVERY.md)
- Level test: [`docs/LEVEL-TEST-V1.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/LEVEL-TEST-V1.txt)
- Minigames stages and tutorials: [`docs/DRILL-STAGE-SETS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/DRILL-STAGE-SETS.md), [`docs/TUTORIAL-OVERLAYS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/TUTORIAL-OVERLAYS.md)
- Beta preparation: [`docs/BETA-READINESS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/BETA-READINESS.md), [`docs/BETA-FEEDBACK-2026-12-02.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/BETA-FEEDBACK-2026-12-02.md), [`docs/SERVER-FEEDBACK-2026-12-02.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/SERVER-FEEDBACK-2026-12-02.md)
- Telemetry: [`docs/TELEMETRY.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/TELEMETRY.md), [`docs/TELEMETRY-DESIGN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/TELEMETRY-DESIGN.md)
- Second UAT session: `UAT_Analysis_Report_Cycle2_Team13.pdf` (team files)
- [EarMaster](https://www.earmaster.com/) and [Complete Ear Trainer](https://completeeartrainer.com/) official websites
