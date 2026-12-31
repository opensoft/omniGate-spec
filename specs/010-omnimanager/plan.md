# Implementation Plan: the first omniManager, for combination tests

**Branch**: `010-omnimanager` | **Date**: 2026-12-31 | **Spec**: [spec.md](./spec.md)

Implements the ratified change [add-omnimanager](../../openspec/changes/add-omnimanager/proposal.md), see its
[ratification](../../openspec/changes/add-omnimanager/review/ratification.md).

## Summary

omniGate's service gets what a real machine side needs: a second test mode, formats and examples,
journal marks and a last word before each start. Then three programs are built for the machine.
**omniManager** decides and answers to omniGate, **omniKeeper** keeps Linux running, and
**omniSupervisor** runs one command in one container.

## Technical Context

| Part | Language and version | Runs on |
| --- | --- | --- |
| omniGate's service and the test kit | Python 3.12, PostgreSQL 16, as in feature 002 | Linux |
| omniManager | Rust 1.101.0, edition 2024 | Windows 11, as one file |
| omniSupervisor and the observer beside Docker | Rust 1.101.0, edition 2024 | Linux, as one file without other libraries (musl) |
| omniKeeper | .NET 10, SDK 10.0.1xx | Windows 11, as one file with its own runtime |

**Libraries for Rust**: `ed25519-dalek` 3.0.0, `sha2` 0.11.3, `serde_json` 1.0.158, `getrandom`
0.4.4, `windows-service` 0.8.1, `windows-sys` and `libc`. `Cargo.lock` pins each one and
everything below it with a checksum. A new library needs a line here first.

**Libraries for .NET**: `Microsoft.Extensions.Hosting.WindowsServices` 10.0.16 and what it needs. A
lock file pins each one with a checksum.

**Testing**: pytest for the service. Rust's and .NET's own test runners for the three programs, each
against stand-ins and a clock that the test controls.

**Build**: The two Windows programs are linked with the Microsoft build tools. A program is done only
when its one file has run on a clean machine.

**Constraints**: combination test only, one slot, one fixed command, text input, no open port, no key
from outside, at least 5 minutes offline limit

**Scale/Scope**: 27 requirements in two specifications: 17 for the machine side and 10 for the service

## Constitution Check

Checked against version 1.1.0.

| Principle | How this plan meets it |
| --- | --- |
| I. One start at most | omniGate has the last word before each start and stores it before the answer leaves. omniManager writes to its journal before each step, and omniSupervisor keeps its own list. Journal marks show a machine that was set back. |
| II. Refuse what is not known | Every message has a closed format, in both directions. A missing or unknown part of a set-up file stops omniManager. |
| III. Tested alone, by tests that can fail | Each program has its own tests with stand-ins, and broken versions that name the test that must notice them. |
| IV. Tests live with the code | All of it is in omniGate-code. |
| V. A factory changes settings, never code | Everything that a test decides is in the set-up file. |
| VI. The source rules come first | Formats stay `provisional`. The [design](../../openspec/changes/add-omnimanager/design.md#11-name-every-difference-from-the-drafts) names each difference from the drafts. |
| VII. A release carries its evidence | **Departure.** The combination test, omniSupervisor's own tests and the trial in task 2.2 run by hand, because codeXfactory's QA Framework cannot run them yet. The owner agreed, see the [ratification](../../openspec/changes/add-omnimanager/review/ratification.md). Each result file keeps the fields that the framework's receipt needs. No release is made here. |

## Where the code goes

```text
omniGate-code
├── src/omnigate/service/          the service, as before
│   ├── journals.py                the journal marks and the check at the door
│   └── formats/                   also: what a machine gets, the permit, the signed copy, the set-up file
├── examples/machine/              published examples with exact bytes, digests and signatures
├── testkit/                       also: a relay for a machine from outside, and a made-up machine alone
├── CHANGES.md                     names each change that breaks a published example
└── machine/
    ├── Cargo.toml                 one workspace for the Rust programs
    ├── formats/                   the six orders, their answers and omniSupervisor's list
    ├── messages/                  shared: exact bytes, digests, signatures, formats
    ├── manager/                   omniManager
    ├── supervisor/                omniSupervisor. What sets a limit in Linux is a part of its own
    ├── observer/                  counts starts beside Docker, in the test only
    └── keeper/                    omniKeeper, in .NET
```

## Order of work

1. **omniGate's side first,** because the machine side has to be tested against it: the mode, the
   journal marks, the last word, the missing answers.
2. **Then the formats and examples,** and the test kit that serves a machine from outside.
3. **Then the trial of task 2.2** on one more throwaway machine, before anything builds on a Windows
   service that owns Linux.
4. **Then omniSupervisor, omniManager and omniKeeper,** each against stand-ins.
5. **Then the broken versions, the README and the combination test.**

## How three rules are read here

- **A machine whose journal was lost and that an operator then put back.** The ratified rules let the
  operator do that, and the service keeps the journal mark that it has. The machine's new journal
  goes on from that mark: its first call names it as the one that the service has. Where the service
  had none, it holds the word "lost", and the machine names that. omniManager never does this in this
  version. Only the made-up machine does.
- **"The same newest journal mark" before a start.** The journal marks stay out of the database. The
  attempt keeps only a digest of the mark together with the job and the number, which is enough to
  tell the same report from another one.
- **"Before the command begins, it reads the limits back from Linux."** Linux has the limits of a
  container only while the container runs. So the container starts with a small program of ours that
  waits. omniSupervisor reads the limits, and only then lets the command begin. When a limit differs
  or an order to stop came in between, the command never begins, and the answer says that it did not
  run. The container engine's events still show one start of the container.

## Who builds what

Opus leads and writes every task that decides something. Tasks marked `[S]` may go to a Sonnet
subagent. No task is marked `[H]`, because omniGate-code declares no governed invariants.

## What waits for the owner

| What | Needed for |
| --- | --- |
| Downloading Rust and its libraries | T014 and everything after it |
| Downloading the Windows parts of .NET | T025 |
| One more throwaway machine | T013, the trial of task 2.2 |
| Throwaway machines for the combination test | T033 |
| Merging the pull requests of both legs | T036 |
