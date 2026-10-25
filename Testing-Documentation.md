# SORI - Testing Documentation

Version 0.1 | 26 October 2026 | Iteration 2

## 1. Document revision history

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 2026-10-26 | First version. Records the tests that exist in the repository at `main` commit `5899806`, how they are run, and the results recorded in the repository during Iteration 2. Adds the Iteration 3 plan, including the first coverage targets. |

This document is based only on what is recorded in the repository: the test code, the CI configuration (`.github/workflows/ci.yml`) and the verification log (`docs/VALIDATION.md`). Coverage was **not measured** in Iteration 2; section 3.3 explains this and section 3.4 gives the plan for Iteration 3. The system under test is described in the [Design Documentation](Design-Document).

## 2. Test responsibility and schedule (Iteration 2)

### 2.1 Who

The table lists who wrote the existing tests, according to the Git history. In Iteration 2 the team did not assign test owners separately; the author of a piece of code also wrote its tests.

| Area | Test code | Written by |
| --- | --- | --- |
| Backend API, grading pipeline | `backend/sori/tests.py` | Jeonghyeon Cho |
| Backend health endpoint | `backend/api/tests.py` | Seungjae Hong |
| Content, playback, engraving, audio, grading contract, handwriting tool | `scripts/test_*.py` | Jeonghyeon Cho |
| Client Model layer (`SORICore`) | `frontend/Tests/SORICoreTests/` | Seungjae Hong (`ContractTests`, `HTTPContractTests`), Jeonghyeon Cho (`PlaybackTimingTests`, `ThreeQuestionTests`, `ComparisonTests`) |
| iPad app (services and screens, on the simulator) | `frontend/Tests/IPadAppTests/IntegrationTests.swift` | Jeonghyeon Cho, Seungjae Hong |

Policy for new code from Iteration 3: the author of a feature writes its tests and submits them in the same pull request.

### 2.2 When

Configured in `.github/workflows/ci.yml`:

| Trigger | What runs |
| --- | --- |
| Every push and every pull request | **Backend job** (Ubuntu, Python 3.14, PostgreSQL 17 service): `manage.py check`, `migrate`, `makemigrations --check`, 5 script suites (`test_content`, `test_engraving`, `test_grading_contract`, `test_playback`, `test_audio_assets`), Django tests (`manage.py test api sori`). **Frontend job** (macOS): download of the pinned sound bank, `swift test` (SORICore), two native audio checks, simulator build, 4 selected app tests on an iPad simulator. |
| Every push (not pull requests) | Unsigned device build and IPA packaging. |
| Manually, by a developer | Live checks that call the real AI service (`scripts/verify-live.py --with-ai`, `scripts/evaluate_handwriting.py --run`). They cost money and are never run automatically. |

Not run in CI: `scripts/test_handwriting_evaluation.py` (4 tests) and 5 of the 9 app tests.

Merge rule in Iteration 2: none was enforced. Branch protection that requires the CI jobs before merging is planned for Iteration 3 (section 7).

## 3. Unit and integration testing (from Iteration 2)

### 3.1 Frameworks and test doubles

| Component | Framework | How dependencies are isolated |
| --- | --- | --- |
| Backend (Django) | Django `TestCase` with the DRF test client | Real PostgreSQL. The AI call is replaced with `unittest.mock.patch("sori.grading.subprocess.run")`, which returns fixed provider JSON, an error or a timeout. |
| Content and asset scripts | Python `unittest` | Read the committed asset files only. |
| Client Model (`SORICore`) | XCTest through Swift Package Manager | Fixtures from `docs/sori-api/` and the app resources; a `URLProtocol` stub for HTTP contract tests. |
| iPad app | XCTest app-hosted tests on the iOS Simulator | `DemoExamAPI` (local mock backend) instead of the server. |

No coverage tool is configured in the repository.

### 3.2 Commands

These are the commands in `.github/workflows/ci.yml`. The backend needs the environment variables defined there (`DJANGO_SECRET_KEY`, `POSTGRES_*`) and a running PostgreSQL 17.

```bash
cd backend
python manage.py check
python manage.py migrate --noinput
python manage.py makemigrations --check --dry-run
python ../scripts/test_content.py
python ../scripts/test_engraving.py
python ../scripts/test_grading_contract.py
python ../scripts/test_playback.py
python ../scripts/test_audio_assets.py
python manage.py test api sori --noinput
```

```bash
python3 scripts/fetch_soundfont.py
swift test --package-path frontend
```

The app tests are run with `xcodebuild ... test` on an iPad simulator; the exact command and the 4 selected tests are in the "Test comparison, voice settings and submission recovery on iPad simulator" step of `ci.yml`.

### 3.3 Results - Iteration 2

#### Tests in the repository (commit `5899806`)

