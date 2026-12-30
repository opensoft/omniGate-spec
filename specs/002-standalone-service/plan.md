# Implementation Plan: the omniGate service for standalone tests

**Branch**: `002-standalone-service` | **Date**: 2026-12-30 | **Spec**: [spec.md](./spec.md)

Implements the ratified change
[add-standalone-service](../../openspec/changes/archive/2026-12-30-add-standalone-service/proposal.md), see its
[ratification](../../openspec/changes/archive/2026-12-30-add-standalone-service/review/ratification.md).

## Summary

One program takes a made-up job from the request to a recorded result, with a stand-in for every
part around it. It picks a machine, reserves a place and issues one permit. The machine chooses a
worker, the service checks that choice, and only then releases the input. Every change is stored
in PostgreSQL before its answer leaves, so that no repeat, lost answer, restart or restored
database leads to a second start.

## Technical Context

**Language/Version**: Python 3.12 on Linux, as the ring rules use

**Primary Dependencies**: `psycopg` 3 for PostgreSQL and `cryptography` for Ed25519 signatures.
Both are an optional extra named `service`, so the ring rules still install without them. The HTTP
side uses Python's own library only.

**Storage**: PostgreSQL 16. The recovery number, the mark and the signing key are files outside it.

**Testing**: pytest 9. Each run starts its own throwaway PostgreSQL server on a local socket.

**Target Platform**: Linux server

**Project Type**: one service with a command, `omnigate`, and a test kit beside it

**Performance Goals**: none in this version. One change is stored at a time, by design.

**Constraints**: standalone test mode only, no key from outside, no connection outside the test
environment, offline limit of at most 60 minutes, escape test evidence of at most 30 days

**Scale/Scope**: 37 requirements and 167 scenarios, three made-up factories

## Constitution Check

Checked against version 1.0.0 before the build, and against version 1.0.1 after it. There is no
departure.

| Principle | How this plan meets it |
| --- | --- |
| I. One start at most | The database itself refuses a second job, open attempt, receipt, redemption and taken worker copy. Each change is stored and the mark is moved before an answer or call leaves. What is uncertain is held. |
| II. Refuse what is not known | A request format with a closed list of needs. Any other mode, version or need is refused by name before anything is reserved. |
| III. Tested alone, by tests that can fail | A throwaway database, stand-ins in the same checkout, an observer that only the test kit can write to, a broken version for each group of tests, and a list that ties every scenario to a test. |
| IV. Tests live with the code | `tests/service/` and `testkit/` are in omniGate-code and change with it. |
| V. A factory changes settings, never code | The same tests run with three made-up factories. A setting above a shared limit stops the start. All values are made up. |
| VI. The source rules come first | Formats and stand-ins are marked `provisional`. Ring decisions come from `omnigate.ring_rules`, and the first task tries that. |
| VII. A release carries its evidence | Each test run writes one result file. A task maps it to the shared receipt of the QA Framework. No release is made here. |

## Project Structure

### Documentation (this feature)

```text
specs/002-standalone-service/
├── spec.md          what a user gets
├── plan.md          this file
├── data-model.md    the records and what the database refuses
└── tasks.md         the work, one line for each task
```

### Source Code (omniGate-code)

```text
src/omnigate/service/
├── __main__.py      the command `omnigate`
├── app.py           puts the parts together, and one pass of the waiting work
├── settings.py      reads and checks the settings
├── start.py         mode, identities, keys, database and recovery number at the start
├── identity.py      proofs of the test run, and the service's own signatures
├── formats/         provisional formats, each a JSON schema
├── records/         the schema, one change at a time, the mark
├── ports/           one small interface for each part that omniGate asks
├── rules.py         asks the ring rules about the service's own records
├── isolation.py     the isolation level from the facts of a job
├── authority.py     current authority, and why a machine is or is not eligible
├── admission.py     approval, claim, ring, level and unsupported needs
├── placement.py     attempt, reservation, permit and launch
├── choice.py        the check of a choice, the sign-out, the redemption and its repeats
├── results.py       start, end, result, the domain's check
├── closing.py       what closes or holds an attempt, and what frees a place or a copy
├── settle.py        decisions of a person
├── recovery.py      the freeze, the comparison and its end
├── operate.py       what an operator sees and does
├── contact.py       go on or stop, at each contact
├── callers.py       what a caller may ask about its own jobs
├── answers.py       the kinds of refusal
├── moments.py       times as UTC text
└── api/             the four ways in
testkit/             stand-ins, machines, observer, clock, settings, broken versions, the test runner
tests/service/       the tests of the service
```

**Structure Decision**: one package beside `omnigate.rings`, so that there is one version and one
release. The test kit is not part of the installed package.

## Order of work

1. **Try the ring rules as they are,** with the pass conditions in
   [decision 7](../../openspec/changes/archive/2026-12-30-add-standalone-service/design.md#7-take-ring-decisions-from-the-ring-rules).
   Record the result in omniGate-code before the service relies on it.
2. **Records first.** Build the database steps and test them alone.
3. **Then the path of one job,** with the stand-ins.
4. **Then every refusal and every fault.**
5. **Then the three settings, the broken versions and the check on GitHub.**

## Who builds what

Opus led and wrote every task. The plan was that Sonnet subagents write the small, well-defined ones
marked `[S]`, but Opus wrote these as well. No task is marked `[H]`, because omniGate-code declares
no governed invariants.

## The ratified testing rules, scenario by scenario

The [testing rules](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/give-omnigate-its-own-triad/specs/factory-component-assembly/spec.md)
are an entry condition for this feature. This table says what this version does for each
scenario of the three requirements on testing. The other three requirements concern how the
repositories fit together. One of their scenarios reaches this version, "A factory setting would
allow more". It is covered: the service refuses to start with such a setting.

| Scenario | This version |
| --- | --- |
| A developer tests omniGate alone | Covered. The database belongs to one test run, so its records stay apart from real ones. |
| A release without the service is tested alone | Unchanged. The ring rule tests keep passing alone. |
| A test does not finish | Covered. A skipped or unfinished required test fails the run. |
| A release passes alone and fails in the combination | Not here. openXfoundry tests the combination, and this version offers no combination test. |
| Fake approvals meet a real machine | Covered for omniGate: it does not start. The machine's own refusal belongs to the machine side. |
| A test names a real service | Covered |
| A stand-in is left in the settings for real work | Covered more strictly: this version starts for no real work at all. |
| A volunteer's machine joins an open ring | Not here. It needs real work. |
| A component with the wrong identity answers | Covered |
| A test is given a real key | Covered. Every supplied key is refused. |
| Someone gives an enrolled machine the keys of a test | Not here. It belongs to the machine side. |
| A test permit reaches a real machine | Prepared: every permit names its mode. The refusal itself needs a machine side and real work. |
| A release drops a required test | Waits for the minimum list in openXfactory |
| A release empties a required test | Prepared: the observer's counts are part of each result. |
| A release empties a test that no stand-in sees | Prepared: each result carries the digest of its settings and steps. |
| A release calls a group not applicable | Waits for the minimum list |
| The list gains a case | Not here. openXfoundry judges its selected release. |
| A shared contract changes | Not here. openXfactory tests it with the shared stand-ins. |
| Someone starts a broken version for real work | Covered |

## Shape check

Code goes to the code leg and decisions stay here. The root moves its recorded versions
only after both pull requests have merged. This feature enrolls no machine, uses no key and
starts no real work.
