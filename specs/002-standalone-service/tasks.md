# Tasks: the omniGate service for standalone tests

**Input**: [spec.md](./spec.md), [plan.md](./plan.md), [data-model.md](./data-model.md) and the
[ratified requirements](../../openspec/specs/omnigate-service/spec.md)

**Tests**: the change asks for them. A task is done only when its tests are in the same commit.

**Format**: `[ID] [P?] [Story?] [Tier] Description`, then the files that the task may touch and one
command that proves it. T033 and T035 need more than a command and name it. Paths and commands are
relative to omniGate-code. The commands run in the Python 3.12 environment of
`requirements-service.lock`.

## Phase 1: Setup

**Goal**: The service has its own dependencies, and a test can start a database.

- [X] T001 [O] Add the `service` extra, the command `omnigate`, the locked dependencies of the service and its tests, and the new packages — files: `pyproject.toml`, `requirements-service.txt`, `requirements-service.lock`, `.gitignore`, `tests/test_interface.py`, `src/omnigate/service/__init__.py` — verify: `python -m pytest -q tests/test_interface.py tests/test_installed.py`
- [X] T002 [O] Start a throwaway PostgreSQL server for one test run and give each test its own database — files: `tests/service/conftest.py`, `testkit/__init__.py`, `testkit/database.py`, `tests/service/test_database.py`, `tests/service/__init__.py` — verify: `python -m pytest -q tests/service/test_database.py`
- [X] T003 [O] Try the ring rules as they are, from the service's own records, against the pass conditions in decision 7, with the machine's name in the worker field and with two owners in one transaction. Write down the result — files: `src/omnigate/service/rules.py`, `tests/service/test_rules.py`, `docs/ring-rules-trial.md`, `tests/service/shared_steps.py` — verify: `python -m pytest -q tests/service/test_rules.py`

## Phase 2: Foundation

**Goal**: Everything that all three stories need. No story starts before this is done.

- [X] T004 [O] Add the records and one change at a time. Test that the database refuses a second job, open attempt, receipt, redemption and taken worker copy, and that events cannot be changed — files: `src/omnigate/service/records/`, `tests/service/test_records.py`, `src/omnigate/service/moments.py` — verify: `python -m pytest -q tests/service/test_records.py`
- [X] T005 [O] Add the recovery number, the mark and the signing key as files. Test a plain restart, a missing mark, a missing number, two changes at once and a crash between the steps — files: `src/omnigate/service/records/mark.py`, `src/omnigate/service/start.py`, `tests/service/test_mark.py` — verify: `python -m pytest -q tests/service/test_mark.py`
- [X] T006 [O] Add the proofs of the test run and the service's own signatures — files: `src/omnigate/service/identity.py`, `src/omnigate/service/canonical.py`, `testkit/issuer.py`, `tests/service/test_identity.py` — verify: `python -m pytest -q tests/service/test_identity.py`
- [X] T007 [O] Add the provisional formats, each taken from the source rules at the recorded revisions. Test that a request with an unknown version or need is refused by name — files: `src/omnigate/service/formats/`, `tests/service/test_formats.py` — verify: `python -m pytest -q tests/service/test_formats.py`
- [X] T008 [O] Add the interface to each other part. It uses no answer without a proof of this test run — files: `src/omnigate/service/ports/`, `tests/service/test_ports.py` — verify: `python -m pytest -q tests/service/test_ports.py`
- [X] T009 [O] Add a stand-in for each part, the made-up machine, two launchers, the counting observer and the test clock — files: `testkit/parts.py`, `testkit/machine.py`, `testkit/observer.py`, `testkit/world.py`, `tests/service/test_testkit.py`, `testkit/clock.py`, `testkit/steps.py` — verify: `python -m pytest -q tests/service/test_testkit.py`
- [X] T010 [O] Add the settings and the start checks: the mode, the identity of each part, a supplied key, a foreign database and a setting that would allow more — files: `src/omnigate/service/settings.py`, `src/omnigate/service/start.py`, `src/omnigate/service/app.py`, `src/omnigate/service/__main__.py`, `tests/service/test_start.py` — verify: `python -m pytest -q tests/service/test_start.py`
- [X] T011 [O] Add the four ways in, each with its own check of who is calling — files: `src/omnigate/service/api/`, `tests/service/test_api.py`, `src/omnigate/service/answers.py`, `src/omnigate/service/callers.py` — verify: `python -m pytest -q tests/service/test_api.py`

