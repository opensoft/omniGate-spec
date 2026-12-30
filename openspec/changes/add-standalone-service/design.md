# Design

## Context

Two drafts hold the rules for omniGate. Neither is ratified.

| Short name | Draft | Revision used here |
| --- | --- | --- |
| Shared rules | [openXfactory pull request 1404](https://github.com/opensoft/openXfactory/pull/1404), `foundry-orchestration` | `020191d65ed85df27f743145e1496865f94b3b47` |
| Working rules | [openXfoundry-spec pull request 2](https://github.com/opensoft/openXfoundry-spec/pull/2), `foundry-operations` | `b75a0065f9076722bd3c675b148b67bd2b2efabc` |

A third text is ratified: the
[testing rules](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/give-omnigate-its-own-triad/specs/factory-component-assembly/spec.md)
for omniGate. They require standalone tests, three fixed modes and a minimum list of tests.

**Names used here.** A **job** is one approved piece of work. An **attempt** is one try to
run it. A **permit** is the single-use paper that a machine redeems before it receives any
input. The **machine side** is the program on each machine, which the drafts call
omniManager. A **launcher** tells a machine that an attempt is waiting. A **factory** is
one organization's installation.

## Goals / Non-Goals

**Goals.** Build the first service so that it can be tested alone. Make the steps that
prevent a second start real from the first day: receipts, one open attempt, one permit, and
records that survive a restart. Keep everything that a later version needs to add outside
the parts that would then have to change.

**Not in this change.** Real work, a combination test, agents and models, keys, sandboxes,
node maintenance, record lookups, governed hosts and clearing, the installer, and GitHub
Actions. None of the rules in the two drafts is changed here.

## Decisions

### 1. Cover a small, complete path first

The first service covers one path from end to end and refuses everything beside it.

| Part of a job | First service | Refused before anything is reserved |
| --- | --- | --- |
| Work | One fixed command, named by its digest | Agent work, a model, a provider, a key reference |
| Class | Standard | Privileged sandbox, node maintenance |
| Isolation | Level 1, with made-up evidence | A job whose facts need level 2 or 3 |
| Ring | Exactly one, which the machine has selected | No ring, two rings, an unselected ring |
| Host | Outside the governed estate | A governed host, a clearing operation |
| Lease | A made-up lease from the stand-in | A temporary host record |
| Kind of attempt | An ordinary attempt | A test attempt |
| Outside effect | None. The job returns its proposed change. | A job that changes an outside service |

Each refusal names what is not supported. The shared rules already require this answer for
an unsupported mandatory capability. Adding a kind of job later then changes no existing
answer.

### 2. One program with three ways in

The service is one program in the `omnigate` package, beside `omnigate.rings`. Its command
is `omnigate`, which the ring rules left free. It uses Python 3.12, as the ring rules do.

| Way in | Who uses it | Operations |
| --- | --- | --- |
| Caller | The factory's clients | `capabilities`, `submit`, `status`, `cancel`, `evidence` |
| Host | The machine side | Ask for the next launch, redeem a permit, report a start, report a result, report health |
| Operator | The person who runs this copy | `workers`, `bindings`, `freeze`, `outstanding`, and the recorded decision on a held attempt |

All three use HTTP with JSON. Each has its own check of who is calling. A caller never sees
a machine, worker or launcher name.

omniGate also calls out. Each of these goes through one small interface in the code, so
that a stand-in and the real part can be exchanged by settings alone.

| omniGate asks | For what |
| --- | --- |
| Approval service | The single claim on a job, whether the approval is current, and a place to record the outcome |
| Factory's worker record | Signing a worker out to a machine, and in again |
| Enrollment service | Whether a lease is current, and whether a host proof is genuine |
| Ring records | Membership, the rings a machine has selected, consent and device limits |
| Launcher | `describe`, `launch`, `observe`, `cancel`, `list_owned` |
| Clock | The time. A test controls it. |

### 3. Use provisional formats until the shared ones exist

The shared rules plan the request, the permit, the work order and the launcher contract as
versioned schemas in openXfactory. They also plan the shared stand-ins. None of these exists
yet, and waiting for them would stop this work for an unknown time.

omniGate-code therefore carries its own formats, marked **provisional**:

- Each is taken from the drafts at the revisions above, field by field.
- Each carries the word `provisional` in its version, and so does every permit.
- A caller's job stays inside the existing job envelope. omniGate adds no field to it.
- When openXfactory publishes a shared format, the provisional one is removed in the same
  change that adopts it. The two never exist side by side in a release.

This is safe only because of decision 5: the service starts in standalone tests alone, so
nothing outside omniGate can come to rely on a provisional format.

The same holds for the stand-ins. omniGate-code keeps its own until openXfactory publishes
the shared package, then uses that package at an exact version.

### 4. Keep the records in PostgreSQL

The owner has settled that omniGate has its own database. This decision chooses the kind.

| Record | Holds |
| --- | --- |
| Receipt | The caller's scope, the operation ID and the digest of the request |
| Job | The approved request, its digest and its state |
| Attempt | Its number, ring, worker, machine, launcher and state |
| Reservation | The capacity taken from the worker, the machine and the ring |
| Permit | Everything it binds, its expiry, its one-time value and the answer given at redemption |
| Outcome | The reported result, the checks made on it and what was verified |
| Event | Every request, refusal and change, in order. Nothing is removed from it. |
| Outgoing message | Each call to another service that must be repeated until it is confirmed |

Four rules keep a second start impossible.

- **Write first, answer second.** A change is stored before its answer leaves. After a
  restart the service continues from its records and holds nothing in memory alone.
- **One step for placement.** Creating the attempt and reserving the capacity is one
  database transaction. Of two jobs that compete for the last place, one fails.
- **The database refuses what must not exist.** A second open attempt for a job, a second
  receipt for one operation ID and a second redemption of a permit are each refused by the
  database itself, not only by the program.
- **Repeat outgoing calls from a list.** A sign-out, an end report or an outcome is stored
  with the change that causes it and sent until the other side confirms it.

The **recovery number** is kept outside the database, as the working rules require. A
restored database then cannot bring an old permit back to life.

PostgreSQL is proposed for tests and for real use alike. The testing rules say that only
settings may differ between the two, and a second kind of database would be a second path
that the tests do not cover. The tests start a throwaway database on the same machine.

### 5. Start in the standalone test mode only

The testing rules fix three modes. This service offers one of them.

- The settings name the mode. With `combination test` or `real work` the service refuses to
  start and says that this version offers neither.
- Each test run has its own identity. The test kit creates it, and it is worth nothing
  outside that run. Every stand-in proves that identity. The service refuses to start while
  its settings name a part without it, and it does not use an answer from such a part.
- The service creates its own signing keys at each start. It refuses a key that the
  settings supply.
- The mode appears in every permit and every record.

So a mistake in the settings cannot connect this version to a real approval service or a
real machine. The other two modes need their own reviewed change.

### 6. Do not wait for the four open rules

The roadmap lists four rules that are not written and says they come before this stage,
because they affect the format of a job request.

| Open rule | State today | What the first service does |
| --- | --- | --- |
| How urgent a job is | In neither draft | Places jobs in the order they were accepted. A request that states an urgency is refused as unsupported. |
| Limits that are stricter for one kind of factory | The ratified testing rules already say that a setting may never allow more than a shared rule | Reads limits from settings and refuses a setting that would allow more |
| Outside actions that need approval | The shared rules allow no outside action in this version | Refuses a job that changes an outside service |
| Where data may be processed, and special hardware | In neither draft | Refuses a request that states either need |

The proposal is to build now. A request names its version and every need it has, and the
service refuses a need that it does not know. A later rule then adds a field and a version.
It changes no answer that the service gave before.

Urgency, data location and hardware are rules that callers rely on. They belong in the
shared rules in openXfactory, not here.

### 7. Take ring decisions from the ring rules

The ring rules already decide membership, limits, reservations and attempts, and 144
made-up steps check them in two readers. The service should ask that code and keep no
second copy of those decisions. Where the ring rules cover a question, a difference between
them and the service is then impossible.

The copied ring code may not be edited until every parent has moved to it. So the service
may use it only as it is. The feature's plan starts with a short trial of whether that is
enough. If it is not, the service keeps its own checks for now and a test compares them
with the ring rules on every shared example.

### 8. Prove it with counted tests

The first service is done when these pass, with made-up settings for three different kinds
of factory:

| Test | Must be seen |
| --- | --- |
| A normal job | One start, one release of input, one verified result |
| The same request sent twice | One job. The second answer equals the first. |
| The same operation ID with changed content | A conflict and no second job |
| Two jobs for the last place | One start |
| Approval withdrawn just before the start | No release of input and no start |
| A permit that is reused, expired or shown by another machine | Refused each time and recorded. No further start. |
| The answer to a redemption is lost | The same answer again. One start at most. |
| A restart at each step of a job | The job continues. One start at most. |
| A launcher delivers twice, or stays silent | One start at most, and no resend to another launcher |
| A result from a closed attempt | Recorded and not used |
| A caller without access asks about a job | A refusal that does not say whether the job exists |
| Each wrong mode or identity in the settings | The service does not start and names the setting |

Starts and releases of input are counted by an observer that the service cannot influence.
A required test that is skipped or does not finish counts as failed.

The test kit also holds one **deliberately broken version** for each group of tests. Each
breaks one rule and names the test that must notice. This shows that the tests can fail.

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Wait for the shared formats and stand-ins from openXfactory | The drafts are not ratified and the formats are not started. Nothing could be built or learned until then. |
| Write the request and permit formats here for good | Callers and machines rely on them, so the ratified layout puts them in openXfactory. |
| SQLite in place of PostgreSQL | Simpler to install, with one file and no server. It allows one writing program only, and restoring or switching to another copy is harder to run. The owner may prefer it for small installations. |
| SQLite for tests and PostgreSQL for real use | The tests would not cover the database that real work uses. |
| Offer all three modes from the start | Two of them need real approvals or real machines, and a mistake there could start real work. |
| Agent work in the first service | It needs openBot, a key broker and a spending balance. The drafts also start with a fixed command. |
| A separate package for the service | The service uses the ring rules, and one package gives one version and one release. |

## Risks / Trade-offs

| Risk | How it is limited |
| --- | --- |
| The drafts change before they are ratified | The revisions are recorded here. A changed rule becomes a change to this service before any other mode is offered. |
| A provisional format stays in use | Its version says `provisional`, the service starts only for standalone tests, and it is removed in the change that adopts the shared format. |
| Own stand-ins behave unlike the shared ones | They are replaced by the shared package when it exists. Until then a pass counts for this service alone. |
| A standalone pass is taken as proof for real use | The testing rules already say it is not. This version cannot start for real work. |
| The tests need a database server | It is a throwaway one on the same machine. No outside connection is used. |
| The first service is too small to be useful | It is the base for the roadmap's next stages. Each added kind of job is its own change. |

## Open Questions

| Question | Suggested answer |
| --- | --- |
| PostgreSQL or SQLite? | PostgreSQL, for the reasons in decision 4. This is the owner's choice. |
| May the service be built before the two drafts are ratified? | Yes, for standalone tests only, as proposed here. |
| Is the roadmap changed so that the four open rules no longer come first? | Yes, as decision 6 proposes. |
| Where does the machine-side program live? | Not decided here. The roadmap's first real machine needs the answer. |
| Who writes the service cases of the minimum list? | openXfactory, as the ratified plan says. The tests in decision 8 are offered as their first draft. |
