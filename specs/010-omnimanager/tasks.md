# Tasks: the first omniManager, for combination tests

**Input**: [spec.md](./spec.md), [plan.md](./plan.md), [data-model.md](./data-model.md) and the
[ratified change](../../openspec/changes/add-omnimanager/proposal.md)

**Tests**: the change asks for them. A task is done only when its tests are in the same commit.

**Format**: `[ID] [P?] [Tier] Description`, then the files that the task may touch and one command that
proves it. Paths and commands are relative to omniGate-code. The number in brackets at the end is the
task of the change that it belongs to.

## Phase 1: omniGate's side

**Goal**: The service gives a real machine everything that it needs, and refuses what the change forbids.

- [x] T001 [O] Add the combination test mode: the real clock only, one mode for one database, real work still refused — files: `src/omnigate/service/settings.py`, `start.py`, `callers.py`, `records/`, `tests/service/test_start.py` — verify: `python -m pytest -q tests/service/test_start.py` (3.2)
- [x] T002 [O] Keep the journal marks outside the database and check them at the door, before any call is carried out — files: `src/omnigate/service/journals.py`, `api/__init__.py`, `start.py`, `app.py`, `records/mark.py`, `tests/service/test_journals.py` — verify: `python -m pytest -q tests/service/test_journals.py` (3.3)
- [x] T003 [O] Let the service have the last word before a start, remember it, and let no proof of "never started" close such an attempt — files: `src/omnigate/service/contact.py`, `choice.py`, `closing.py`, `recovery.py`, `settle.py`, `tests/service/test_last_word.py` — verify: `python -m pytest -q tests/service/test_last_word.py` (3.3)
- [x] T004 [O] Send the source, the named evidence, the cause of a refused choice, the time and the public key. Accept a failed result without an output, the end of the command in a proof, a machine that is not fit and the end of the signed copy — files: `src/omnigate/service/`, `tests/service/test_reports.py`, `tests/service/test_contact.py` — verify: `python -m pytest -q tests/service/test_reports.py tests/service/test_contact.py` (3.3)
- [x] T005 [O] Give the made-up machine a journal with lines and only what a real machine gets — files: `testkit/machine.py`, `testkit/world.py` — verify: `python -m pytest -q tests/service` (3.3)
- [x] T006 [O] Add a broken version for each new group of rules — files: `testkit/broken/__init__.py` — verify: `python -m pytest -q tests/service/test_broken.py` (3.8)

## Phase 2: Formats and a machine from outside

**Goal**: A program in another language can take the place of the made-up machine.

- [x] T007 [O] Publish the format of every answer, the permit, the signed copy, the call and the set-up file. The test kit checks every answer in every test — files: `src/omnigate/service/formats/`, `testkit/world.py`, `tests/service/test_formats.py` — verify: `python -m pytest -q tests/service/test_formats.py` (3.4)
- [x] T008 [O] Publish examples with exact bytes, digests and signatures, and check them with a program in JavaScript that uses nothing of omniGate — files: `examples/machine/`, `testkit/examples.py`, `CHANGES.md`, `tests/service/test_examples.py` — verify: `python -m pytest -q tests/service/test_examples.py` (3.4)
- [x] T009 [O] Add the relay between a machine and the service: it counts, loses answers and cuts contact at a named step — files: `testkit/relay.py`, `testkit/observer.py`, `tests/service/test_relay.py` — verify: `python -m pytest -q tests/service/test_relay.py` (3.5)
- [x] T010 [O] Start the service and the stand-ins for one combination test, write the set-up file and take orders from the tester. Run the made-up machine as a program of its own against it — files: `testkit/serve.py`, `testkit/__main__.py`, `testkit/machine.py`, `tests/service/test_outside_machine.py` — verify: `python -m pytest -q tests/service/test_outside_machine.py` (3.5)
- [x] T011 [O] Tie every new scenario of the service to its test — files: `testkit/scenarios.json`, `testkit/coverage.py`, `tests/service/test_scenarios.py` — verify: `python -m testkit --all --result result.json` (3.1)
- [ ] T012 [O] Have someone other than the author read phases 1 and 2 against the ratified text. Verify that each finding has an answer in the pull request

## Phase 3: The trial before the machine side

- [ ] T013 [O] With the owner's yes, try Linux under a Windows service on one more throwaway machine. Verify that the record answers each point of task 2.2 (2.2)