## Phase 3: User story 1, a developer takes a made-up job to a recorded result

**Goal**: A normal job gives one start, one release of input and one verified result.

- [X] T012 [US1] [O] Set the isolation level from the facts of a job, and let the Foundry owner decide a missing one — files: `src/omnigate/service/isolation.py`, `tests/service/test_isolation.py` — verify: `python -m pytest -q tests/service/test_isolation.py`
- [X] T013 [US1] [O] Add admission: the approval, a new approval for an existing job, the claim, the ring and the refusal of every kind of job that this version does not run — files: `src/omnigate/service/admission.py`, `tests/service/test_admission.py` — verify: `python -m pytest -q tests/service/test_admission.py`
- [X] T014 [US1] [O] Add current authority, the eligibility of a machine and placement, with one transaction for the attempt, the reservation and the permit — files: `src/omnigate/service/authority.py`, `src/omnigate/service/placement.py`, `tests/service/test_placement.py` — verify: `python -m pytest -q tests/service/test_placement.py`
- [X] T015 [US1] [O] Launch through the launcher that is bound to the kind of host, once — files: `src/omnigate/service/placement.py`, `src/omnigate/service/ports/pull.py`, `tests/service/test_launch.py` — verify: `python -m pytest -q tests/service/test_launch.py`
- [X] T016 [US1] [O] Check a machine's choice, take the worker copy and ask the factory for the sign-out — files: `src/omnigate/service/choice.py`, `tests/service/test_choice.py` — verify: `python -m pytest -q tests/service/test_choice.py`
- [X] T017 [US1] [O] Redeem the permit after every check, and answer a repeat — files: `src/omnigate/service/choice.py`, `tests/service/test_release.py` — verify: `python -m pytest -q tests/service/test_release.py`
- [X] T018 [US1] [O] Record the start, the end and the result, ask the responsible domain and verify. Keep the three facts about a result apart — files: `src/omnigate/service/results.py`, `tests/service/test_results.py` — verify: `python -m pytest -q tests/service/test_results.py`
- [X] T019 [US1] [O] Run one normal job through real processes, from `omnigate serve` to the recorded result — files: `tests/service/test_normal_job.py`, `testkit/__main__.py`, `testkit/outside.py` — verify: `python -m pytest -q tests/service/test_normal_job.py`

## Phase 4: User story 2, a reviewer sees that no case leads to a second start

**Goal**: Every refusal and every fault, counted from outside the service.

- [X] T020 [US2] [O] Add the rules on what closes or holds an attempt, and on what frees a place and a worker copy — files: `src/omnigate/service/closing.py`, `tests/service/test_closing.py` — verify: `python -m pytest -q tests/service/test_closing.py`
- [X] T021 [US2] [O] Add stops, the returned permit and the block on a machine that returned a job — files: `src/omnigate/service/closing.py`, `src/omnigate/service/choice.py`, `tests/service/test_stops.py`, `tests/service/test_returns.py` — verify: `python -m pytest -q tests/service/test_stops.py tests/service/test_returns.py`
- [X] T022 [US2] [O] Tell a machine at each contact whether to go on, and send a new signed copy only after the factory confirmed the sign-out — files: `src/omnigate/service/contact.py`, `tests/service/test_contact.py` — verify: `python -m pytest -q tests/service/test_contact.py`
- [X] T023 [US2] [O] Let only the right person settle a held attempt, and repeat the alert — files: `src/omnigate/service/settle.py`, `tests/service/test_settle.py` — verify: `python -m pytest -q tests/service/test_settle.py`
- [X] T024 [US2] [O] Add what an operator sees and does: freeze, take a machine out of service, put it back, allow a returned job — files: `src/omnigate/service/operate.py`, `tests/service/test_operator.py` — verify: `python -m pytest -q tests/service/test_operator.py`
- [X] T025 [US2] [O] Add the freeze after a recovery, the comparison and its end — files: `src/omnigate/service/recovery.py`, `tests/service/test_recovery.py` — verify: `python -m pytest -q tests/service/test_recovery.py`
- [X] T026 [US2] [O] Add the lost attempts and steps, each place and worker copy that they keep, and the confirmation of each unfinished job — files: `src/omnigate/service/recovery.py`, `tests/service/test_lost_records.py` — verify: `python -m pytest -q tests/service/test_lost_records.py`
- [X] T027 [US2] [O] Stop and start the service at each step of a job, before and after each stored change and each call. Count one start at most — files: `testkit/crash.py`, `tests/service/test_restarts.py`, `testkit/walk.py` — verify: `python -m pytest -q tests/service/test_restarts.py`
- [X] T028 [US2] [S] Lose, repeat and delay each answer between the service, its parts and the machine. Count one start at most — files: `tests/service/test_lost_answers.py` — verify: `python -m pytest -q tests/service/test_lost_answers.py`

