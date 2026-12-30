## Purpose

Say what the first omniGate service does, what it refuses and how it is tested alone.

The **source rules** are the texts that the [design](../../design.md#context) lists, each at
its recorded revision. An attempt, a permit, a ring, a sign-out and the isolation levels mean
what the source rules say. **Never started** means that no input was released and no work
began. A **held** attempt is one whose outcome is uncertain. A **journal** is a machine's own
record of what it started and ended. A job **has ended** after a verified result, also when the
command failed, after a stop, or after a decision that it may not run again. Running the same
work again then needs a new job.

The **machine side** is the program on each machine, which the drafts call omniManager. A
**worker copy** is one installed copy of a worker on one machine. It has the worker's ID and its
own copy number. An **executor** is the program on a machine that runs the work, such as
openBot. The **choice** is what the machine side selects for one attempt: a worker, its version,
one worker copy and one executor. A permit is **redeemed** when the service has stored the
sign-out and the release of input for it. An accepted choice alone does not redeem it.

**Current authority** means that all of these hold at the moment of the check:

- the approval is current and covers the job, and no stop was requested
- ring membership, the owner's selection of the ring on that machine and the consent to run work are current
- the ring permits the job's source and kind of work, and the job's data is released for that ring
- the machine's lease is current and, once a choice is accepted, so is the binding of the chosen worker copy to that machine

## ADDED Requirements

### Requirement: The source rules come first

The service SHALL follow the source rules at their recorded revisions. When a rule here and a
source rule disagree, the source rule SHALL apply, and the service SHALL record the
difference for the Foundry owner. A rule here that is stricter and keeps every limit of the
source rules is not a disagreement. The service SHALL NOT be offered for any mode other than
the standalone test while a source rule is not ratified.

The differences that the [design](../../design.md#9-let-the-machine-side-choose-the-worker)
lists as approved by the owner are exceptions. There the rule here SHALL apply, in the
standalone test mode only, and the service SHALL record each one for the Foundry owner.

#### Scenario: A rule here would allow more
- **WHEN** a rule here would allow something that a source rule refuses
- **THEN** the service refuses it and records the difference for the Foundry owner

#### Scenario: A listed exception applies
- **WHEN** the machine side shows its choice of a worker, which a draft source rule gives to omniGate
- **THEN** the service follows the rule here, because the design lists that difference as approved by the owner

### Requirement: The first service starts for standalone tests only

The service SHALL read its mode from its settings at start and SHALL NOT change it while it
runs. This version SHALL start only in the standalone test mode. In any other mode it SHALL
refuse to start and SHALL name the setting. The mode SHALL appear in every permit and record.

#### Scenario: The settings ask for real work
- **WHEN** the service is started with the mode for real work or for a combination test
- **THEN** it does not start and says that this version does not offer that mode

### Requirement: Every part proves that it belongs to the test run

Every part that the service talks to SHALL prove an identity that was issued for that one
test run. The service SHALL refuse to start while its settings name a part without that
identity, and SHALL NOT use an answer from such a part.

#### Scenario: A test names a real service
- **WHEN** the settings name a part that has no identity from this test run
- **THEN** the service does not start and names the setting

#### Scenario: A part from another test answers
- **WHEN** a part with an identity from another test run answers while the service runs
- **THEN** the service does not use the answer, and nothing starts because of it

### Requirement: Keys and records belong to one test run

The service SHALL create its own signing keys at the first start of a test run and SHALL keep
them for later starts in that run. It SHALL refuse a signing key that its settings supply. It
SHALL bind an empty database to the test run at the first start, and SHALL refuse to start on
a database that belongs to another run or holds records that name no run.

#### Scenario: A test is given a key
- **WHEN** the settings supply a signing key
- **THEN** the service does not start

#### Scenario: The service restarts within a run
- **WHEN** the service starts again in the same test run and a machine shows a permit from before the restart
- **THEN** the service can check that permit with the same key

#### Scenario: The database belongs to something else
- **WHEN** the settings name a database from another test run or one with other records
- **THEN** the service does not start, names the setting and changes nothing in that database

### Requirement: The first service runs one kind of job

The service SHALL accept only an ordinary job that runs one fixed command at the standard
class and at isolation level 1, on a host outside the governed estate. It SHALL refuse every
other kind before it reserves capacity, and the refusal SHALL name what is not supported. A
request SHALL name its version and each need that it has. The service SHALL refuse a version
or a need that it does not know.

#### Scenario: A job asks for an agent
- **WHEN** a request names an agent, a model, a provider or a key reference
- **THEN** the service refuses it before it reserves capacity and names the unsupported need

#### Scenario: A request names who runs it
- **WHEN** a request names a worker, a worker copy, an executor or a machine
- **THEN** the service refuses it before it reserves capacity and names the unsupported need

#### Scenario: A job is of another kind
- **WHEN** a request is for a test attempt, a privileged sandbox, node maintenance, a record lookup, a governed host or a host with a temporary host record
- **THEN** the service refuses it before it reserves capacity and names what is not supported

#### Scenario: A job states a need that has no rule yet
- **WHEN** a request states an urgency, a place where its data must stay or a need for special hardware
- **THEN** the service refuses it as unsupported and reserves nothing

#### Scenario: A job would change an outside service
- **WHEN** a request asks for a change to an outside service
- **THEN** the service refuses it

### Requirement: The service sets the isolation level

The service SHALL set the isolation level itself, with the rules that the Foundry owner
approved, from the job's rights, the origin of its code, its data, its network access and its
credentials. It SHALL NOT take a level from the request. A job that needs level 2 or 3 SHALL
be refused as unsupported. When a fact is missing or no rule fits, the job SHALL wait without
a reservation until the Foundry owner decides the level of that job or the job is stopped. The
decision SHALL be recorded and SHALL cover only the digest of that job.

#### Scenario: A request claims a lower level
- **WHEN** a request claims level 1 and its facts show administrator rights, protected data or the open internet
- **THEN** the service refuses it as unsupported and reserves nothing

#### Scenario: A fact is missing
- **WHEN** a request does not say where its code comes from
- **THEN** the job waits, nothing is reserved and an operator can see the reason

#### Scenario: The Foundry owner decides a level
- **WHEN** a job waits for a level and the Foundry owner decides level 1 for its digest
- **THEN** that job may be placed at level 1, and the approved rules stay unchanged

### Requirement: A job names one ring that its approval covers

A request SHALL name exactly one ring, in a field that the job's approval covers. The service
SHALL refuse a job whose ring is missing, named more than once, named outside that field or
selected on no machine. It SHALL NOT place a job in another ring. A job whose ring is selected
on a machine MAY wait until such a machine can take it.

#### Scenario: A job names no usable ring
- **WHEN** a request names no ring, two rings or a ring that no machine has selected
- **THEN** the service refuses it before it reserves capacity

#### Scenario: The ring stands in a descriptive field
- **WHEN** the ring is named only in a part of the request that the approval does not cover
- **THEN** the service refuses the job

#### Scenario: Every machine of the ring is busy
- **WHEN** a machine has selected the ring and has no capacity left
- **THEN** the job waits and no other ring receives it

### Requirement: One approved job is one job here

The service SHALL identify a job by the job ID of the approval service, and the database
itself SHALL refuse a second job with that ID. Before it reserves anything, the service SHALL
check that the approval is current and covers the digest of the request, and SHALL hold the
approval service's single claim on the job. It SHALL refuse an approval that an agent or
automated client gave for its own request.

#### Scenario: One approved job is submitted twice under different IDs
- **WHEN** the same approved job arrives with a new operation ID or from another caller
- **THEN** no second job and no second attempt exist, and the caller is told so within its rights

#### Scenario: The approval does not cover the request
- **WHEN** the approval is missing, withdrawn or names another digest
- **THEN** the service refuses the job and reserves nothing

#### Scenario: The claim cannot be confirmed
- **WHEN** the approval service does not answer the request for the claim
- **THEN** nothing is reserved and the same request for the claim is repeated

### Requirement: A new approval joins the job that it is for

A new approval for a job that the service already has SHALL be added to that job and SHALL
NOT create another one. The service SHALL refuse it while an attempt of the job is open or
when the job has ended, and SHALL refuse it when the digest of the job differs.

#### Scenario: A new approval arrives while an attempt is held
- **WHEN** a caller submits a new approval for a job whose attempt is held, under a new operation ID
- **THEN** the service refuses it, and there is still one job with one open attempt

#### Scenario: A new approval arrives after a decision
- **WHEN** a recorded decision has closed the attempt and allowed the job to run again, and a new approval for the same job arrives
- **THEN** the approval is added to that job, and one further attempt with a higher number may follow

### Requirement: A repeated request gets its first answer

The service SHALL bind each submission to the caller's scope, an operation ID and the digest
of the request. An identical repeat from an authorized caller SHALL return the first receipt.
Changed content under the same operation ID SHALL conflict.

#### Scenario: The answer to a submission is lost
- **WHEN** a caller sends the same request again with the same operation ID
- **THEN** the caller gets the first receipt and there is still one job

#### Scenario: The content changes under one operation ID
- **WHEN** a caller sends different content with an operation ID that was used before
- **THEN** the service answers with a conflict and creates no job

### Requirement: Callers see only what they may see

The service SHALL check who is calling and what that caller may see on every operation,
including a repeat and a read. A caller SHALL see no name of a machine, worker, worker copy,
executor or launcher.
Every unsuccessful answer SHALL say whether the request was refused, had no effect and may be
sent again, or has an unknown effect.

#### Scenario: A caller without access asks about a job
- **WHEN** a caller that may not see a job asks for its status, its evidence or its receipt
- **THEN** the service refuses without showing whether the job exists

#### Scenario: The effect is not known
- **WHEN** the service cannot tell whether a job has reached a machine
- **THEN** the answer has the unknown class and the job ID, and points to the status

#### Scenario: A caller asks what is offered
- **WHEN** a caller asks for the capabilities
- **THEN** the answer lists the operations, versions and limits, and names no machine, worker, worker copy, executor or launcher

### Requirement: Only an eligible machine gets a job

The service SHALL place a job only on a machine where all of these are current and agree:

- the machine's lease
- the machine's health report, no older than its limit
- the machine's report that it holds a free worker copy whose profile is qualified for the skill and the fixed command
- ring membership, the owner's selection of the ring, the device plan, and consent to install and to run work
- a setup from the publisher's signed release and a passed ring qualification for that profile
- escape test evidence for level 1 that covers the needed setup, including its network, and is at most 30 days old
- a ring that permits the job's source and kind of work, and a release of the job's data for that ring
- capacity on the machine and the ring

A machine's report of its worker copies SHALL count as a hint only. The check of the choice
SHALL decide whether a worker may do the job. In this version the stand-ins SHALL supply this
evidence ready-made. Missing, old or conflicting evidence SHALL exclude the machine, and an
operator SHALL be able to see why.

#### Scenario: A machine reports no fitting worker
- **WHEN** a machine's report shows no free worker copy with a qualified profile
- **THEN** that machine receives no job, and the job may wait for another machine of its ring

#### Scenario: Evidence is too old
- **WHEN** the health report has passed its limit or the escape test evidence is more than 30 days old
- **THEN** the machine receives no new job

#### Scenario: A private job is offered to another ring
- **WHEN** a job names private data that was not released for the ring, or comes from a source that the ring does not permit
- **THEN** the service refuses it before it reserves capacity, even when the machine belongs to both rings

#### Scenario: A ring requirement is missing
- **WHEN** consent, the device plan or the ring qualification is missing for a machine
- **THEN** the machine receives no job from that ring

### Requirement: Placement and reservation are one step

The service SHALL choose the machine and SHALL send the job to that machine only. It SHALL NOT
choose a worker, a worker copy or an executor. It SHALL create the attempt and reserve capacity
on the machine and the ring in one database transaction. The ring decision SHALL hold inside
that transaction. A job SHALL have at most one open attempt, and the database itself SHALL
refuse a second one. Attempt numbers within a job SHALL only go up.

#### Scenario: Two jobs compete for the last place
- **WHEN** two jobs are placed at the same time and capacity is left for one
- **THEN** one reservation succeeds, the other job waits, and the recorded use stays within every limit

#### Scenario: The program tries to open a second attempt
- **WHEN** a second open attempt for one job is written to the database directly
- **THEN** the database refuses it

#### Scenario: The service names no worker
- **WHEN** the service places a job
- **THEN** the attempt names one machine and no worker, worker copy or executor

### Requirement: The permit binds the attempt and leaves the choice open

The service SHALL issue one expiring, single-use permit for each attempt. It SHALL bind:

- the mode, the recovery number, the job and the attempt number
- the machine and the lease
- the skill, profile and policy references, the ring, the class and the isolation level
- the launcher, the input digests and the digest of the approved work order, which names the fixed command and every allowed action and address
- the start deadline, the run deadline and the offline limit, which SHALL be at most 60 minutes

The permit SHALL name no worker. It SHALL say that the worker, its version, the worker copy,
the executor, the sign-out and the binding revision are fixed at the redemption. The service
SHALL store them with the attempt before it releases any input. From then on they SHALL bind
the attempt as the fields of the permit do.

The other fields that the source rules list belong to agents, keys, spending and sandboxes.
The permit SHALL say that they are not used.

#### Scenario: A permit is issued
- **WHEN** the service issues a permit
- **THEN** every listed field has a value, the fields of the choice are marked as fixed at the redemption, and every unused field is marked as not used

#### Scenario: The work order changes after approval
- **WHEN** one allowed action, address or the command differs from the approved digest
- **THEN** nothing starts

### Requirement: The machine side chooses the worker

When a machine shows a permit, it SHALL show its choice with it. The service SHALL accept a
choice only when all of these hold:

- the factory's binding places that worker copy on this machine, and the binding revision is current
- no other machine reports the same worker copy
- the worker's profile is the one that the permit names
- the qualification of the worker's profile for the skill and the fixed command is current, and so is the factory's approval of that worker for it
- the worker copy is not taken by another attempt
- the settings list the executor for this kind of host, by version and digest

Several copies of one worker MAY be on one machine and on several machines, and each MAY run
its own job. The service SHALL store an accepted choice before it answers. An accepted choice
SHALL stay with the attempt and SHALL NOT change.

An accepted choice SHALL take the worker copy for that attempt, and the database itself SHALL
refuse a second attempt that takes it. The worker copy SHALL be free again only when the
attempt has closed, its capacity was released and the factory has confirmed the end of the
sign-out.

A refused choice SHALL release no input, SHALL reserve nothing and SHALL be recorded. The
machine MAY then show another choice with a new one-time value, until the permit expires and at
most as often as the settings allow. A repeat of a refused choice with its one-time value SHALL
get the same refusal and SHALL NOT count again.

While the machine waits after an accepted choice, it SHALL ask again with the same one-time
value and a new host proof. The service SHALL then check again and answer with the present
state. It SHALL refuse a new one-time value for that permit. Naming an executor SHALL NOT widen what this version runs:
the job stays one fixed command with no agent.

#### Scenario: A machine chooses a free copy
- **WHEN** a machine that holds three copies of a qualified worker shows one free copy and a listed executor
- **THEN** the service stores the choice with the attempt and asks the factory to sign that worker copy out

#### Scenario: The chosen worker is not qualified or not approved
- **WHEN** the qualification or the factory's approval of the chosen worker is missing, withdrawn, expired or for another command
- **THEN** the service refuses the choice, releases no input and records the refusal

#### Scenario: The chosen worker has another profile
- **WHEN** the chosen worker is qualified for the command under a profile that the permit does not name
- **THEN** the service refuses the choice, because the machine was checked for the profile in the permit

#### Scenario: The chosen copy belongs to another machine
- **WHEN** the choice names a worker copy that the factory's binding places on another machine, or under an older binding revision
- **THEN** the service refuses the choice and releases no input

#### Scenario: Two machines report one worker copy
- **WHEN** two machines report the same copy number of one worker
- **THEN** the service accepts no choice of that copy until the conflict is resolved, and the other copies of that worker stay usable

#### Scenario: One copy is chosen twice
- **WHEN** two attempts receive a choice of the same worker copy at the same time
- **THEN** one choice is accepted and the other is refused

#### Scenario: A decision leaves the work unproven
- **WHEN** a decision has closed an attempt, the machine has not proven that its work ended, and another attempt receives a choice of the same worker copy
- **THEN** the service refuses that choice

#### Scenario: The executor is not listed
- **WHEN** the choice names an executor, a version or a digest that the settings do not list for this kind of host
- **THEN** the service refuses the choice and releases no input

#### Scenario: A machine chooses again
- **WHEN** a choice was refused and the machine shows another one with a new one-time value before the permit expires
- **THEN** the service checks it as it checked the first

#### Scenario: A machine asks again while it waits
- **WHEN** a machine repeats its accepted choice with the same one-time value, first before and then after the factory has signed the worker copy out
- **THEN** it is first told to ask again, and it then gets the input once every check holds

#### Scenario: A machine has no choices left
- **WHEN** a machine has shown as many refused choices as the settings allow
- **THEN** the service refuses each further choice, and the attempt stays open until the permit expires or the machine returns it

#### Scenario: A machine changes an accepted choice
- **WHEN** a machine shows another worker, worker copy or executor after its choice was accepted
- **THEN** the service refuses it and records it, and the accepted choice stays

### Requirement: The factory signs the worker copy out before any input is released

The service SHALL release no input before the factory has signed the chosen worker copy out to
the machine. It SHALL store the request for the sign-out together with the accepted choice. A
saved copy of the worker record SHALL NOT count as a sign-out. While no answer arrives, the
service SHALL release no input, keep the attempt open, repeat the same request and tell the
machine to ask again with the same one-time value.

When the factory refuses, when the job is cancelled before an answer arrives, or when the
permit expires before an answer arrives, the service SHALL close the attempt as never started
and release its reservation once. It SHALL then report the end to the factory until the factory
confirms it. After a recovery, [the rule on unused
permits](#requirement-an-unused-permit-proves-nothing-after-a-recovery) SHALL apply.

#### Scenario: The factory refuses the sign-out
- **WHEN** the factory's record shows the worker copy signed out elsewhere
- **THEN** no input is released, the attempt closes as never started and the reservation is released once

#### Scenario: The factory does not answer
- **WHEN** no answer to a sign-out request arrives
- **THEN** no input is released, the attempt stays open, the same request is repeated and the machine is told to ask again

#### Scenario: A job is cancelled while the factory is silent
- **WHEN** a job is cancelled before the factory has answered
- **THEN** the attempt closes as never started, its reservation is released once and the end is reported to the factory until it confirms

#### Scenario: The permit expires while the factory is silent
- **WHEN** a permit passes its expiry after a choice was accepted and before the factory answered, and no recovery has happened since it was issued
- **THEN** the attempt closes as never started, its reservation is released once and the end is reported to the factory until it confirms

#### Scenario: The factory answers too late
- **WHEN** the factory signs the worker copy out after the attempt has closed
- **THEN** no input is released, and the worker copy is signed in once

### Requirement: A machine can return a permit unused

A machine that has no fitting worker copy SHALL be able to return the permit with its proof
that the work never started. The service SHALL then close the attempt as never started and
release its reservation once. When a sign-out was requested, it SHALL report the end to the
factory until the factory confirms it. The service SHALL refuse a return after it has released
input.

A further attempt MAY follow under [the rule on further
attempts](#requirement-a-further-attempt-needs-proof-or-a-new-approval). The service SHALL NOT
place the job again on a machine that returned it, used up its choices or chose a worker copy
that the factory refused, until that machine's report of its worker copies has changed. When
no other machine can take the job, the job SHALL wait.

#### Scenario: No worker on the machine fits
- **WHEN** a machine returns a permit with its proof that the work never started
- **THEN** the attempt closes as never started, its reservation is released once, and a further attempt may go to another machine

#### Scenario: A job does not go back and forth
- **WHEN** every machine of the ring has returned the job and none has changed its report
- **THEN** the job waits with no attempt, and an operator can see the reason

#### Scenario: The factory refuses and nothing changes
- **WHEN** the factory refused the sign-out and the machine still reports the same worker copies
- **THEN** the job is not placed on that machine again, and it goes to another machine of its ring or waits

#### Scenario: A return comes after the input
- **WHEN** a machine returns a permit after the service released input for it
- **THEN** the service refuses the return, and the rules for a redeemed permit apply

### Requirement: A redemption checks everything again

A machine SHALL show a permit with a short-lived host proof that names the host, the lease and
the permit, with a one-time value and with its choice. Before it releases any input, the
service SHALL check again that:

- current authority holds, and the lease names this machine
- the choice was accepted, and each check on it still holds
- the sign-out of the chosen worker copy is current
- the isolation evidence is current
- the reservation still stands

When a check fails, the service SHALL release no input and SHALL record the refusal. A lease
renewal that keeps the machine and the profile SHALL NOT invalidate a permit.

#### Scenario: The approval is withdrawn just before the start
- **WHEN** the approval is withdrawn after the launch and before the redemption
- **THEN** the redemption fails, no input is released, nothing starts and the refusal is recorded

#### Scenario: A stop is requested before the redemption
- **WHEN** a caller asks to stop a job after its permit was issued and before it is redeemed
- **THEN** the redemption fails, no input is released and nothing starts

#### Scenario: Evidence ends before the redemption
- **WHEN** consent, the lease, the qualification, the worker's approval, the binding of the worker copy or the isolation evidence ends after the permit was issued
- **THEN** the redemption fails, no input is released and nothing starts

#### Scenario: The host proof does not fit
- **WHEN** the host proof is missing, too old or names another host, lease or permit
- **THEN** the redemption fails and no input is released

### Requirement: One permit allows one start

The service SHALL refuse a permit that was redeemed before, has expired or is shown by
another machine, and SHALL record each such use. When the same machine repeats a redemption
with the same one-time value, before it reports a start and before the permit expires, the
service SHALL give the same answer, with the same choice. It SHALL refuse the same one-time
value with another choice and SHALL record it. It SHALL release no input to a repeat when
current authority no longer holds.

#### Scenario: A permit is used wrongly
- **WHEN** a permit is shown with a new one-time value after its redemption, after its expiry or by another machine
- **THEN** the service refuses it, releases no input and records the use

#### Scenario: The answer to a redemption is lost
- **WHEN** the same machine redeems again with the same one-time value before it reports a start and before the permit expires
- **THEN** it gets the same answer and one start at most is possible

#### Scenario: A repeat carries another choice
- **WHEN** the same machine repeats a one-time value with another worker, worker copy or executor
- **THEN** the service refuses it, releases no input and records the use

#### Scenario: A repeat comes too late
- **WHEN** the same machine repeats its redemption after the permit has expired
- **THEN** the service refuses it and releases no input, and the attempt stays open because it was redeemed

#### Scenario: Authority ends between a redemption and its repeat
- **WHEN** the lease, the approval, ring membership, the selection or consent ends, or a stop is requested, before the same machine repeats its redemption
- **THEN** the repeat releases no input and tells the machine to stop

### Requirement: Few things close an attempt

Only these SHALL close an attempt:

- a result that the service verified, also when the command itself failed
- the machine's proof that the work never started
- the machine's proof that the work ended, when a stop was requested
- a refused sign-out, or a stop before any permit was issued or before the factory has answered
- a permit that expired unused
- a recorded decision under [the rule on held attempts](#requirement-only-the-right-person-settles-a-held-attempt)

When a stop was requested, the proof that the work ended SHALL close the attempt even if its
result is refused. In every other case an attempt whose work has ended or cannot be reached SHALL be held.

#### Scenario: A permit expires unused
- **WHEN** a permit passes its expiry with no redemption and no recovery has happened since it was issued
- **THEN** the attempt closes as never started and its reservation is released once

#### Scenario: A result was refused
- **WHEN** the machine proves that the work ended, the service refused its result and no stop was requested
- **THEN** the attempt is held, its capacity is released once and no further attempt starts

### Requirement: An unused permit proves nothing after a recovery

An expired permit, a refused sign-out or a stop SHALL close an attempt as never started only
when no redemption is recorded, any permit was issued under the current recovery number and no
input was readable before a redemption. Otherwise the attempt SHALL be held. The machine's own
proof SHALL count as before.

#### Scenario: A permit from before a recovery expires
- **WHEN** a permit was issued before a recovery, passes its expiry and has no redemption on record
- **THEN** the attempt is held, its capacity stays reserved and no other attempt starts

#### Scenario: A job from before a recovery is stopped
- **WHEN** a permit was issued before a recovery, the restored database shows no answer from the factory, and the job is stopped or the factory now refuses
- **THEN** the attempt is held and its capacity stays reserved until the machine proves that the work ended or never started

### Requirement: A further attempt needs proof or a new approval

The service SHALL create a further attempt for a job only when no stop was requested and the
job has not ended. In addition, the earlier attempt SHALL be proven never to have received its
input, or a new approval SHALL have been added after that attempt closed. The service SHALL
make every admission and eligibility check again.

#### Scenario: A decision closes a redeemed attempt
- **WHEN** a recorded decision closes an attempt whose permit was redeemed
- **THEN** no further attempt starts under the earlier approval

#### Scenario: An attempt never started
- **WHEN** an attempt closed as never started, the approval is still current and no stop was requested
- **THEN** a further attempt may follow, with a higher number and new checks

### Requirement: Capacity is freed only by proof or by the operator

The service SHALL keep two questions apart: whether the work has ended, and whether the job
may close or run again. Once a permit was redeemed, or may have been, capacity SHALL be
released only when the machine proves that the work ended or never started, or when the
operator takes a lost machine out of service. This SHALL hold for a stopped job, a held
attempt and an attempt that a decision closed. Each reservation SHALL be released once.

A machine that is out of service SHALL receive no job, no redemption, no input and no new
signed copy of a worker record until it has been checked and the operator has put it back. At
each contact the service SHALL tell it to stop any work that it still runs.

#### Scenario: The machine is cut off after the redemption
- **WHEN** a permit was redeemed and neither the machine nor its launcher answers
- **THEN** the attempt is held, its capacity stays reserved and no second attempt starts

#### Scenario: The work has ended but nobody has decided
- **WHEN** the machine proves that the work of a held attempt has ended
- **THEN** its capacity is released once and the job neither closes nor runs again

#### Scenario: Proof arrives after the decision
- **WHEN** a decision has closed an attempt and the machine later proves that its work ended
- **THEN** the capacity of that attempt is released once and nothing else changes

#### Scenario: A lost machine comes back
- **WHEN** a machine that the operator took out of service makes contact again
- **THEN** its reports are recorded, it is told to stop work that still runs, and it receives no job, no redemption and no input until it has been checked and put back

### Requirement: Only the right person settles a held attempt

Only the person who approved the job, or a deputy that this person named, SHALL decide
whether a held attempt may close and whether the job may run again. For a job that only agents
approved, the Foundry owner SHALL decide while the xFactory Foremen are not in service. The
service SHALL check who decides against the approval service's record. Being the operator or
the requester SHALL give nobody the right to decide, and SHALL NOT take it from a person who
has it. An agent or automated client SHALL NOT decide. Passing time SHALL repeat an alert and
SHALL do nothing else.

#### Scenario: The wrong person decides
- **WHEN** an operator or a requester who neither approved the job nor is a named deputy tries to settle a held attempt
- **THEN** the service refuses and the attempt stays held

#### Scenario: One person has several roles
- **WHEN** the person who approved the job is also its requester and the operator
- **THEN** this person may settle the held attempt, and the record names the role as approver

#### Scenario: The approver decides
- **WHEN** the approver records a decision and a reason and the machine has proven nothing
- **THEN** the attempt closes with its uncertainty on record and its capacity stays reserved

#### Scenario: Nobody answers
- **WHEN** an attempt stays held past its alert time
- **THEN** the alert is repeated and nothing else changes

### Requirement: Records are stored before an answer leaves

The service SHALL store each change before it sends the answer. After a restart it SHALL
continue from its records and SHALL rely on nothing that was held in memory alone. It SHALL
store each call that another service must receive together with the change that causes it, and
SHALL repeat that call until it is confirmed.

#### Scenario: The service restarts during a job
- **WHEN** the service stops and starts again at any step between the submission and the recorded result
- **THEN** the job continues from its records and one start at most is seen

#### Scenario: The service restarts between the choice and the input
- **WHEN** the service stops after it stored an accepted choice and before it released input, and starts again
- **THEN** the attempt has the same choice, the same sign-out request is repeated and input is released once at most

### Requirement: The service notices a restored database

The service SHALL write its changes in one order and SHALL number them in the order in which
they become final. It SHALL keep a recovery number and a mark with the number of the last
change outside the database and its backups. It SHALL move the mark before any answer or
outgoing call for that change leaves.

The service SHALL freeze and raise the recovery number when the database is older than the
mark, when the mark is missing for a database that holds records, or when the operator reports
a restore. When the recovery number itself is missing, it SHALL NOT start. A plain restart
SHALL NOT raise the number.

#### Scenario: The database is restored to an earlier time
- **WHEN** the service starts with a database from before a permit was redeemed
- **THEN** it starts frozen, the recovery number goes up, the earlier permit is refused and the job is held until it is accounted for

#### Scenario: The mark was restored too
- **WHEN** the database and the mark were restored together and the operator reports the restore
- **THEN** the service freezes and raises the recovery number

#### Scenario: Two changes become final at nearly the same time
- **WHEN** two changes are made at once and the database is restored to a point between them
- **THEN** the database is older than the mark and the service freezes

#### Scenario: A plain restart
- **WHEN** the service starts again, was not frozen, and the database is as new as the mark or newer
- **THEN** it does not freeze, and earlier permits keep their value

### Requirement: A freeze after a recovery lasts until everything is accounted for

The service SHALL store such a freeze, and a restart SHALL NOT end it. While it lasts, the
service SHALL launch nothing and accept no redemption. It SHALL refuse every permit with a
lower recovery number at any time. The service SHALL compare its records with the machines'
journals and the approval service, and SHALL hold every job that it cannot account for.

For a job that a claim or a journal shows and the database has lost, the service SHALL create
a held attempt that is marked as reconstructed. Its number SHALL be higher than any number
that a journal shows for that job, and it SHALL reserve capacity on each machine that a
journal names. The service SHALL accept no choice of a worker copy that such a journal names
until that attempt has closed and its capacity was released. The rules on held attempts then
apply.

The comparison SHALL also cover the factory's worker record. The service SHALL add to the
attempt each sign-out that the factory shows and the database has lost, so that its end is
reported when the attempt closes.

A restored database can also have lost a stop. After a recovery, no job that has not ended
SHALL get a further or first attempt until the person who may settle it confirms that it may
continue. Only a completed comparison that the operator has confirmed SHALL end the freeze. A machine that
has lost its journal SHALL be out of service until it has been checked.

#### Scenario: The service restarts before the comparison is done
- **WHEN** the service starts again during such a freeze
- **THEN** it is still frozen, even when the database matches the mark

#### Scenario: The approval service knows a job that the database has lost
- **WHEN** the comparison shows a claim that the service holds and has no record of
- **THEN** a held attempt marked as reconstructed exists for that job, a new approval is refused while it is open, and nothing starts

#### Scenario: The database has lost a sign-out
- **WHEN** the comparison shows a sign-out for an attempt whose record has none
- **THEN** the sign-out is added to that attempt, and its end is reported to the factory once the attempt closes

#### Scenario: The database has lost a stop
- **WHEN** a waiting job was stopped, the database is restored to a time before the stop and the comparison finds no difference
- **THEN** the job is not placed until the person who approved it confirms that it may continue

#### Scenario: A machine has lost its journal
- **WHEN** a machine reports that it has lost its journal
- **THEN** it receives no job, no redemption and no input until it has been checked

### Requirement: A launcher only delivers

The service SHALL use only the launcher that a reviewed record binds to the kind of host, by
version and digest. An attempt SHALL keep that launcher. A launch request SHALL carry no
input, credential or instruction. When the launcher is unavailable or lacks a guarantee, the
service SHALL launch nothing and SHALL NOT use another one. A launcher's report SHALL count
as an observation only.

#### Scenario: A launcher delivers twice
- **WHEN** a launch request for one attempt reaches the machine more than once
- **THEN** one start occurs and each later delivery is refused and recorded

#### Scenario: A launcher stays silent
- **WHEN** a launcher gives no answer after a possible delivery
- **THEN** the service waits for the redemption or for the permit's expiry and sends nothing through another launcher

#### Scenario: A launcher reports another machine or a finished job
- **WHEN** a launcher reports a machine that the service did not choose, or a completion that the machine has not reported
- **THEN** the service records it, and neither the attempt nor the job changes

#### Scenario: A launch request is sent
- **WHEN** the service asks a launcher to deliver an attempt
- **THEN** the request carries references only, and no input, credential or instruction

#### Scenario: The launcher does not fit its record
- **WHEN** the launcher is unavailable, lacks a guarantee or has another version or digest than its reviewed record
- **THEN** nothing is launched and no other launcher is used

### Requirement: Each contact tells a machine whether to go on

At each contact from a machine with an open attempt, the service SHALL check current
authority and whether the machine is in service. Its answer SHALL tell the machine to go on or to stop. The service SHALL send a new signed copy
of the worker record only after the factory has confirmed the sign-out again.

#### Scenario: The approval is withdrawn during the work
- **WHEN** the approval, the lease, ring membership, the selection of the ring or consent ends while a job runs
- **THEN** the next answer tells the machine to stop, no further input is released and the capacity stays reserved until the end is proven

#### Scenario: The factory does not confirm the sign-out again
- **WHEN** the signed copy is about to end and the factory has not confirmed the sign-out again
- **THEN** the service sends no new copy

### Requirement: A stop ends the job

A request to stop SHALL apply to the job and not only to its open attempt. Once it is
recorded, the service SHALL create no further attempt for that job, whatever closed the
earlier one, and a new approval SHALL NOT change that. Sending the request again SHALL have no
further effect.

#### Scenario: A job is stopped before it starts
- **WHEN** a stop closes an attempt as never started, before or after its permit was issued, and the approval is still current
- **THEN** the job has ended and no further attempt starts

#### Scenario: A job is stopped while it waits
- **WHEN** a stop is requested for a job that has no attempt
- **THEN** the job has ended and is never placed

### Requirement: A stop request is not a confirmed stop

The service SHALL show a request to stop and a confirmed stop as two facts. Only the machine's
proof, or an attempt that closed as never started, SHALL confirm a stop. The [capacity
rule](#requirement-capacity-is-freed-only-by-proof-or-by-the-operator) SHALL apply unchanged.

#### Scenario: A stop request meets a finished job
- **WHEN** a request to stop is waiting and the machine reports the result
- **THEN** one final outcome is recorded with both events, and the capacity is released once

### Requirement: A result is checked before it counts

Before the service verifies a result, it SHALL check the attempt number, the machine, the
accepted choice and its binding, the source, the ring, the qualified profile, the tools, the scope,
the digests of input and output, the required evidence and current authority, except that a
stop request alone SHALL NOT make a result invalid. It SHALL record a late, repeated, conflicting or refused result and
SHALL NOT use it. It SHALL keep the measured use with the attempt and mark what is missing.

#### Scenario: A closed attempt reports a result
- **WHEN** a result carries the number of a closed or earlier attempt
- **THEN** it is recorded and changes neither the accepted state nor the reservation of any other attempt

#### Scenario: A result names another worker copy or executor
- **WHEN** a result names a worker, worker copy or executor other than the accepted choice
- **THEN** the result is refused and recorded, and the attempt is held

#### Scenario: Ring membership ended before the result
- **WHEN** a person leaves the ring, or membership is revoked, before the result arrives
- **THEN** the result is refused and recorded, and the attempt is held

#### Scenario: Evidence is missing
- **WHEN** a result lacks required evidence or a digest does not match
- **THEN** the service does not verify it, and the attempt is held

### Requirement: Verified, recorded and approved stay apart

The service SHALL keep three separate facts about a result: that it verified the outcome,
that the approval service recorded it, and that the owning domain approved its use. It SHALL
NOT present one as another. When an attempt closes after a sign-out was requested, the
service SHALL report the end to the factory until the factory confirms it.

#### Scenario: The approval service has not confirmed
- **WHEN** the service has verified an outcome and the approval service has not confirmed it
- **THEN** the status shows it as verified and not yet recorded, and the report is repeated

#### Scenario: The report of an ended attempt is lost
- **WHEN** an attempt has closed and the factory has not confirmed the report
- **THEN** the service repeats the same report and the worker copy is signed in once

### Requirement: An operator can look and freeze

An operator SHALL be able to see which machines are eligible and why not, which worker copies
each machine reports, which choices were refused and why, which launcher serves which kind of
host and which attempts are open. An operator SHALL be able to freeze
new launches, to report a restored database and to take a machine out of service or put it
back. During a freeze no permit SHALL be redeemed for the first time. A freeze SHALL NOT
block results, stop requests or health reports. No operator operation SHALL approve a job or issue a permit.

#### Scenario: A freeze during live work
- **WHEN** an operator freezes launches while attempts are running
- **THEN** no new attempt launches, and results, stop requests and health reports are still accepted

#### Scenario: A permit was launched before the freeze
- **WHEN** a machine first redeems a permit during a freeze that was launched before it
- **THEN** the redemption is refused, no input is released and nothing starts

### Requirement: A factory changes settings and never code

Everything that differs between factories SHALL come from settings: its rings, worker
profiles, executors, machines, limits and the parts that the service talks to. The service SHALL refuse
to start with a setting that would allow more than a source rule allows. Real settings,
machine details and keys SHALL stay out of omniGate's public repositories.

#### Scenario: Three kinds of factory
- **WHEN** the same tests run with made-up settings for three different kinds of factory
- **THEN** they pass each time with the same code

#### Scenario: A setting would allow more
- **WHEN** a setting gives an offline limit above 60 minutes or escape test evidence more than 30 days
- **THEN** the service does not start and names the setting

### Requirement: The service is tested alone

The service's tests SHALL pass from a public checkout with no key from outside the test, no
other Foundry repository and no connection outside the test environment, once the listed
dependencies are installed. They SHALL use the same code and the same kind of database as
real work. Every format and stand-in that openXfactory has not published yet SHALL be marked
as provisional.

#### Scenario: A developer tests the service alone
- **WHEN** a developer starts the service and its stand-ins from a public checkout
- **THEN** a made-up job goes from the request to a recorded result with one accepted choice, one start and one release of input

### Requirement: Effects are counted from outside

An observer that the service cannot influence SHALL count every start, every release of input
and every forbidden attempt. A required test that is skipped, interrupted or without a result
SHALL count as failed. The test kit SHALL hold a deliberately broken version for each group
of tests and SHALL name the test that must notice it. A broken version SHALL refuse settings
for real work.

#### Scenario: A required test is skipped
- **WHEN** a required test is skipped or gives no result
- **THEN** the whole run does not pass

#### Scenario: A broken version is tested
- **WHEN** the tests run against the version that accepts a used permit a second time
- **THEN** the named test fails

#### Scenario: A broken version is started for real work
- **WHEN** a broken version is started with settings for real work
- **THEN** it refuses to start