## Phase 4: The machine side in Rust

**Goal**: omniSupervisor and omniManager pass their own tests with stand-ins.

- [ ] T014 [O] With the owner's yes, install Rust and set up the workspace with pinned libraries, checks on GitHub and one file for each program — files: `machine/Cargo.toml`, `machine/Cargo.lock`, `machine/rust-toolchain.toml`, `.github/workflows/standalone.yml` — verify: `cargo test --locked --workspace` in `machine/` (3.1)
- [ ] T015 [O] Read and write exact bytes, digests and signatures, and pass every published example — files: `machine/messages/` — verify: `cargo test --locked -p messages` (3.4)
- [ ] T016 [O] omniSupervisor: its list, its six orders and its refusals, with a stand-in for Docker — files: `machine/supervisor/` — verify: `cargo test --locked -p supervisor` (3.6)
- [ ] T017 [O] omniSupervisor: the limits in Linux and in the container, set and read back — files: `machine/supervisor/` — verify: by hand on a Linux machine with Docker, with the result file (3.6)
- [ ] T018 [O] omniSupervisor: measure, stop at the time and come back after an end or a freeze — files: `machine/supervisor/` — verify: as T017 (3.6)
- [ ] T019 [O] omniSupervisor: notice a Windows folder, a Windows program that starts and a try that shows nothing — files: `machine/supervisor/` — verify: as T017 (3.6)
- [ ] T020 [O] The observer beside Docker, with each event on the disk at once — files: `machine/observer/` — verify: as T017 (3.6)
- [ ] T021 [O] omniManager: the set-up file, the refusal of managed machines and the journal with its marks — files: `machine/manager/` — verify: `cargo test --locked -p manager` (3.7)
- [ ] T022 [O] omniManager: permit, choice, input, last word, start, result and proof, against a stand-in for omniGate — files: `machine/manager/` — verify: as T021 (3.7)
- [ ] T023 [O] omniManager: the limits of a job, its clocks and the end of Linux when no stop is confirmed — files: `machine/manager/` — verify: as T021 (3.7)
- [ ] T024 [O] omniManager: end it after each journal line, lose each answer and set the disk back to each line. Verify no second start and no wrong proof — files: `machine/manager/tests/` — verify: as T021, on Windows (3.7)

## Phase 5: omniKeeper

- [ ] T025 [O] omniKeeper: keep Linux running, pass the six orders on unchanged and at most once, end Linux at once — files: `machine/keeper/` — verify: `dotnet test --locked-mode` in `machine/keeper/`, on Windows (3.7)
- [ ] T026 [O] The channel between omniManager and omniKeeper: each side checks the other's account, and no program from the network gets in — files: `machine/manager/`, `machine/keeper/` — verify: the tests of both on Windows (3.7)

## Phase 6: Broken versions and words

- [ ] T027 [O] A broken version for each group of rules of the three programs — files: `machine/` — verify: each fails the test that it names (3.8)
- [ ] T028 [S] Describe the machine side in the README — files: `README.md` — verify: a reader who was not part of the build follows it (3.9)
- [ ] T029 [O] Tie every scenario of the machine side to a test or to a named step of the combination test — files: `machine/scenarios.json` — verify: `python -m pytest -q tests/service/test_scenarios.py` (3.1)
- [ ] T030 [O] Have someone other than the author read phases 4 and 5 against the ratified text. Verify that each finding has an answer in the pull request

## Phase 7: The combination test and landing

- [ ] T031 [O] Write the steps of the combination test with their expected results — files: `docs/combination-test.md` — verify: every scenario that needs both programs has a step (4.1)
- [ ] T032 [O] Build the images of both test machines without a way out of their network. Verify that a program there reaches nothing else (4.1)
- [ ] T033 [O] With the owner's yes, run the combination test by hand. Verify one start, one release of input and one verified result, and then every interruption (4.1)
- [ ] T034 [O] Delete the machines and their keys. Verify that the record names the exact versions and what the test did not show (4.2)
- [ ] T035 [O] Report the answers to tasks 4.3 and 4.5 of the Triad change to openXfactory (5.2)
- [ ] T036 [O] With the owner's yes, merge both pull requests and move the recorded versions in omniGate. Verify that a fresh checkout passes (5.1)
