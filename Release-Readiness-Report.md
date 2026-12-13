# solfège - Release Readiness Report

Version 1.0 | 13 December 2026 | Final beta build

> **Data sources.** Server-side numbers come from `manage.py learning_report --since 2026-12-07 --until 2026-12-14 --min-users 1`, run on the team server on 2026-12-13. Firebase (Analytics, Crashlytics, Performance) data was not exported for this report and is marked "not measured".

## 1. Executive summary and release decision

**Decision: Conditional Go** for a continued closed beta on TestFlight. **No-Go** for a public App Store release until the conditions in 1.3 are met.

The core learning flows work and are well covered by automated tests, and every known release blocker from the alpha is fixed. But the beta produced too little use to test the plan's thresholds (8 attempts from at most 3 learners on 2 days), and the planned AI quality evaluation was never run, so neither stability in the field nor AI grading accuracy is established.

### 1.1 Evaluated build

| Item | Value |
| --- | --- |
| Build | TestFlight **0.1.0 (2)** (bundle `org.snuhcs.team13.ipadapp`), archived 2026-12-06 |
| Commit | `main` **`b5fe7ccd944efc4d5da41b8b9d76bb2b3dcf1b64`** (merge of [PR #36](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/36)); after the archive only `scripts/check_beta_release.py` changed |
| CI on that commit | passed, [run 47648929095](https://github.com/snuhcs-course/swpp-2026-project-team-13/actions/runs/47648929095) |
| Server | `https://team13.swpp-2026-a.snu.ac.kr/api/v1/`, migrations up to `0015`, API contract v0.17.0 |
| AI grading | `ai-melodic-v4`, prompt `exam-single-v4-teacher-1`, `openai/gpt-6.1-sol` (reasoning `medium`) via OpenRouter |
| Beta period | 2026-12-07 00:00 to 2026-12-13 23:59 KST |
| Testers | at most **3** non-staff accounts were active (in-class / external split not recorded). Team accounts were **not** excluded, because `LEARNING_REPORT_TEAM_USERS` was not set on the server; only staff and admin accounts were removed. |

### 1.2 Key findings

- **Functionality and regression:** all automated tests pass on the evaluated commit: backend 390 tests (92.02 % line coverage), `SolfegeCore` 262 tests (88.09 %), iPad app 215 tests (59.93 %), measured 2026-12-10 ([Testing 3.5](Testing-Documentation)).
- **Acceptance:** UAT acceptance rose from 76 % (cycle 1, 56/74 steps) to 96.7 % (cycle 2, 58/60 steps) ([Testing 5](Testing-Documentation)). Three cycle-2 findings are still open (section 5.1).
- **Alpha defects:** the high-severity audio lifecycle defect (playback stopping or failing after repeated use) was fixed and verified with 50 repetitions on the real audio path; the CI failures found at the beta integration were fixed before build 2 (section 5).
- **Beta usage:** 8 attempts (2 Exam, 6 Practice) and 9 minigame plays on 2026-12-09 and 12-10 only; every started attempt was submitted. The sample is too small for any planned threshold (section 2).
- **AI quality:** the formal evaluation set (34 cases, thresholds M1-M11) was never committed or run; the weekly human review during the beta was not recorded. In the beta, 2 of 2 grading jobs completed (median processing 59.5 s); no feedback rating was submitted (section 3).

### 1.3 Conditions for a public release

1. Beta stability within the plan: ANR rate < 1 % and every crash classified, with no data-loss incident (section 2).
2. The AI evaluation set run on the final grading settings and meeting the predefined thresholds (section 3).
3. The advisory label on AI scores added (NFR-10) and per-account daily AI limits enforced (NFR-04).
4. The three open UAT findings closed, and branch protection with required checks on `main`.

## 2. Quantitative telemetry analysis

**Status: the beta was too small to test any planned threshold.** The table lists every metric of the Beta Testing Plan ([Testing 6.2](Testing-Documentation)) with its definition, source and threshold. Team accounts are excluded; definitions are in `docs/TELEMETRY-DESIGN.md` 3.

| Area | Metric (definition) | Source | Threshold | Measured | Met? |
| --- | --- | --- | --- | --- | --- |
| Usage | Active learners; active days; attempts | server | - | ≤ 3 learners; 2 active days (12-09, 12-10); 8 attempts, 9 minigame plays | - |
| Stability | ANR rate: users with an `app_hang` (main thread blocked ≥ 2 s) ÷ active users, per day | Firebase | **< 1 %** | not measured | unknown |
| Stability | Crashes as "N / M user-days", each classified by cause | Crashlytics | every crash classified | not measured | unknown |
| Exam workflow | submitted ÷ started Exam attempts | server | - | 2 / 2 (3 created, 1 never started; 1 learner) | - |
| Practice workflow | self-grading completed ÷ Practice submitted | server | - | 4 / 4 (submitted ÷ started 4 / 4; 0 abandoned) | - |
| Level test, rating | mean (actual − expected score) and MAE by band | server `ExamRatingChange` | - | 2 Exams, both scored 100 above expectation: residual +20.4 (band 17-18) and +44.2 (band 28-29) | - |
| Minigames | clears ÷ plays per game and level | server `RhythmPlay`, `MinigamePlay` | level order not inverted | Memory run 2 / 4, Rhythm puzzle 1 / 5 (1 play per item) | not testable |
| Daily Training | days with a completed set ÷ days opened | Firebase | - | not measured | - |
| Retention | D1, D7 return rate | Firebase | - | not measured (D7 not observable in a 7-day beta) | - |
| Performance | grading processing time (server); `question_prepare` trace | server; Firebase Performance | grading typical ≤ 120 s, hard limit 240 s (NFR-03) | processing p50 59.5 s, p90 84.9 s; queue p50 0.8 s (2 jobs); client traces not measured | met for 2 jobs |
| Content | mean score by level vs. `difficulty_score`; questions failed on the same measure by ≥ 60 % or abandoned by ≥ 30 % | `learning_report` | flagged questions reviewed | 8 questions used, all flagged `n_small`; abandonment 0 % | not testable |
| AI operations | completed / failed jobs by `prompt_version` | server | ≥ 30 % failures in 30 min triggers an alert | 2 completed, 0 failed (`exam-single-v4-coach-b3-1`, mean 11,663 tokens, $0.048 per job) | met |

**Alerts and stop rules** (planned): no lost answer or drawing, no grading outage of 15 minutes or more, no start-up crash. Incidents during the beta: none recorded on the server (no failed grading job); alert history and Firebase were not reviewed for this report.

**Interpretation.** Recruitment, not the app, limited the beta: activity stopped after 12-10, so the planned measurements could not be made. The few data points show no failure (every attempt submitted, every grading job completed in under 90 s), and Exam scores far above the rating's expectation suggest that the starting rating under-places some learners, which needs more data to confirm.

**Limitations.** At most 3 learners and 8 attempts cannot support any rate; D7 retention cannot be observed; team accounts were not excluded, so some or all activity may be the team's own; analytics and crash reports cover only accounts that accepted the optional consent, so stability numbers are a lower bound of what was seen; the alpha telemetry exit check (each core event arriving once in DebugView) was not recorded, so missing events cannot be excluded.

## 3. App-specific AI quality evaluation

**Status: AI grading is not shown to be reliable enough for a public release.** No predefined criterion has a measured result.

### 3.1 Planned measures versus results

| Planned measure ([Testing 4.1](Testing-Documentation)) | Criterion | Result |
| --- | --- | --- |
| M1 schema validity, M2 Korean feedback | 100 % | Not run (controlled set never committed). Pipeline contract tests with mocked responses pass. |
| M3 correct answers scored ≥ 90 with no error | ≥ 85 % | Not run |
| M4/M5 measure-level error recall and precision | ≥ 70 % | Not run |
| M6 error type, M7 score ordering, M8 notation-only | ≥ 80 %, ≥ 90 %, ≥ 75 % | Not run |
| M9 unreadable answers, M10 prompt injection | 100 % | Not run |
| M11 overall case pass rate | ≥ 80 % | Not run |
| Weekly human review (`grading_review`: share within ±10 points, MAE, Jaccard of error measures) | not worse than previous version | Not recorded |
| Beta feedback rating (1-5 stars per graded Exam, `AIFeedbackRating`) | - | 0 ratings submitted |

### 3.2 Beta-use evidence (not a controlled evaluation)

- Graded Exam jobs: 2 completed, 0 failed; processing p50 59.5 s, p90 84.9 s; both answers scored 100 (pitch and rhythm 100 %), with no recognition-uncertain marks.
- No incorrect answer was graded in the beta, so error detection, the main risk, was not exercised. No failure mode was observed, and no learner rated the feedback.
- **Unplanned finding:** the beta jobs ran with prompt version `exam-single-v4-coach-b3-1`, while the evaluated commit defines `exam-single-v4-teacher-1`. The deployed server folder is not a Git checkout, so the server's code version could not be confirmed; the server should be redeployed from `b5fe7ccd` and the prompt version checked before further testing.
- Safeguards in the build: one request per job with no automatic paid retry; every job stores prompt text, model and raw response for review; a kill switch (`AI_GRADING_ENABLED`) and grading-failure alerts; AI is used only after the separate AI sharing consent; Practice never depends on AI (self-grading).

**User impact.** A wrong AI score changes the learner's Exam rating and the next recommendation. Until accuracy is measured, the rating should be presented as an estimate, and the missing advisory sentence (NFR-10) is a release condition.

## 4. Defects, regression evidence and test readiness

**No known release blocker remains for the closed beta.** Open items are medium usability findings and missing release safeguards.

### 4.1 Alpha and beta defects

| Defect | Source | Severity | Status | Evidence |
| --- | --- | --- | --- | --- |
| Playback stopping or failing after repeated use (audio lifecycle) | alpha | High | Fixed | [PR #28](https://github.com/snuhcs-course/swpp-2026-project-team-13/pull/28); 50 repetitions on the real audio path; 12 ms fade before pause (physical-iPad listening check not recorded) |
| Beta integration broke `main` CI: backend monitoring test without AI consent, iPad paused-segment timing, simulator audio-server aborts | CI | High (release gate) | Fixed | `17274016`; [run 47648929095](https://github.com/snuhcs-course/swpp-2026-project-team-13/actions/runs/47648929095) |
| Build 1 not reproducible from the repository (archived from an uncommitted tree) | release | High (release gate) | Fixed | `38ecdb81`; build 2 archived from committed code |
| Sign-in held by the consents lookup (up to ~50 s on a slow network) | beta prep | Medium | Fixed | `e4089dce` |
| AI feedback cut off | UAT 2 | Medium | Fixed | full coaching text in build 2 |
| Level test loading message too brief to read | UAT 2 | Medium | **Open (deferred)** | [Testing 5.3](Testing-Documentation) |
| History button hard to find (unlabelled icon) | UAT 2 | Medium | **Open (deferred)** | [Testing 5.3](Testing-Documentation) |
| Minigames ignore the chosen instrument | UAT 2 | Medium | **Open (deferred)** | [Testing 5.3](Testing-Documentation) |
| Rhythm puzzle tutorial step 3 has no drop hint | UAT 2 | Low | Partly fixed | PR #32 |
| AI score not labelled advisory | NFR-10 | Medium | **Open** | release condition |
| Daily AI limits not enforced per account | NFR-04 | Medium | **Open** | release condition |
| Beta-reported defects | beta | - | none reported | no GitHub issue; no failed job on the server |
| Deployed prompt version differs from the evaluated commit | beta (unplanned) | Medium | **Open** | section 3.2 |

### 4.2 Regression evidence and test status

- **Unit and integration:** all pass on `b5fe7ccd`; CI runs backend, device package, full iPad and slim online jobs on every PR; a failed iPad test is rerun once and fails the job if it fails twice. Details and coverage: [Testing 3.5](Testing-Documentation).
- **Coverage gaps:** iPad Views 49.2 % (12 screens never rendered), no XCUITest target, coverage not run in CI.
- **AI module tests:** pipeline contract tests only; the model evaluation is not run ([Testing 4](Testing-Documentation)).
- **Process gap:** branch protection is not enabled; two Iteration 5 merges went in with a failing check.

## 5. Final readiness assessment and hypothetical action plan

### 5.1 Readiness by area

| Area | Readiness | Main risk |
| --- | --- | --- |
| Core functionality | Ready | Open UAT findings are usability, not function |
| Usability | Mostly ready | Loading message, history button, minigame instrument |
| Stability | **Unknown** | Too little beta use; Firebase not analysed |
| AI quality | **Not ready** | No measured accuracy; rating depends on AI scores |
| Privacy and security | Mostly ready | Consents, Keychain tokens, server-side AI key, data retention policy; automatic expiry of beta data not yet automated |
| Deployment | Ready for beta, with a gap | Server code version not traceable (no Git checkout; prompt version differs); manual deployment; no branch protection |

### 5.2 Action plan toward a public release (not implemented)

| Priority | Action | Why first | Verified by |
| --- | --- | --- | --- |
| P1 | Commit and run the 34-case AI evaluation on the final settings; run `grading_review` weekly | AI scores drive the rating; no accuracy evidence exists | M1-M11 thresholds met; results recorded in Testing 4.3 |
| P1 | Run a second, larger beta (target ≥ 20 external learners for 2 weeks, team accounts excluded via `LEARNING_REPORT_TEAM_USERS`) and analyse Firebase with the server report | This beta was too small to judge stability or AI quality | ANR < 1 %, every crash classified, no data loss; every Testing 6.2 metric has a value |
| P1 | Redeploy the server from a tagged commit and record the deployed version | The beta server's prompt version did not match the evaluated commit | Deployed commit shown by `git rev-parse` on the server matches the release tag |
| P1 | Add the advisory label (NFR-10) and per-account daily AI limits (NFR-04) | Honest results and cost control before strangers use AI | UI test of the result screen; server test of the limit |
| P2 | Close the three open UAT findings | Directly observed usability problems | UAT re-run of US-08, US-09, US-14 steps with all steps accepted |
| P2 | Branch protection requiring `backend` and `frontend`; coverage in CI | Prevent regressions reaching `main` | Repository settings; CI artifacts |
| P3 | Render smoke tests for the 12 unrendered screens and a few XCUITests | Views have the lowest coverage | iPad Views coverage ≥ 50 % |
| P3 | Automate beta data expiry; document deployment rollback | Privacy policy promise and recovery | Scheduled job test; rollback drill |

## 6. References

- [Testing Documentation](Testing-Documentation) (v0.5): CI layout, coverage, AI plan, UAT, alpha/beta plan.
- [Requirements & Specifications](Requirements-and-Specifications) (v0.6): user stories and NFRs.
- [Design Documentation](Design-Document) (v0.6): architecture, grading pipeline, telemetry.
- Repository `docs/TELEMETRY-DESIGN.md`, `docs/BETA-READINESS.md`, `docs/test-coverage-report.md`.
