# solfège (SWPP 2026 Team 13)

solfège is an iPad app for melodic dictation: the learner hears an 8-bar melody in the exam format and writes it with Apple Pencil (or a finger) on a blank staff. **Practice** offers 1,550 questions on nine levels with self-grading, **Exam** places the learner with a level test and grades answers with AI, **Minigames** trains memory, rhythm and intervals on a 30-stage staircase, and **Daily Training** keeps a daily streak.

The final build is `main` commit `b5fe7ccd` (2026-12-06), the same app code as **TestFlight 0.1.0 (2)**, used for the closed beta from 2026-12-07 to 2026-12-13. It connects to the team server at `https://team13.swpp-2026-a.snu.ac.kr/api/v1/`.

## Documents

| Page | Version | Contents |
| --- | --- | --- |
| [Requirements & Specifications](Requirements-and-Specifications) | 0.6 (2026-12-13) | Customers, scope, user stories, NFRs, UI requirements |
| [Design Documentation](Design-Document) | 0.6 (2026-12-13) | Architecture, data model, API, state machines, sequences, design patterns |
| [Testing Documentation](Testing-Documentation) | 0.5 (2026-12-13) | Test schedule, unit/integration results, AI evaluation, UAT, alpha/beta testing |
| [Release Readiness Report](Release-Readiness-Report) | 1.0 (2026-12-13) | Final beta build, telemetry, AI quality, defects, release decision |
| [Iteration Meeting Log](Iteration-Meeting-Log) | | Iteration kickoff and review meetings |
| [Daily Standup Meeting Log](Daily-Standup-Meeting-Log) | | Daily standups |

## Repository

- Source and README: [snuhcs-course/swpp-2026-project-team-13](https://github.com/snuhcs-course/swpp-2026-project-team-13)
- API contract: [`docs/solfege-api/API-CONTRACT.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/solfege-api/API-CONTRACT.md)
- Beta readiness and TestFlight: [`docs/BETA-READINESS.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/docs/BETA-READINESS.md)
- Server deployment: [`deploy/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-13/blob/main/deploy/README.md)
