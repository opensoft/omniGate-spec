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

A **machine** is what the drafts call an omniNode. A **worker copy** is one installed copy of
a worker on one machine, with the worker's ID and its own copy number. An **executor** is the
program on a machine that runs the work, such as openBot. The **choice** is what the machine
side selects for one attempt: a worker, its version, one worker copy and one executor.

## Goals / Non-Goals

**Goals.** Build the first service so that it can be tested alone. Make the steps that
prevent a second start real from the first day: receipts, one open attempt, one permit, and
records that survive a restart. Keep everything that a later version needs to add outside
the parts that would then have to change.

**Not in this change.** Real work, a combination test, agents and models, keys, sandboxes,
node maintenance, record lookups, governed hosts and clearing, the installer, and GitHub
Actions. None of the source rules is changed here. [Decision 9](#9-let-the-machine-side-choose-the-worker)
lists where this version differs from the three drafts.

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
| Host | The machine side | Ask for the next launch, show a permit with its choice, return a permit unused, report a start, report a result, prove an end or that nothing started, hand over its journal or report it lost, report health and its worker copies |
| Operator | The person who runs this copy | `workers`, `bindings`, `freeze` and its end, `outstanding`, reporting a restored database, confirming a completed comparison, allowing a returned job on a machine again, and taking a machine out of service or putting it back |
| Decision | Whoever approved the job, or a named deputy. The Foundry owner for a job that only agents approved, and for a missing isolation level. | Settle a held attempt, confirm a job after a recovery or decide a level, with a reason |

All four use HTTP with JSON. Each has its own check of who is calling. A caller never sees
a machine, worker or launcher name.

omniGate also calls out. Each of these goes through one small interface in the code, so
that a stand-in and the real part can be exchanged by settings alone.

| omniGate asks | For what |
| --- | --- |
| Approval service | The job's ID, the single claim on it, whether the approval is current and what digest it covers, who approved, whether that was a person or an agent, who the named deputy is, and a place to record the outcome |
| Factory's worker record | Which workers are qualified and approved for a command, signing a worker copy out to a machine, confirming that again, signing it in, and showing which sign-outs are open |
| Enrollment service | The binding of worker copies to machines, whether a lease is current, and whether a host proof is genuine |
| Evidence records | Escape test results, the signed setup of a machine and its ring qualification, each with the executors that it covers |
| Responsible domain | Its independent check of a result, and later whether it approves the use of that result |
| Ring records | Membership, the rings a machine has selected, the device plan, consent, device limits, and the sources, kinds of work and data that a ring permits |
| Launcher | `describe`, `launch`, `observe`, `cancel`, `list_owned` |
| Clock | The time. A test controls it. |

**Asking for the next launch is itself a launcher.** The drafts call it host pull. The service
offers it through the same launcher interface, and a machine receives only attempts that are
bound to that launcher. The tests use a second, pushing launcher as well.

**A health report is also how a machine learns that it must stop.** A machine that may only
connect outward has no other way to hear it. The answer says whether to go on, and carries a
new signed copy of the worker record when the factory has confirmed the sign-out again. Work
whose attempt is closed here is told to stop as well.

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
The owner allows own stand-ins until then, for development versions only. No numbered
release may rely on them.

### 4. Keep the records in PostgreSQL

The owner has settled that omniGate has its own database, and that it is PostgreSQL.

| Record | Holds |
| --- | --- |
| Receipt | The caller's scope, the operation ID and the digest of the request |
| Job | The approved request, its digest, its approval, the claim and its state |
| Attempt | Its number, ring, machine, launcher and state, and the accepted choice and its worker copy once there is one. After a recovery, also the lost attempts that it lists, each with its number, machine and worker copy. |
| Reservation | The capacity taken from the machine and the ring |
| Permit | Everything it binds, its expiry and the answer given at redemption |
| Choice | Each choice that a machine showed, its one-time value, and whether it was accepted or why not |
| Outcome | The reported result, the checks made on it and what was verified |
| Event | Every request, refusal and change, in order. Nothing is removed from it. |
| Outgoing message | Each call to another service that must be repeated until it is confirmed |

Four rules keep a second start impossible.

- **Write first, answer second.** A change is stored before its answer leaves. After a
  restart the service continues from its records and holds nothing in memory alone.
- **One step for placement.** Creating the attempt and reserving the capacity is one
  database transaction. Of two jobs that compete for the last place, one fails.
- **The database refuses what must not exist.** A second open attempt for a job, a second
  receipt for one operation ID, a second job with one job ID, a second attempt that takes one
  worker copy and a second redemption of a permit are each refused by the database itself,
  not only by the program.
- **Repeat outgoing calls from a list.** A sign-out, an end report or an outcome is stored
  with the change that causes it and sent until the other side confirms it. A launch request
  is not repeated after a possible delivery. The attempt then waits for the machine or for
  the permit's expiry.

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

The mark also misses one case. After a restore the change numbers start again from a lower
number, so an old backup can look newer than the mark. The database therefore holds the
recovery number too. When the two numbers differ, the service freezes. It writes a new number
outside the database first, so a crash in between leaves two different numbers and a freeze.

The freeze is stored as well. A restart does not end it. The operator ends it by confirming
the finished comparison. Some losses need more than a comparison.

- **A lost attempt** is listed under one held attempt of its job, also when the database still has
  that job. Only a decision closes this held attempt, because proof from one machine says nothing
  about another. Each listed attempt keeps its place until its own machine proves the end or the
  operator takes that machine out of service. Its worker copy also waits for the factory.
- **A job that is sent again during the freeze** creates no job. Otherwise it would look like a
  new one, and the comparison could miss that it ran before. The caller learns that the effect is
  unknown.
- **Work that lost a step** is stopped, even when it was going well. Its result could no longer be
  checked, so its approver decides.
- **A lost choice or sign-out** of an attempt that the database still has is handled the same way.
- **A lost stop or decision** leaves no trace anywhere, so each unfinished job waits until its
  approver confirms it. Until then it gets no new attempt and no verified result. The approver sees what the comparison found.
- **A lost note that a machine was out of service** leaves no trace either, so the operator
  confirms the state of each machine.
- **A journal that cannot be read** does not block the end of the freeze once its machine is out
  of service.

A restored database can forget that a permit was used. A permit from before a recovery
therefore never closes its attempt by expiring. A stop or a refused sign-out does not close it
either. The attempt is held until the machine's journal or a decision settles it.

PostgreSQL is used for tests and for real use alike. The testing rules say that only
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

The ring rules' code also compares one worker name in an attempt with the name in the
machine's lease, before it reserves anything. No worker is chosen at that moment. The service
therefore gives the machine's own name in both places and checks the chosen worker itself. The
ratified rule text says nothing about a worker, so this changes no rule. The trial covers it.

Two ratified ring rules shape a result and the end of an attempt. The responsible domain has to
check a result independently before it is accepted, so a stand-in gives that answer. Capacity may
not serve another ring while it is unproven that nothing of the last attempt remains, so the
proof of an end has to show that.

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
| Two jobs and one fitting worker copy on a machine with room for both | One is placed there. The other one follows once the copy is free. |
| A machine with missing or old evidence, or one that reports no fitting worker copy | No reservation |
| A normal job on a machine with three copies of one worker | One accepted choice, one sign-out, one start |
| Three jobs at once, on two machines, each with its own copy of one worker | Three accepted choices and three starts |
| A worker copy after its job ended and was signed in | It can be chosen again |
| An executor that is listed but was not tested on this machine | The choice is refused. No release of input. |
| A choice for a closed attempt, and a refused choice sent again | Refused. No sign-out, and no choice used up. |
| A chosen worker that is unqualified or unapproved, a copy bound to another machine or reported by two, or an unlisted executor | The choice is refused each time. No release of input. |
| Two attempts choose one worker copy | One choice is accepted |
| A choice of a worker copy whose earlier work is not proven to have ended | Refused, also after a decision closed that attempt |
| A chosen worker whose profile is not the one in the permit | Refused. No release of input. |
| A stop or a refused sign-out for a permit from before a recovery | The attempt is held and its capacity stays reserved |
| A machine chooses again after a refusal, then too often, then after an accepted choice | Checked, then refused, then refused |
| The factory refuses, stays silent, or the job is cancelled or the permit expires meanwhile | No release of input. The reservation is released once, and only after a refusal, the cancellation or the expiry. |
| The factory answers after the attempt closed | No release of input. The worker copy is signed in once. |
| A machine returns a permit because no worker fits, uses up its choices, or chooses a copy that the factory refuses | The attempt closes as never started. The job goes to another machine and never back to an unchanged one. |
| Approval withdrawn, a stop requested or evidence ended just before the start | No release of input and no start |
| A permit that is reused, expired or shown by another machine | Refused each time and recorded. No further start. |
| The answer to a redemption is lost | The same answer and the same choice again until the permit expires. One start at most. |
| The same, but a decision closed the attempt or the machine was out of service meanwhile | The repeat gets no input and is told to stop. No start on that machine. |
| The same, and the machine proves that nothing arrived and that it closed the attempt | The attempt closes as never started. A further attempt may follow. |
| The same, but the machine has not closed the attempt, and the answer then arrives late | No further attempt. One start at most. |
| A machine that received the input and refused it | Its place is free. The attempt waits for a decision. |
| A redeemed permit with no report of a start, on a machine that still answers | Held after the start deadline |
| The same one-time value with another choice | Refused and recorded |
| A restart at each step of a job, also between the choice and the input | The job continues with the same choice. One start at most. |
| A database from before a redemption, then a restart | Frozen both times. The old permit is refused, its expiry frees nothing and the job is held. |
| A database from before a stop | The stopped job does not start until its approver confirms it |
| A database that has the job and lost its attempt, or has the attempt and lost its choice | One held attempt. No second start, and the worker copy stays blocked. |
| A database with attempt 1 of a job while attempt 2 runs on another machine | Proof from the first machine closes nothing. No second start. |
| A job sent again during a freeze after a recovery | No job is created, and the answer is that the effect is unknown. The comparison finds the job by its claim. |
| A result that arrives during that freeze, or after a lost decision | Recorded, and not verified before the approver confirms the job |
| A stopped job whose machine proves the end without a result | The attempt closes with no decision |
| Several lost jobs that used one place and one worker copy | The comparison can be completed. Only work without a proven end keeps its place. |
| A backup from before an earlier recovery whose last number is above the mark | Frozen again |
| A machine without its journal, or one whose out-of-service note is lost | The freeze ends only after the operator has settled that machine |
| A launcher delivers twice, or stays silent | One start at most, and no launcher gets the attempt again |
| A machine cut off after its redemption | The attempt is held and its capacity stays reserved. The alert repeats. |
| A machine that was taken out of service comes back with work still running, or a machine still works on a closed attempt | It is told to stop and gets nothing new |
| A machine cannot show that nothing of an attempt remains | Its capacity and worker copy stay taken |
| A private job offered to a community ring | Refused before anything is reserved |
| A held attempt is settled by the operator, then by the approver | Refused, then closed. No further attempt without a new approval. |
| The approval is withdrawn during the work | The next contact says stop. No further input. |
| A stop meets a finished job | One outcome. Capacity is released once. |
| A result from a closed attempt, or after ring membership ended | Recorded and not used |
| A result that the responsible domain has not checked, or rejects, also after a stop | Not verified. The attempt is held, and a rejected result of a stopped job closes it. |
| A freeze during live work | No new launch and no first redemption. Results, stops and health reports still arrive. |
| A caller without access asks about a job | A refusal that does not say whether the job exists |
| Each wrong mode, identity, key, database or limit in the settings | The service does not start and names the setting |

Starts and releases of input are counted by an observer that the service cannot influence.
A required test that is skipped or does not finish counts as failed.

The test kit also holds one **deliberately broken version** for each group of tests. Each
breaks one rule and names the test that must notice. This shows that the tests can fail.

The result format of the test kit stays simple enough to be turned into the receipts of
codeXfactory's QA Framework later. Nothing for that is built here.

### 9. Let the machine side choose the worker

The owner asked for this on December 29, 2026. omniGate chooses the machine and sends the job
to that machine only, so one machine side holds the only copy of the job. That machine side
chooses the worker: a free worker copy on its own machine and an executor. omniGate keeps the
last word, because it checks the choice and releases no input before the factory has signed
that worker copy out.

A job now takes these steps.

1. **Place.** omniGate picks an eligible machine and reserves a place on the machine and the
   ring. A machine's report of its worker copies is a hint for this step.
2. **Permit.** omniGate issues the permit. It names the machine and no worker.
3. **Choose.** The machine side shows the permit with its choice and a one-time value.
4. **Check.** omniGate checks the worker's qualification and approval, that its profile is the
   one in the permit, the binding of that worker copy to this machine, that the copy is free,
   that the executor is listed and that it was tested on this machine. It
   stores an accepted choice. A refused choice changes nothing, and the machine may choose
   again a limited number of times.
5. **Sign out.** omniGate asks the factory to sign the worker copy out. This request is stored
   together with the accepted choice.
6. **Release.** After the sign-out, omniGate checks everything again and releases the input.
   Only now is the permit redeemed.

**Why one start still holds.** The permit is single-use and names one machine. The choice is
stored before any answer leaves, and an accepted choice never changes. A repeat with the same
one-time value gets the same answer, and the same value with another choice is refused. The
database refuses a second open attempt for a job and a second use of a worker copy. A restart
continues from the stored choice.

**A worker copy stays taken until its work is proven to have ended.** A decision can close an
attempt while its work may still run. The worker copy then stays taken. When the operator has
taken a lost machine out of service, its copies stay taken until it was checked and put back.

**"I received nothing" is not enough.** An answer can be slow and not lost. A machine therefore
proves that nothing started only when it has also closed the attempt in its journal. It then
refuses the input if it still arrives.

**Input goes only to an open attempt.** A machine may repeat a redemption whose answer was lost.
When a decision has closed the attempt meanwhile, the repeat gets nothing, because the job may
already run elsewhere.

**When nothing was released, the attempt can close cleanly.** Until step 6 no input has left
omniGate. A refused sign-out, a cancellation, an expired permit or a returned permit therefore
closes the attempt as never started. Each one is reported to the factory until it confirms, so
a sign-out that arrives late is signed in again.

**A job does not go back and forth.** A machine with no fitting worker returns the permit with
its proof. The job does not go back to that machine until its report of worker copies has
changed, a worker copy there has become free, or the operator allows it. The same holds when the
machine used up its choices or the factory refused its choice.

**The executor is recorded and widens nothing.** This version still runs one fixed command
with no agent. The settings list the executors of each kind of host. The machine's escape tests
must have covered the chosen one in exactly that version, because a pass counts only for what was
tested. A result must name the accepted executor. The machine side applies the safety limits to every executor. That is a
rule for the machine side and is not tested by this service.

**The identity of a worker.** The worker rules give the worker's record to a service of the
factory that is separate from omniGate, and this version keeps that. omniGate stores the
worker's ID, version and copy number with each attempt, so it can always say which worker did a
job. A copy brings back nothing that it learned.

**Differences from the draft source rules.** These rows quote the drafts for the eight exceptions
in the requirement "The source rules come first". They apply in the standalone test mode only,
and they count only once the owner has ratified this change. They touch all three drafts and no
ratified text. No draft is edited here.

| No. | Draft rule | Where | This version |
| --- | --- | --- | --- |
| 1 | "omniGate SHALL choose the worker for each attempt", and a launcher or runtime may not "choose, change or suggest a binding worker choice" | Working rules, "Placement and capacity belong to omniGate" | omniGate chooses the machine. The machine side chooses the worker, and omniGate checks the choice. |
| 2 | omniGate "SHALL issue no permit without that check-out". While the factory is silent, "no check-out and no permit exist". | Working rules, the same requirement, and the worker rules, "Check-out and check-in of a worker" | The permit is issued first. No input is released without the sign-out. |
| 3 | "A factory worker SHALL have at most one active node binding", and claims from two hosts block "that worker". Placements respect "both the worker limit and the shared host limit". The factory signs out "one active copy of a worker at a time". "Several active copies of one worker are outside this version. They need a later decision on merging lessons and sharing limits." | Working rules, "Scoped worker location and availability" and "Placement and capacity belong to omniGate", and the worker rules, "Check-out and check-in of a worker" | A worker may have several copies, on one machine and on several. Each copy has its own number, binding and sign-out and does one job at a time. A conflict blocks the copy. No limit counts all copies of a worker together. |
| 4 | The permit binds the "factory worker reference", the "binding revision" and the "check-out and worker version" | Shared rules, "Host-redeemed start permit" | The permit leaves these open. They are stored with the attempt after the choice, before any input is released. |
| 5 | For a worker without current evidence, "omniGate excludes the worker before reserving capacity or releasing inputs" | Worker rules, "A worker claims an unverified skill" | The machine's report is checked before the reservation, and the chosen worker after it. No input is released to an unfit worker. |
| 6 | An attempt stays open until, among others, "a cancellation before any permit was issued" closes it | Shared rules, "One open attempt per job" | The permit now comes before the sign-out. A stop closes the attempt as never started also after the permit, as long as the factory has not answered. No input was released. |
| 7 | The end report carries "references to any proposals that the worker returned", and "The check-in SHALL carry proposals" | Working rules, "Placement and capacity belong to omniGate", and the worker rules, "Check-out and check-in of a worker" | Nothing that a copy learned comes back, so the report names no proposal. |
| 8 | The recovery number "rises when omniGate or a host may have lost records, so that older permits stop working". After "a restore, failover or journal loss that may have removed records, the affected service SHALL start frozen". | Shared rules, "Purpose", and the working rules, "Recovery from lost or restored records" | When only one machine lost its journal, that machine leaves service until it was checked, and its earlier permits are refused. omniGate does not freeze and the number does not rise, because both would stop every other machine too. |

One further point is not a difference in this version. The working rules place the action
checks, the key use and the sandbox in openBot. The owner wants the machine side to apply the
safety limits to every executor. This service runs no agent, so nothing here depends on it.
The drafts will need that change before agent work.

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Wait for the shared formats and stand-ins from openXfactory | The drafts are not ratified and the formats are not started. Nothing could be built or learned until then. |
| Write the request and permit formats here for good | Callers and machines rely on them, so the ratified layout puts them in openXfactory. |
| SQLite in place of PostgreSQL | Simpler to install, with one file and no server. Several programs may use it, but only one can write at a time, and it has no built-in way to keep a second copy ready. |
| Split this change into a smaller first version and a following step | Offered to the owner, who chose to keep all of it in the first version. |
| SQLite for tests and PostgreSQL for real use | The tests would not cover the database that real work uses. |
| Offer all three modes from the start | Two of them need real approvals or real machines, and a mistake there could start real work. |
| Agent work in the first service | It needs openBot, a key broker and a spending balance. The drafts also start with a fixed command. |
| A separate package for the service | The service uses the ring rules, and one package gives one version and one release. |
| Keep omniGate's choice of the worker in the first version and change it later | It follows the drafts as they stand. The owner asked for the other model, and a later change would rewrite placement, the permit and the redemption after they were built. |
| Let the machine side choose and tell omniGate afterwards | Nothing could then refuse a second use of one worker copy before the work starts. |

## Risks / Trade-offs

| Risk | How it is limited |
| --- | --- |
| The drafts change before they are ratified | The revisions are recorded here. A changed rule becomes a change to this service before any other mode is offered. |
| A provisional format stays in use | Its version says `provisional`, the service starts only for standalone tests, and it is removed in the change that adopts the shared format. |
| Own stand-ins behave unlike the shared ones | They are replaced by the shared package when it exists. Until then a pass counts for this service alone. |
| A standalone pass is taken as proof for real use | The testing rules already say it is not. This version cannot start for real work. |
| The tests need a database server | It is a throwaway one on the same machine. No outside connection is used. |
| The first service is too small to be useful | It is the base for the roadmap's next stages. Each added kind of job is its own change. |

## Decided by the owner

Brett Heap answered these in the working session on December 29, 2026 (Pacific time). They are
not yet a ratification of this change.

| Question | Answer |
| --- | --- |
| Is all of this in the first version, v0.0.2, or is it split? | All of it |
| PostgreSQL or SQLite? | PostgreSQL |
| May the service be built before the draft rules are ratified? | Yes, for standalone tests only |
| May development versions use omniGate's own stand-ins until openXfactory publishes the shared ones? | Yes. No numbered release may rely on them. |
| Is v0.0.2 a numbered release? | No, a milestone until openXfactory's minimum list has service cases |

## Asked for by the owner, not yet approved

Brett Heap said these on December 29, 2026 (Pacific time), in another working session. Decision
9 and the changed requirements follow them. He has not reviewed this text.

| Subject | What he asked for |
| --- | --- |
| Who picks | omniGate picks the machine, and the machine side picks the worker. |
| One machine | A job goes to one machine, so one machine side holds the only copy of it. That machine side also picks the executor, such as openBot or Claude. |
| Several copies | A machine may hold several copies of one worker, and several machines may do so. The machine side picks one of them, or another worker. |
| Safety limits | The machine side applies the safety limits to every executor. |
| Identity | omniGate holds the identity of a worker. Early releases bring back nothing that a copy learned. |

## Open Questions

| Question | Suggested answer |
| --- | --- |
| May a repeated redemption release no input once the approval or lease has ended, a decision has closed the attempt, or any other check of a redemption fails? A draft source rule promises the same answer to a repeat. | Yes, the stricter reading |
| How is the first numbered release of the ring rules kept apart from the service? | Cut it from the commit before the service merges. The testing rules ask much more of a release that can start as a service. |
| Is the roadmap changed so that the four open rules no longer come first? | Yes, as decision 6 proposes. |
| Where does the machine-side program live? | Not decided here. The roadmap's first real machine needs the answer. |
| May omniGate differ from the three drafts in the eight places that decision 9 lists? | Yes, for standalone tests. The drafts are then changed in openXfactory and openXfoundry-spec before any other mode. |
| When no worker on a machine fits, does the job go to another machine? | Yes, as decision 9 says. The owner has not confirmed this. |
| How often may a machine choose again after a refused choice? | Three times, as a setting that a factory may lower. |
| Does each worker copy get its own copy number? | Yes. A result then shows which copy did the job, and two machines that report one copy can be told apart. |
| Does a worker copy run one job at a time, and stay taken until its work is proven to have ended? | Yes |
| Does omniGate check the executor against a list in the settings, and against what was tested on the machine? | Yes, by version and digest. An executor that was not tested there is refused. |
| Does "omniGate holds the identity of a worker" mean more than storing its ID, version and copy number with each attempt? | Not in this version. The factory keeps the worker's record, as the worker rules say. |
| Is there a limit on how many copies of one worker may work at once? | Not in this version. The worker rules leave that to a later decision. |
| Who writes the service cases of the minimum list? | openXfactory, as the ratified plan says. The tests in decision 8 are offered as their first draft. |