## Phase 5: User story 3, a factory needs only its settings

**Goal**: The same tests pass for three made-up factories with the same code.

- [X] T029 [US3] [S] Add made-up settings for three different kinds of factory and run the tests with each — files: `testkit/settings/`, `tests/service/test_factories.py` — verify: `python -m pytest -q tests/service/test_factories.py`

## Phase 6: Proof

**Goal**: The tests can fail, cover everything and run on GitHub.

- [X] T030 [S] Add one deliberately broken version for each group of tests, each with the name of the test that must notice it. It refuses settings for real work — files: `testkit/broken/`, `tests/service/test_broken.py` — verify: `python -m pytest -q tests/service/test_broken.py`
- [X] T031 [S] List every requirement and scenario of the change with its test. Fail when one is missing, and when a required test is skipped or gives no result — files: `testkit/scenarios.json`, `testkit/coverage.py`, `tests/service/test_scenarios.py`, `testkit/plugin.py`, `tests/conftest.py` — verify: `python -m pytest -q tests/service/test_scenarios.py`
- [X] T032 [S] Write one result file for each run, with the counts of the observer and the digests of settings and steps, and map it to the shared receipt of the QA Framework — files: `testkit/run.py`, `tests/service/test_result_file.py`, `testkit/plugin.py` — verify: `python -m pytest -q tests/service/test_result_file.py`
- [X] T033 [O] Run the service tests on GitHub without a key and without a connection outside the test environment — files: `.github/workflows/standalone.yml` — verify: `python -m pytest -q tests`, and the checks `service` and `standalone` of [code 3](https://github.com/opensoft/omniGate-code/pull/3)
- [X] T034 [S] Say in the README how a developer starts the service and its tests — files: `README.md` — verify: `python -m testkit --once`
- [X] T035 [O] Have an independent reviewer compare the code with the ratified change, and correct what it finds — files: `src/`, `testkit/`, `tests/`, `docs/` — verify: `python -m pytest -q tests`, and the [record](../../openspec/changes/archive/2026-12-30-add-standalone-service/review/code-review.md) of the reviews

## How it went

- The tasks were not committed one by one. Each commit of omniGate-code holds several of them with their tests.
- The `files:` lists were corrected after the build. Some modules became others than planned, and `plan.md` shows the result.
- Opus wrote the tasks marked `[S]` as well.
- The [record](../../openspec/changes/archive/2026-12-30-add-standalone-service/review/code-review.md) of T035 lists what three reviewers found and what is left.

## Land

These steps are in other repositories, so they have no files in omniGate-code.

- Done: the commit from which the first numbered release of the ring rules is cut has a [name](../../openspec/changes/archive/2026-12-30-add-standalone-service/review/ratification.md#later-decision-the-commit-for-the-first-ring-rules-release).
- Done: both pull requests have merged, and omniGate records both versions.
- Done: steps 3.3 to 3.5 of the [change](../../openspec/changes/archive/2026-12-30-add-standalone-service/tasks.md). Its tasks 4.1 and 4.2 stay open, because each waits for another repository.

## Dependencies

- Phase 1 comes first. T003 decides how the service asks the ring rules, so it comes before phase 2.
- Phase 2 blocks every story.
- Story 2 needs story 1, because each fault happens to a normal job.
- Story 3 and phase 6 need story 2.
- Inside a phase the tasks run in order, because most of them touch `app.py` and the test kit.

## From the earlier list

The ratified list had 18 tasks. Each one is still here.

| Earlier | Now |
| --- | --- |
| T001 | T003 |
| T002 | T004 |
| T003 | T005, T025 and T026 |
| T004 | T007 |
| T005 | T006, T008 and T009 |
| T006 | T010 |
| T007 | T012 and T013 |
| T008 | T014 |
| T009 | T016 |
| T010 | T015, T017 and T021 |
| T011 | T018 and T021 |
| T012 | T020, T023 and T024 |
| T013 | T027 and T028 |
| T014 | T029 |
| T015 | T030 |
| T016 | T031 |
| T017 | T033 |
| T018 | Under "Land" |

New here are the setup, the four ways in, the answer at each contact, the result file, the README
and the independent review.