| Suite | Tests | What they check | In CI |
| --- | ---: | --- | --- |
| `backend/sori/tests.py` | 12 | Question assets and owner visibility, idempotent create/upload/submit, image validation, question versioning, grading retry, worker result handling, stored notation rubric, reference image access, playback plans | yes |
| `backend/api/tests.py` | 2 | Health endpoint | yes |
| `scripts/test_content.py` | 5 | Registered MXL against the original XML, hashes, measure lengths | yes |
| `scripts/test_playback.py` | 5 | Playback schedule and tempo policy | yes |
| `scripts/test_engraving.py` | 3 | Reference images and manifest hashes | yes |
| `scripts/test_grading_contract.py` | 4 | Validation of AI result JSON | yes |
| `scripts/test_audio_assets.py` | 2 | Sound assets | yes |
| `scripts/test_handwriting_evaluation.py` | 4 | Offline preparation for the handwriting evaluation tool | no |
| `SORICoreTests` (5 files) | 37 | API contract decoding, MusicXML parsing, playback timing, the three questions, answer comparison crops, HTTP behavior | yes |
| `IPadAppTests/IntegrationTests.swift` | 9 | Demo backend, local journal, PNG export, piano playback, full prepare → submit → restore flow, reference images, voice selection | 4 of 9 |
| **Total** | **83** | | 74 in CI |

#### Results recorded in the repository

From `docs/VALIDATION.md` (Iteration 2, written during development):

| Record | Result as written |
| --- | --- |
| Django tests on PostgreSQL (developer's machine, after the playback-schedule change) | 10 tests, OK (the suite has grown to 14 since then) |
| First GitHub Actions frontend run | 32 of 33 XCTests passed. `testBadTripletDurationIsRejected` failed because the test itself replaced a duration that does not exist; the test was corrected (commit `95220e5`). |
| Later GitHub Actions runs | CI found a compile error in `ScoreView.swift`; after the fix (`c3e5b7b`) the frontend checks were reported as passing. CI also found a Core Audio file error in the audio check and an engraving hash mismatch caused by CRLF line endings; fixes were committed (the latter in `02cf2c6`), and the log notes that their follow-up CI results still had to be checked. |
| Local script checks | Content 5, timing 5, audio 1 and handwriting-tool 4 checks passed; later 22 local checks passed for the v0.6.0 changes. |
| Live AI checks | One empty answer graded end to end (completed, 0 points, Korean feedback). Three real handwriting excerpts graded once: 1 completed, 1 needs_review, 1 completed with a misread beam. This is not an accuracy measurement. |

The repository does not record the CI outcome for the final Iteration 2 commit `5899806`; it can be checked in the repository's GitHub Actions page.

Known problem visible in the code: `test_padding_retains_all_original_visible_pixels` in `scripts/test_handwriting_evaluation.py` reads images from `../evaluation/runs/pdf-excerpts/`, a folder outside the repository. It cannot pass in a fresh clone, which is why this suite is not in CI.

#### Coverage

**Not measured in Iteration 2.** The team did not configure a coverage tool and set no coverage targets. There are therefore no coverage numbers to report for this iteration.

### 3.4 Plan for Iteration 3

**Tools.**
- coverage.py for the backend Django tests.
- `swift test --enable-code-coverage` for SORICore.
- Both run in the existing CI jobs, and the summary is printed in the job log.

**Coverage targets for Iteration 3 (line coverage).**

| Component | Target | Reason |
| --- | ---: | --- |
| Backend (`sori`, `api`; excluding migrations and test files) | 70 % | Business logic and validation live here; a first, achievable floor. |
| Client Model (`SORICore`) | 70 % | Pure parsing, timing and contract code that is straightforward to test. |
| iPad app services and screens | no target; measure and report | UI and audio code are harder to test; we first want a baseline. |

**Excluded from coverage.**
- Migrations and test files.
- `config/wsgi.py` and `config/asgi.py`.
- `sori/provider.py`: the network call to the AI service, which is replaced in tests.

## 4. AI module testing (from Iteration 3)

To be completed in Iteration 3.

## 5. Acceptance testing (plan in Iteration 3, results in Iteration 4)

To be completed in Iteration 3 (plan) and Iteration 4 (results).

## 6. Alpha and beta testing (Iteration 5)

To be completed in Iteration 5.

## 7. Action items for Iteration 3

| Item | Reason |
| --- | --- |
| Add coverage measurement to CI and report the numbers against the targets in 3.4 | No coverage was measured in Iteration 2. |
| Enable branch protection so that both CI jobs must pass before merging into `main` | No merge rule was enforced in Iteration 2. |
| Make `test_handwriting_evaluation.py` skip the pixel test when its input folder is missing | It cannot pass in a fresh clone. |
| Record the CI result (link or screenshot) of the final Iteration 3 commit in this document | The Iteration 2 result is not recorded in the repository. |
