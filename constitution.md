# omniGate Constitution

omniGate decides which machine runs an approved job, and checks the worker that the machine
chooses before any input is released. These principles bind every feature of omniGate. A plan
that breaks one of them is wrong, however good its reasons.

## Core Principles

### I. One approved job starts at most once (NON-NEGOTIABLE)

- A repeated request, a lost answer, a restart or a restored database MUST NOT cause a second
  start.
- A change MUST be stored before its answer leaves or an outgoing call is made.
- What must not exist twice (a job for one job ID, an open attempt for one job, a receipt for
  one operation ID, a redemption of one permit) MUST be refused by the database itself, not
  only by the program.
- When omniGate cannot tell whether a start happened, it MUST hold the attempt and keep its
  capacity reserved. It MUST NOT guess.

Why: a second start is the one failure that omniGate exists to prevent.

### II. Refuse what is not known

- A request that states a need which this version does not support MUST be refused before
  anything is reserved. The refusal MUST name what is not supported.
- A later version MAY add a kind of job. It MUST NOT change an answer that an earlier version
  gave to the same request.
- A version MUST refuse to start in a mode that it does not offer, and MUST name the setting.

Why: this lets omniGate be built in small steps without a wrong answer becoming something
callers rely on.

### III. Tested alone, by tests that can fail

- omniGate's tests MUST run from one public checkout, with no other Foundry repository, no key
  and no connection outside the test environment.
- A required test that is skipped or does not finish counts as failed.
- Starts and releases of input MUST be counted by an observer that the service cannot
  influence.
- Each group of tests MUST have a deliberately broken version that the named test catches.
- Every requirement and every scenario of a change MUST have a test.

Why: a test that cannot fail proves nothing, and a pass that needs the rest of the Foundry
cannot be repeated by anyone else.

### IV. Tests live with the code

- Tests and the test kit live in omniGate-code and change in the same commit as the code that
  they check.
- There is no separate test repository. A test that needs a client's real values belongs in
  that client's private install repository.

Why: tests in another repository leave a window in which code and tests disagree.

### V. A factory changes settings, never code

- The same tests MUST pass with made-up settings for three different kinds of factory.
- A setting MUST NOT allow more than a shared rule allows. omniGate refuses such a setting.
- Machine names, addresses, limits, connections and keys of a real installation MUST NOT be
  in omniGate, omniGate-spec, omniGate-code or any other public repository.
- Examples, settings and test data in these repositories are made up.

Why: every client installs omniGate for itself, and the public code has to serve all of them.

### VI. The source rules come first

- Rules that callers, launchers and machine owners rely on belong to openXfactory and
  openXfoundry. omniGate follows them and MUST NOT restate or change them.
- Where a shared format or stand-in does not exist yet, omniGate MAY use its own, marked
  `provisional`. It is removed in the same change that adopts the shared one.
- No numbered release may rely on a provisional format or on omniGate's own stand-ins.
- Ring decisions come from the ring rules. The service keeps no second copy of them unless a
  recorded trial shows that it must, and then a test compares the two.

Why: two copies of a rule drift apart, and omniGate is one part of a larger system.

### VII. A release carries its evidence

- Sandbox tests and integration tests run through codeXfactory's QA Framework.
- Each version adds the tests of its own stage. Earlier tests stay and keep running.
- A release carries the receipts of its sandbox and integration tests.
- The test kit's results MUST be able to map to the QA Framework's shared receipt format.

Why: a release that someone else selects needs proof that they can check without trusting the
people who built it.

## Versions and Releases

- The current roadmap ends at v0.1.0. Its stages are v0.0.1 to v0.0.9, one stage each.
- A version of the service is a milestone, not a numbered release, until openXfactory's
  minimum test list has service cases and the version passes them.
- omniGate is built outside the factory up to v0.1.0. From the handover that follows it,
  codeXfactory builds maintenance and later versions.
- The service is Python 3.12 on Linux, and so is its test kit. The programs on a machine are
  Rust, except omniKeeper, which keeps Linux running under Windows. omniKeeper is .NET 10.
- The service keeps its records in PostgreSQL, in tests and in real use alike.

## How Work Is Done

- A decision is captured as an OpenSpec change in the spec leg before it is built. The owner
  ratifies it. A change hands off to exactly one Speckit feature.
- A feature is worked in `worktrees/<NNN-feature>/spec/` and `worktrees/<NNN-feature>/code/`.
  The `spec/` and `code/` folders at the root stay at their pinned commits.
- Each leg lands by its own pull request. The project advances only by one root commit that
  moves the gitlink, the pin file and every workflow reference of that leg together.
- Every change arrives as a pull request. No direct push to a default branch, no `--admin`,
  and no edit to a file that the shape pins.
- Documents are written in plain, short sentences that a reader outside the project can
  follow.

## Governance

- This constitution comes before a feature's spec, plan and tasks. Where they disagree, the
  feature is changed or the constitution is amended first.
- Only the owner, Brett Heap, ratifies this constitution and its amendments.
- Each plan states how it meets every principle. A departure is written down with its reason
  and needs the owner's word.
- Versioning: a removed or redefined principle is a major change, a new principle or section
  a minor one, a clarification a patch.
- `.specify/` is not under version control in this project. After each ratified amendment a
  copy of this file MUST be kept where the next workstation can get it.

**Version**: 1.1.0 | **Ratified**: 2026-12-29 by Brett Heap | **Last Amended**: 2026-12-31
