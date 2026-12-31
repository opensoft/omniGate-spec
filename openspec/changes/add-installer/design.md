# Design

## Context

Three texts hold the rules that this change follows.

| Short name | Text | State | Revision used here |
| --- | --- | --- | --- |
| Install rules | [openXfactory pull request 1417](https://github.com/opensoft/openXfactory/pull/1417), `repo-boundary-governance` | Draft | `c9c150133cc32e7accb69354402f45f52dbfcf53` |
| Constitution | [`constitution.md`](../../../constitution.md), version 1.0.1 | Ratified | this repository |
| Service | [`omnigate-service`](../../specs/omnigate-service/spec.md) | Ratified | this repository |

The install rules say where each part lives and what the installer must never do. The
constitution says how omniGate is tested and released. The service says what the installed
program can do today: it starts for a standalone test and for nothing else.

**Names used here.** A **client** is a company that runs its own omniGate. An **install** is
one copy of omniGate on one machine of a client. An **install folder** is the folder of one
install in the client's private `omniGate-Install` repository. A **release** is one version of
omniGate with everything needed to install it. A **release record** is the file of a release
that names its version, its commit and the digest of every file. The **install root** is the
folder on the machine that the installer writes to. The **version in use** is the one that the
install root points to.

## Goals / Non-Goals

**Goals.** A client can install a release, upgrade it and return to the version before, and
can see at each step what was checked. The same installer serves every client, and no client's
value reaches a public place. The three passes of the roadmap run from one public checkout,
with no key and no connection.

**Not in this change.** Starting a standing service, creating or changing a database, backup
and restore, enrolling a machine, the program on each machine, a container image, Windows, the
check for real details in public repositories, and cutting any release. None of the install
rules is changed here.

## Decisions

### 1. A release is a small set of files with one record

| File | What it is |
| --- | --- |
| The package | One Python wheel of `omnigate`. It holds the ring rules, the service, the installer and the templates. |
| The locked list | Every package that omniGate depends on, each with its exact version and digest |
| The release record | A JSON file. It names the version, the kind of release, the commit, the platforms that it supports, the version of the settings format, and the digest of each other file. A numbered release also names its test receipts. |
| The receipts | The results of the release's sandbox and integration tests. Principle VII of the constitution requires them for a numbered release. |

The installer is inside the package, so a release and its installer cannot differ. A client
gets the installer by installing the package of the release into a throwaway environment, or
from an install that it already has.

The **digest of a release** is the digest of its release record. The record names the digest of
every other file. One digest in the client's install folder therefore fixes the whole release.

The packages that omniGate depends on are not copied into the release. The installer takes
them from a folder that the client gives it, or from the package index. It checks each one
against the locked list in both cases. The tests use a folder, so they need no connection.

### 2. Two kinds of release

The constitution allows a numbered release only when it relies on no provisional format and on
none of omniGate's own stand-ins. The service of stage 2 relies on both, so no release that
holds the service can have a number yet. The first numbered release, 0.0.1, holds the ring
rules only, and it is prepared and not cut.

The release record therefore states one of two kinds.

| Kind | What it is | Where the installer accepts it |
| --- | --- | --- |
| Numbered release | Cut by the owner, with receipts | Any install |
| Development build | Made from a checkout by anyone. Its version carries `dev`. | Only an install whose folder says that it is a test install |

The three passes of the roadmap use development builds that the tests make from the checkout.
They build two versions of the same code with different version numbers, so an upgrade and a
rollback have something to move between. Nothing has to be cut for stage 3 to finish.

A test install is a fact of the install folder, and not a switch of the installer. A client
decides it in its own reviewed change.

### 3. A client's values come from its install folder

The install rules give each install one folder in the client's private repository. This change
fixes what the installer reads there.

| File | What it holds |
| --- | --- |
| `install.yaml` | The install's name, whether it is a test install, the exact version, commit and digest of the release, and the name and place of each key |
| `settings.json` | The service's own settings, in the format of that version |

The installer takes the path of the folder. It never fetches a client's repository itself. It
requires the folder to be in a git checkout with no uncommitted change there, and it records
the commit. A client that uses a tenant repository checks out the commit that the tenant
repository names, and can tell the installer which commit to expect.

The installer has no default for a client's value. A missing value is refused and never
filled in. The installer reads no key. A key is named in `install.yaml` and stays in the
client's key store. The service of this version takes no key from outside in any case.

omniGate-code carries a template of both files with made-up values. Names end in `.example`,
and addresses come from the ranges reserved for documents.

### 4. Check everything, then change one thing

Each run has the same order.

1. Read the install folder and refuse anything that is missing, unknown or looks like a key.
2. Check the release against the digest in `install.yaml`.
3. Build the new version in its own folder, beside the version in use.
4. Check `settings.json` with the new version's own check. The service already has one: it
   names a wrong setting and a limit that allows more than a shared rule. The installer calls
   it and adds no second copy of those rules.
5. Run the **install check** of the new version: the package reports the expected version, its
   files match the release record, and the ring rules pass their own examples.
6. Only then point the install root to the new version, in one step.
7. Write the record of the run.

Up to step 6 the version in use has not changed. A fault before it leaves the install as it
was. Step 6 is one rename, so an interrupted run leaves either the old version or the new one
in use, and never half of each.

### 5. The layout of an install root

| Path | What it holds |
| --- | --- |
| `versions/<version>/` | One installed version with its own environment, and the copy of the settings that passed with it |
| `current` | A link to the version in use |
| `record/` | One file per run, and the lock that allows one run at a time |

The copy of the settings stays on the client's own machine. It lets a rollback bring back the
settings without the client's repository.

### 6. An upgrade shows its plan first

`plan` prints what would change and changes nothing: the version, each setting that is new,
gone or different, and whether the new version needs a setting that the folder lacks. `upgrade`
prints the same plan and goes on only with the client's approval. A run without a person, such
as a test, gives the approval as an option that names the exact plan it approves.

The installer never writes to the install folder. When a new version needs a new setting, the
installer names it and stops. The client adds the value in its own repository.

An upgrade goes forward only. Going to an older version is a rollback.

### 7. A rollback uses what is already on the machine

A rollback returns to the version that was in use before the last change, with the settings
that passed with it. Both are still in the install root, so it needs no download and no access
to the client's repository. It runs the install check of that version again before it changes
the link.

After a rollback the install folder still names the newer version. `status` shows that
difference until the client moves its repository back. This matches the install rules: the
repository says what should run, and a reviewed change moves it.

The installer keeps the version in use and the one before. Older versions are removed only
when the client asks.

### 8. Start nothing at this stage

The installed service starts only for a standalone test, with made-up parts and its own
database for that run. The installer therefore starts no standing service, creates no
database and registers nothing with the machine. Principle II of the constitution asks a
version to refuse what it does not offer and to name it, and the installer does that.

This also means that a rollback at this stage has no records to bring back. The first version
that keeps records outside a test has to say how an upgrade and a rollback treat them. That is
a later change, and it must keep principle I: a restored database never causes a second start.

### 9. Only new files, with two additions

| Where | What |
| --- | --- |
| `src/omnigate/install/` | The installer. Its command is `omnigate-install`. |
| `src/omnigate/install/templates/` | The template of an install folder, with made-up values |
| `tests/install/` | Its tests, with helpers of their own |
| `docs/install.md` | The guide for install, upgrade and rollback |
| `pyproject.toml` | Addition: the new package, its data and its command |
| `.github/workflows/standalone.yml` | Addition: a job that runs the new tests |

Nothing under `src/omnigate/service/` or `testkit/` changes. Other work is under way there.
The install tests keep their helpers in `tests/install/` for that reason. The installer adds
PyYAML to the locked lists, to read `install.yaml`.

### 10. The first platform

The first installer supports one platform: Linux with Python 3.12, installed into an
environment of its own in the install root. This is what the service already needs. The
installer checks that Python 3.12, Node.js and PostgreSQL are present and names what is
missing. It installs no system package.

A container image is on the roadmap for the same version, marked as proposed. It is left to
its own change. An image is another way to deliver the same release, and it needs decisions of
its own, such as the registry.

### 11. How the three passes are tested

The tests build development builds from the checkout and install them into empty folders.

| Pass | What it shows |
| --- | --- |
| Clean install | An empty install root ends with the expected version in use and one record |
| Upgrade | The plan is shown first, the old version stays in use until the new one passes, and no setting was overwritten |
| Rollback | The version and settings from before are in use again, with no download |

Each pass runs with install folders for the three made-up factories that the service's tests
already use. Each group of tests has a deliberately broken installer that a named test
catches, such as one that skips the digest check and one that changes the link before the
install check. Every scenario of this change has a test. The results are written in the form
that the test kit already uses, so they can map to the QA Framework's receipt format. Running
them through codeXfactory's QA Framework follows once its plugin exists.

## Where this differs from the install rules

| The install rules say | This change |
| --- | --- |
| The public material covers install, upgrade, backup, restore and recovery | Install, upgrade and rollback only. Nothing is kept outside a test yet, so there is nothing to back up. |
| The installer installs only released versions | It also installs a development build, into a test install only. No numbered release that holds the service can exist yet. |
| A required check refuses real details in public repositories | Left to its own task in the install rules. This change uses made-up values and adds no such check. |

## Risks / Trade-offs

- **The install rules change before they are ratified.** The revision is recorded. A task
  compares the final text with it before any real install.
- **A development build is taken for a release.** Its version carries `dev`, the release
  record says so, and only a test install accepts it.
- **Stage 3 finishes and nothing serves.** That is the state of the service, and not of the
  installer. The roadmap's stage 4 brings the first real machine.
- **Two sessions change `pyproject.toml` at once.** The additions are a few lines. Whoever
  lands second merges them.

## Open Questions

Each has a proposed answer. The owner decides.

1. **What is a release while 0.0.1 is not cut?** Proposed: two kinds, as in
   [decision 2](#2-two-kinds-of-release). The tests of stage 3 use development builds, and
   stage 3 can finish without any cut. The other answer is to wait for a numbered release.
2. **Which platform comes first?** Proposed: Linux with Python 3.12 in an environment of its
   own, as in [decision 10](#10-the-first-platform), and the container image in a later
   change. The install rules ask the same question.
3. **Does an install at this stage start anything?** Proposed: no, as in
   [decision 8](#8-start-nothing-at-this-stage). The other answer needs a change to the
   service, which this change may not touch.
4. **May this be built before pull request 1417 is ratified?** Proposed: yes, for test
   installs with made-up values only, and no real install before it is ratified.
5. **Is stage 3 finished by passes on made-up install folders?** Proposed: yes. An install
   from Opensoft's private repository is task 4.3 of the install rules and follows them.
6. **Who makes the receipts, and is a release signed?** Proposed: nothing is signed at this
   stage. The digest in the client's private repository is what the client trusts. Receipts
   are needed only when a numbered release is cut.
7. **Does the program on each machine use this installer?** Proposed: decide it with stage 4,
   when that program exists. The install rules ask the same question.
8. **Does this change get the number 008?** The feature is
   [008-installer](../../../specs/008-installer/spec.md). The numbers up to 007 are used by
   branches of the two legs.
