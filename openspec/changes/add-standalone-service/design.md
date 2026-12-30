# Design

## Context

Five texts hold the rules for omniGate. Together they are the **source rules**.

| Short name | Text | State | Revision used here |
| --- | --- | --- | --- |
| Shared rules | [openXfactory pull request 1404](https://github.com/opensoft/openXfactory/pull/1404), `foundry-orchestration` | Draft | `020191d65ed85df27f743145e1496865f94b3b47` |
| Worker rules | The same pull request, `worker-identity-and-learning` | Draft | `020191d65ed85df27f743145e1496865f94b3b47` |
| Working rules | [openXfoundry-spec pull request 2](https://github.com/opensoft/openXfoundry-spec/pull/2), `foundry-operations` | Draft | `b75a0065f9076722bd3c675b148b67bd2b2efabc` |
| Ring rules | [`omnigate-rings`](https://github.com/opensoft/openXfactory/blob/e1f74eea147705a4b5c0d4a10f84e132c922e86e/openspec/changes/add-omnigate-rings/specs/omnigate-rings/spec.md) in openXfactory | Ratified | `e1f74eea147705a4b5c0d4a10f84e132c922e86e` |
| Testing rules | [`factory-component-assembly`](https://github.com/opensoft/openXfactory/blob/92907bb20693649a062728f33d3befa9f56b0216/openspec/changes/give-omnigate-its-own-triad/specs/factory-component-assembly/spec.md) in openXfactory | Ratified | `92907bb20693649a062728f33d3befa9f56b0216` |

The testing rules require standalone tests, three fixed modes and a minimum list of tests.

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
Actions. None of the source rules is changed here.

## Decisions

### 1. Cover a small, complete path first

The first service covers one path from end to end and refuses everything beside it.

| Part of a job | First service | Refused before anything is reserved |
| --- | --- | --- |
| Work | One fixed command, named by its digest | Agent work, a model, a provider, a key reference |
| Class | Standard | Privileged sandbox, node maintenance |
| Isolation | Level 1, set by the service from the job's facts | A job whose facts need level 2 or 3 |
| Ring | Exactly one, which the machine has selected | No ring, two rings, an unselected ring |
| Host | Outside the governed estate | A governed host, a clearing operation |
| Lease | A made-up lease from the stand-in | A host with a temporary host record |
| Kind of attempt | An ordinary attempt | A test attempt |
| Outside effect | None. The job returns its proposed change. | A job that changes an outside service |

Each refusal names what is not supported. The shared rules already require this answer for
an unsupported mandatory capability. Adding a kind of job later then changes no existing
answer.

Two consequences follow.

- **The evidence comes ready-made.** Test attempts normally produce the qualifications, the
  ring qualification and the escape test results. This version runs none, so the stand-ins
  supply that evidence. The service checks it as strictly as if it were real.
- **A job waits when only stronger machines are free.** The shared rules let a level 1 job
  run at level 3 on a machine with evidence for that level. This version cannot do so yet.

### 2. One program with four ways in

The service is one program in the `omnigate` package, beside `omnigate.rings`. Its command
is `omnigate`, which the ring rules left free. It uses Python 3.12, as the ring rules do.

| Way in | Who uses it | Operations |
| --- | --- | --- |
| Caller | The factory's clients | `capabilities`, `submit`, `status`, `cancel`, `evidence` |
| Host | The machine side | Ask for the next launch, redeem a permit, report a start, report a result, report health |
| Operator | The person who runs this copy | `workers`, `bindings`, `freeze`, `outstanding`, reporting a restored database, and taking a machine out of service or putting it back |
| Decision | Whoever approved the job, or a named deputy. The Foundry owner for a job that only agents approved, and for a missing isolation level. | Settle a held attempt, confirm a job after a recovery or decide a level, with a reason |

All four use HTTP with JSON. Each has its own check of who is calling. A caller never sees
a machine, worker or launcher name.

omniGate also calls out. Each of these goes through one small interface in the code, so
that a stand-in and the real part can be exchanged by settings alone.

| omniGate asks | For what |
| --- | --- |
| Approval service | The job's ID, the single claim on it, whether the approval is current and what digest it covers, who approved, whether that was a person or an agent, who the named deputy is, and a place to record the outcome |
| Factory's worker record | Which workers are qualified and approved for a command, signing a worker out to a machine, confirming that again, and signing it in |
| Enrollment service | The binding of workers to machines, whether a lease is current, and whether a host proof is genuine |
| Evidence records | Escape test results, the signed setup of a machine and its ring qualification |
| Ring records | Membership, the rings a machine has selected, the device plan, consent, device limits, and the sources, kinds of work and data that a ring permits |
| Launcher | `describe`, `launch`, `observe`, `cancel`, `list_owned` |
| Clock | The time. A test controls it. |

**Asking for the next launch is itself a launcher.** The drafts call it host pull. The service
offers it through the same launcher interface, and a machine receives only attempts that are
bound to that launcher. The tests use a second, pushing launcher as well.

**A health report is also how a machine learns that it must stop.** A machine that may only
connect outward has no other way to hear it. The answer says whether to go on, and carries a
new signed copy of the worker record when the factory has confirmed the sign-out again.

### 3. Use provisional formats until the shared ones exist

The shared rules plan the request, the permit, the work order and the launcher contract as
versioned schemas in openXfactory. They also plan the shared stand-ins. None of these exists
yet, and waiting for them would stop this work for an unknown time.

omniGate-code therefore carries its own formats, marked **provisional**:

- Each is taken from the drafts at the revisions above, field by field.
- Each carries the word `provisional` in its version, and so does every permit.
- The existing job envelope stays unchanged. It has no field for the ring, and its
  descriptive extensions may not carry one. A provisional **job record** beside it holds the
  ring, the version and the job's needs. The approval covers the digest of both together.
- When openXfactory publishes a shared format, the provisional one is removed in the same
  change that adopts it. The two never exist side by side in a release.

This is safe only because of decision 5: the service starts in standalone tests alone, so
nothing outside omniGate can come to rely on a provisional format.

**The stand-ins need an exception.** The testing rules say that omniGate's tests use the
shared stand-ins as a published package from openXfactory. That package does not exist yet.
The proposal is to use own stand-ins until then, for development versions only. No numbered
release may rely on them. The owner decides this in the [open questions](#open-questions).

### 4. Keep the records in PostgreSQL

The owner has settled that omniGate has its own database. This decision chooses the kind.

| Record | Holds |
| --- | --- |
| Receipt | The caller's scope, the operation ID and the digest of the request |
| Job | The approved request, its digest, its approval, the claim and its state |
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
  receipt for one operation ID, a second job with one job ID and a second redemption of a
  permit are each refused by the database itself, not only by the program.
- **Repeat outgoing calls from a list.** A sign-out, an end report or an outcome is stored
  with the change that causes it and sent until the other side confirms it.

The **recovery number** is kept outside the database, as the working rules require. Beside it
the service keeps a **mark** with the number of its last change. The order is always the same:
store the change, move the mark, then send the answer or make the outgoing call. A database
that is older than the mark must have been restored, so the service freezes. A crash between
the first two steps leaves the database newer than the mark. That is harmless, because nothing
outside has seen the change.

This works only when the numbers follow the order in which changes become final. An ordinary
database counter does not promise that. Each change therefore takes one shared lock before it
gets its number and keeps it until the change is final. That allows one change at a time,
which is enough for a service that places jobs.

The mark cannot help when it is restored together with the database, for example from a copy
of the whole machine. It is therefore kept apart from the database's backups, and the operator
reports every restore. The restore instructions have to say so first.

The freeze is stored as well. A restart does not end it. The operator ends it by confirming
the finished comparison. Two losses need more than a comparison. A lost attempt comes back as
a held one, so that nothing else can start beside it. A lost stop leaves no trace anywhere, so
each unfinished job waits until its approver confirms it.

A restored database can forget that a permit was used. A permit from before a recovery
therefore never closes its attempt by expiring. The attempt is held until the machine's
journal or a decision settles it.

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
- The settings hold only the public half of the key that issued that identity. It can check
  an identity and create none.
- The service creates its own signing keys at the first start of a test run and keeps them
  outside the database, beside the recovery number. A restart in the same run uses them
  again, or earlier permits could not be checked. It refuses a key that the settings supply.
- The database belongs to one test run. The service binds an empty one at the first start
  and refuses any other.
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

The ring rules already decide membership, limits, reservations and attempts, and two readers
check them on 144 made-up steps. The service should ask that code and keep no second copy of
those decisions. This removes one source of difference. Another stays: the service has to
translate its own records into the form that the code reads.

The code was written as an offline reference, and that sets limits.

- It replays a whole situation each time and keeps nothing between two calls.
- One input describes one person. A choice between machines of several owners needs one input
  for each owner.
- It holds no lock. Its answer counts only while the service's own transaction keeps the
  records that it was based on unchanged.

The copied code may not be edited until every parent has moved to it, so the service may use
it only as it is. The feature starts with a short trial that has a clear result. The trial
passes when, for each shared step that reserves, dispatches, delivers, accepts, ends or
reclaims work, the decision from translated records equals the expected one, and when a
reservation with two owners holds inside one transaction.

If the trial fails, the service keeps its own checks for now. A test then compares them with
the ring rules on those same steps. The other shared steps, such as invitations and
installation, are not decisions of this service.

### 8. Prove it with counted tests

The first service is done when these pass, with made-up settings for three different kinds
of factory:

| Test | Must be seen |
| --- | --- |
| A normal job | One start, one release of input, one verified result |
| The same request sent twice | One job. The second answer equals the first. |
| The same operation ID with changed content | A conflict and no second job |
| One approved job under two operation IDs | One job and one start |
| A new approval while an attempt is held, then after a decision | Refused, then one further attempt on the same job |
| A job stopped at each point before its start, with its approval still current | No start and no further attempt |
| Two jobs for the last place | One start |
| An unqualified, unapproved, stale or double-claimed worker | No reservation |
| The factory refuses, stays silent, or the job is cancelled meanwhile | No permit. The reservation is released once, and only after a refusal or the cancellation. |
| Approval withdrawn, a stop requested or evidence ended just before the start | No release of input and no start |
| A permit that is reused, expired or shown by another machine | Refused each time and recorded. No further start. |
| The answer to a redemption is lost | The same answer again until the permit expires. One start at most. |
| A restart at each step of a job | The job continues. One start at most. |
| A database from before a redemption, then a restart | Frozen both times. The old permit is refused, its expiry frees nothing and the job is held. |
| A database from before a stop | The stopped job does not start until its approver confirms it |
| A launcher delivers twice, or stays silent | One start at most, and no resend to another launcher |
| A machine cut off after its redemption | The attempt is held and its capacity stays reserved. The alert repeats. |
| A machine that was taken out of service comes back with work still running | It is told to stop and gets nothing new |
| A private job offered to a community ring | Refused before anything is reserved |
| A held attempt is settled by the operator, then by the approver | Refused, then closed. No further attempt without a new approval. |
| The approval is withdrawn during the work | The next contact says stop. No further input. |
| A stop meets a finished job | One outcome. Capacity is released once. |
| A result from a closed attempt, or after ring membership ended | Recorded and not used |
| A freeze during live work | No new launch and no first redemption. Results, stops and health reports still arrive. |
| A caller without access asks about a job | A refusal that does not say whether the job exists |
| Each wrong mode, identity, key, database or limit in the settings | The service does not start and names the setting |

Starts and releases of input are counted by an observer that the service cannot influence.
A required test that is skipped or does not finish counts as failed.

The test kit also holds one **deliberately broken version** for each group of tests. Each
breaks one rule and names the test that must notice. This shows that the tests can fail.

The result format of the test kit stays simple enough to be turned into the receipts of
codeXfactory's QA Framework later. Nothing for that is built here.

### 9. Offer a smaller first version

The roadmap asks for a small first version with seven pass conditions. This change has grown
beyond that, because the review followed every rule into its rare cases. The owner can choose.

| Choice | The MVP holds | A following step holds |
| --- | --- | --- |
| **A. All of it** | Every requirement here | Nothing |
| **B. Split it** | The seven roadmap conditions and what they strictly need | The parts listed below |

With choice B these parts move to the following step. Until then the service takes the safe
side, and nothing here allows a second start.

| Part that moves | What the MVP does without it |
| --- | --- |
| Noticing a restored database, and the freeze after it | The service runs on a throwaway database for one test run. Restoring one is not supported, and the documents say so. |
| Settling a held attempt, and the way in for decisions | A held attempt stays held, and so does its capacity, until the test run ends. |
| A new approval that joins an existing job | It is refused. |
| Deciding a missing isolation level | The job is refused. |
| Taking a machine out of service, and the operator's freeze | Neither is offered. |
| A second launcher | One launcher, which can still repeat and stay silent in a test |

These stay in the MVP even with choice B, because a second start would be possible or a source
rule would be broken without them: one job for each job ID, the claim, current authority,
eligibility, the sign-out by the factory, holding an uncertain attempt, and a stop that ends
the job.

Choice B is suggested. The requirements are written and reviewed either way, so the second
part can follow without new design work. If the owner chooses it, this change is split in two
before it is ratified.

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Wait for the shared formats and stand-ins from openXfactory | The drafts are not ratified and the formats are not started. Nothing could be built or learned until then. |
| Write the request and permit formats here for good | Callers and machines rely on them, so the ratified layout puts them in openXfactory. |
| SQLite in place of PostgreSQL | Simpler to install, with one file and no server. Several programs may use it, but only one can write at a time, and it has no built-in way to keep a second copy ready. The owner may prefer it for small installations. |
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
| Is all of this in the MVP, or is it split? | Split it, as [decision 9](#9-offer-a-smaller-first-version) shows. |
| Is the MVP a numbered release? The testing rules allow one only when openXfactory's minimum list has service cases, and it has none. | Treat it as a milestone without a release until the list has them. |
| PostgreSQL or SQLite? | PostgreSQL, for the reasons in decision 4. This is the owner's choice. |
| May the service be built before the three draft rules are ratified? | Yes, for standalone tests only, as proposed here. |
| May development versions use omniGate's own stand-ins until openXfactory publishes the shared ones? | Yes. This is an exception to a ratified rule, so it needs the owner. No numbered release may rely on them. |
| How is the first numbered release of the ring rules kept apart from the service? | Cut it from the commit before the service merges. The testing rules ask much more of a release that can start as a service. |
| Is the roadmap changed so that the four open rules no longer come first? | Yes, as decision 6 proposes. |
| Where does the machine-side program live? | Not decided here. The roadmap's first real machine needs the answer. |
| Who writes the service cases of the minimum list? | openXfactory, as the ratified plan says. The tests in decision 8 are offered as their first draft. |
