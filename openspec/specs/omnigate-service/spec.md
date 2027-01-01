# omnigate-service Specification

## Purpose
Say what the first omniGate service does, what it refuses and how it is tested alone.

The **source rules** are the texts that the [design](../../changes/archive/2026-12-30-add-standalone-service/design.md#context) lists, each at
its recorded revision. An attempt, a permit, a ring, a sign-out and the isolation levels mean
what the source rules say. These words have a fixed meaning here:

- **Machine side:** the program on each machine, which the drafts call omniManager.
- **Worker copy:** one installed copy of a worker on one machine. It has the worker's ID and its own copy number.
- **Executor:** the program on a machine that runs the work, such as openBot.
- **Choice:** what the machine side selects for one attempt: a worker, its version, one worker copy and one executor.
- **Redeemed:** the service has stored the sign-out and the release of input for a permit. An accepted choice alone does not redeem it.
- **Journal:** a machine's own record of what it started and ended.
- **Never started:** the machine received no input, began no work and never will for this attempt. The service's own records show this only while no input was released. After that, only the machine can prove it. Its proof has to show that it has closed the attempt in its journal and will not start it, even if the input still arrives.
- **Ended,** for the work of an attempt: the work is over. This also covers a machine that received the input, began no work and has closed the attempt in its journal in the same way.
- **Held:** an attempt whose outcome is uncertain.
- **Has ended,** for a job: after a verified result, also when the command failed, after a stop, after a decision that it may not run again, or when its isolation level turns out to be unsupported. Running the same work again then needs a new job.

**Current authority** means that all of these hold at the moment of the check:

- the approval is current and covers the job, and no stop was requested
- ring membership, the owner's selection of the ring on that machine and the consent to run work are current
- the ring permits the job's source and kind of work, and the job's data is released for that ring
- the machine's lease is current and, once a choice is accepted, so is the binding of the chosen worker copy to that machine

## Requirements

### Requirement: The source rules come first

The service SHALL follow the source rules at their recorded revisions. When a rule here and a
source rule disagree, the source rule SHALL apply, and the difference SHALL be recorded in the
design for the Foundry owner. A rule here that is stricter and keeps every limit of the source
rules is not a disagreement. The service SHALL NOT be offered for any mode other than the
standalone test while a source rule is not ratified.

These eight differences from the draft source rules are exceptions. The owner approves them by
ratifying this change, and they SHALL hold in the standalone test mode only. There the rule here
SHALL apply. The [design](../../changes/archive/2026-12-30-add-standalone-service/design.md#9-let-the-machine-side-choose-the-worker) quotes the
words of each draft.

1. The machine side chooses the worker, and the service checks the choice.
2. The permit is issued before the factory signs the worker copy out. The input still waits for the sign-out.
3. One worker may have several copies. A conflict blocks the copy and not the worker, and no limit counts the copies of one worker together.
4. The permit leaves the worker open until a choice is accepted.
5. An unfit worker is refused after capacity was reserved, and not before.
6. A stop closes an attempt whose permit was issued, as long as the factory has not answered.
7. The report of an ended attempt names no proposals that a worker returned.
8. When only one machine has lost its records, that machine leaves service and its earlier permits are refused. The service does not freeze, and the recovery number, which counts for all machines, does not rise.

The owner has also allowed omniGate's own stand-ins in development versions, until openXfactory
publishes the shared ones. A numbered release SHALL NOT rely on them.

#### Scenario: A difference is not on the list
- **WHEN** a saved copy of the worker record says that a worker copy is free, and the factory has not signed it out
- **THEN** no input is released, because the list excepts the order of permit and sign-out and not the sign-out itself

#### Scenario: A listed exception applies
- **WHEN** the machine side shows its choice of a worker, which a draft source rule gives to omniGate
- **THEN** the service checks that choice, because this difference is a listed exception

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

#### Scenario: A request has an unknown version
- **WHEN** a request names a version that the service does not know
- **THEN** the service refuses it and reserves nothing

### Requirement: The service sets the isolation level

The service SHALL set the isolation level itself, with the rules that the Foundry owner
approved, from the job's rights, the origin of its code, its data, its network access and its
credentials. It SHALL NOT take a level from the request. A job that needs level 2 or 3 SHALL
be refused as unsupported. When a fact is missing or no rule fits, the job SHALL wait without
a reservation until the Foundry owner decides the level of that job or the job is stopped. The
decision SHALL be recorded and SHALL cover only the digest of that job. When the owner decides
level 2 or 3, the job SHALL end as unsupported.

#### Scenario: A request claims a lower level
- **WHEN** a request claims level 1 and its facts show administrator rights, protected data or the open internet
- **THEN** the service refuses it as unsupported and reserves nothing

#### Scenario: A fact is missing
- **WHEN** a request does not say where its code comes from
- **THEN** the job waits, nothing is reserved and an operator can see the reason

#### Scenario: The Foundry owner decides a level
- **WHEN** a job waits for a level and the Foundry owner decides level 1 for its digest
- **THEN** that job may be placed at level 1, and the approved rules stay unchanged

#### Scenario: The Foundry owner decides a higher level
- **WHEN** a job waits for a level and the Foundry owner decides level 2 or 3
- **THEN** the job has ended as unsupported, and nothing was reserved for it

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

#### Scenario: An agent approves its own request
- **WHEN** the approval of a job was given by the agent or automated client that requested it
- **THEN** the service refuses the job and reserves nothing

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
executor or launcher. Every unsuccessful answer SHALL say whether the request was refused, had
no effect and may be sent again, or has an unknown effect.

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
The service SHALL place a job only if all nine conditions in the three machine eligibility parts are current and agree. Part 1 requires:
- the machine's lease
- the machine's health report, no older than its limit
- the machine's report that it holds a worker copy whose profile is qualified for the skill and the fixed command, with at least one such copy left for this job

#### Scenario: A machine reports no fitting worker
- **WHEN** a machine's report shows no worker copy with a qualified profile that is left for the job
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

#### Scenario: Two jobs meet one worker copy
- **WHEN** a machine has room for two jobs and reports one fitting worker copy, and two jobs wait for it
- **THEN** one job is placed there, and the other one waits or goes to another machine of its ring

#### Scenario: The only fitting copy is not free yet
- **WHEN** an attempt has closed and the factory has not confirmed the end of its sign-out, and another job needs the same worker copy
- **THEN** the other job waits, and it is placed once the worker copy is free

#### Scenario: A security update has waited too long
- **WHEN** a machine's evidence shows a security update that has waited for 7 days
- **THEN** the machine receives no new job until it is updated and has new evidence

#### Scenario: Every placement requires an eligible machine

- **WHEN** this requirement applies
- **THEN** all the following obligations apply without exception

A machine's report of its worker copies SHALL count as a hint only. Copies are left for a job
when more of them are [free](#requirement-the-machine-side-chooses-the-worker) than there are
open attempts on that machine that still have to choose. A held attempt does not choose any
more. The check of the choice SHALL decide whether a worker may do the job. In this version
the stand-ins SHALL supply this evidence ready-made. Missing, old or conflicting evidence
SHALL exclude the machine, and an operator SHALL be able to see why.

### Requirement: Machine eligibility part 2 covers the ring and setup

All three parts apply together. The service SHALL also require current, consistent evidence of:
- ring membership, the owner's selection of the ring, the device plan, and consent to install and to run work
- a setup from the publisher's signed release and a passed ring qualification for that profile
- escape test evidence for level 1 that covers the needed setup, its network and at least one listed executor, and is at most 30 days old

#### Scenario: The service excludes a machine with stale escape evidence

- **WHEN** any setup or ring check fails, including escape evidence older than 30 days
- **THEN** the machine is excluded even when its health and capacity checks pass

### Requirement: Machine eligibility part 3 covers updates and capacity

All three parts apply together. The service SHALL also require current, consistent evidence of:
- no security update for the machine's operating system or isolation software that has waited for 7 days
- a ring that permits the job's source and kind of work, and a release of the job's data for that ring
- capacity on the machine and the ring

#### Scenario: Capacity and release checks apply to every placement

- **WHEN** a job is considered for a machine
- **THEN** missing capacity on either the machine or the ring, an overdue security update or a missing release excludes the machine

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
the executor, the binding revision and the sign-out are added after it was issued. The service
SHALL store the accepted choice, and later the sign-out, with the attempt before it releases
any input. From then on they SHALL bind the attempt as the fields of the permit do.

The other fields that the source rules list belong to agents, keys, spending and sandboxes.
The permit SHALL say that they are not used.

#### Scenario: A permit is issued
- **WHEN** the service issues a permit
- **THEN** every listed field has a value, the fields of the choice and the sign-out are marked as added later, and every unused field is marked as not used

#### Scenario: The work order changes after approval
- **WHEN** one allowed action, address or the command differs from the approved digest
- **THEN** nothing starts

### Requirement: The machine side chooses the worker

When a machine shows a permit, it SHALL show its choice with it. The service SHALL accept a
choice only when all of these hold:

- the attempt is open and has no accepted choice yet, its permit has not expired, launches are not frozen and current authority holds
- the current binding places that worker copy on this machine, and its revision is the newest one
- no other machine reports the same worker copy
- the worker's profile is the one that the permit names
- the qualification of the worker's profile for the skill and the fixed command is current, and so is the factory's approval of that worker for it
- the worker copy is free, so no other attempt holds it
- the settings list the executor for this kind of host, by version and digest
- the machine's escape test evidence, its setup and the qualification of the profile cover this executor, by version and digest

Several copies of one worker MAY be on one machine and on several machines, and each MAY run
its own job. The service SHALL store an accepted choice before it answers. An accepted choice
SHALL stay with the attempt and SHALL NOT change.

An accepted choice SHALL take the worker copy for that attempt, and the database itself SHALL
refuse a second attempt that takes it. The worker copy SHALL be **free** again only when all of
these hold:

- the attempt has closed
- the factory has confirmed the end of the sign-out
- the attempt closed as never started, its machine has proven the end of its work, or its machine was taken out of service after the attempt was placed and has been checked and put back since

When two machines report one worker copy, the service SHALL accept no choice of it until one of
them reports that it no longer holds it, or until the operator has taken one of them out of
service. The last report of a silent machine SHALL still count.

A refused choice SHALL release no input, SHALL reserve nothing and SHALL be recorded. The
machine MAY then show another choice with a new one-time value, until the permit expires and at
most as often as the settings allow. It MAY show the same choice again when the refusal had
another cause, such as a freeze. Only a refusal because of the choice itself SHALL count. A
repeat of a refused choice with its one-time value SHALL get the same refusal and SHALL NOT
count again.

While the machine waits after an accepted choice, it SHALL ask again with the same one-time
value and a new host proof. The service SHALL then check again and answer with the present
state. It SHALL refuse a new one-time value for that permit. Naming an executor SHALL NOT widen
what this version runs: the job stays one fixed command with no agent.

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
- **WHEN** the choice names a worker copy that the binding places on another machine, or under an older binding revision
- **THEN** the service refuses the choice and releases no input

#### Scenario: Two machines report one worker copy
- **WHEN** two machines report the same copy number of one worker
- **THEN** the service accepts no choice of that copy until one machine no longer reports it or was taken out of service, and the other copies of that worker stay usable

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

#### Scenario: Several copies of one worker work at once
- **WHEN** two jobs on one machine and a third on another machine each choose their own copy of the same worker
- **THEN** all three choices are accepted, and the three jobs run at the same time with one start each

#### Scenario: The program tries to take a worker copy twice
- **WHEN** a second attempt that takes the same worker copy is written to the database directly
- **THEN** the database refuses it

#### Scenario: A worker copy is used again
- **WHEN** a verified result has closed an attempt, its machine has proven the end of the work and the factory has confirmed the end of the sign-out
- **THEN** a choice of that worker copy for another attempt is accepted

#### Scenario: The executor was not tested on this machine
- **WHEN** the settings list the chosen executor and the machine's escape test evidence or the profile's qualification does not cover its version and digest
- **THEN** the service refuses the choice and releases no input

#### Scenario: A choice comes for a closed attempt
- **WHEN** a machine shows a permit with a fitting choice after a stop has closed the attempt
- **THEN** the service refuses it, takes no worker copy and asks for no sign-out

#### Scenario: A refused choice is repeated
- **WHEN** a machine repeats a refused choice with the same one-time value
- **THEN** it gets the same refusal, and the number of choices that it has left stays the same

### Requirement: The factory signs the worker copy out before any input is released

The service SHALL release no input before the factory has signed the chosen worker copy out to
the machine. It SHALL store the request for the sign-out together with the accepted choice. A
saved copy of the worker record SHALL NOT count as a sign-out. While no answer arrives, the
service SHALL release no input, keep the attempt open, repeat the same request and tell the
machine to ask again with the same one-time value.

When the factory refuses, when the job is cancelled before an answer arrives, or when the
permit expires before an answer arrives, the service SHALL close the attempt as never started
and release its reservation once. It SHALL then report the end to the factory until the
factory confirms it. After a recovery, [the rule on unused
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
input. The machine MAY then still prove that the work never started.

A further attempt MAY follow under [the rule on further
attempts](#requirement-a-further-attempt-needs-proof-or-a-new-approval). The service SHALL NOT
place the job again on a machine that returned it, used up its choices or chose a worker copy
that the factory refused, until one of these has happened: that machine's report of its worker
copies has changed, a worker copy there has become free, or the operator has allowed it. When
no other machine can take the job, the job SHALL wait.

#### Scenario: No worker on the machine fits
- **WHEN** a machine returns a permit with its proof that the work never started
- **THEN** the attempt closes as never started, its reservation is released once, and a further attempt may go to another machine

#### Scenario: A job does not go back and forth
- **WHEN** every machine of the ring has returned the job, and nothing has changed on them since
- **THEN** the job waits with no attempt, and an operator can see the reason

#### Scenario: The factory refuses and nothing changes
- **WHEN** the factory refused the sign-out, and nothing has changed on that machine since
- **THEN** the job is not placed on that machine again, and it goes to another machine of its ring or waits

#### Scenario: A return comes after the input
- **WHEN** a machine returns a permit after the service released input for it
- **THEN** the service refuses the return, and the rules for a redeemed permit apply

#### Scenario: A returned job is placed again
- **WHEN** a machine returned a job because its only fitting worker copy was in use, and that worker copy has become free
- **THEN** the job may be placed on that machine again, even when its report still names the same worker copies

#### Scenario: The operator allows a returned job
- **WHEN** a cause outside the machine was corrected, such as a missing approval of its worker, and the operator allows the job there again
- **THEN** the job may be placed on that machine again, with new checks

### Requirement: A redemption checks everything again

A machine SHALL show a permit with a short-lived host proof that names the host, the lease and
the permit, with a one-time value and with its choice. Before it releases any input, the
service SHALL check again that:

- current authority holds, and the lease names this machine
- the choice was accepted, and each check on its worker, worker copy, binding, profile and executor still holds for this attempt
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

#### Scenario: The lease is renewed after the permit was issued
- **WHEN** the machine's lease is renewed for the same machine and profile before the redemption
- **THEN** the permit stays valid, and the redemption succeeds when every check holds

### Requirement: One permit allows one start

The service SHALL refuse a permit that was redeemed before, has expired or is shown by
another machine, and SHALL record each such use. When the same machine repeats a redemption
with the same one-time value, before it reports a start and before the permit expires, the
service SHALL give the same answer, with the same choice. It SHALL refuse the same one-time
value with another choice and SHALL record it.

The service SHALL release input, also to a repeat, only while the attempt is open, the machine
is in service and every check of a redemption still holds. When only the factory's sign-out or
the end of an operator's freeze is still missing, it SHALL release nothing and SHALL tell the
machine to ask again. When anything else is missing, it SHALL release nothing and SHALL tell the
machine to stop. An operator's freeze SHALL NOT stop a repeat, because the start was allowed
before it. A freeze after a recovery SHALL stop it.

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
- **WHEN** any part of current authority, the worker's qualification or approval, or the isolation evidence ends, or a stop is requested, before the same machine repeats its redemption
- **THEN** the repeat releases no input and tells the machine to stop

#### Scenario: A repeat comes after a decision
- **WHEN** a redeemed attempt was held, a decision closed it, and its machine then repeats the redemption with the same one-time value before the permit expires
- **THEN** the repeat releases no input and tells the machine to stop, whether or not the job may run again

#### Scenario: A repeat comes after the machine was out of service
- **WHEN** a machine was taken out of service after its redemption, was checked and put back, and then repeats the redemption before the permit expires
- **THEN** the repeat releases no input, because the reservation no longer stands

#### Scenario: A repeat comes during an operator's freeze
- **WHEN** a permit was redeemed, the answer was lost, the operator freezes launches, and the machine repeats the redemption in time
- **THEN** it gets the same answer, because this is not a first redemption

#### Scenario: A waiting machine meets an operator's freeze
- **WHEN** a choice was accepted, the operator freezes launches before the first redemption, and the machine asks again
- **THEN** no input is released and the machine is told to ask again, until the freeze ends or the permit expires

### Requirement: Few things close an attempt

Only these SHALL close an attempt:

- a result that the service verified, also when the command itself failed
- the machine's proof that the work never started
- the machine's proof that the work ended, when a stop was requested
- a refused sign-out, or a stop before any permit was issued or before the factory has answered
- a permit that expired unused
- a recorded decision under [the rule on held attempts](#requirement-only-the-right-person-settles-a-held-attempt)

When a stop was requested, the proof that the work ended SHALL close the attempt even if its
result is refused or missing. Only while a complete result, which the service has not refused,
waits for the answer of the responsible domain SHALL the attempt stay held. In every other
case an attempt whose work has ended or cannot be reached SHALL be held. An attempt whose
permit was redeemed SHALL also be held when its start deadline passes with no report of a
start, or its run deadline with no proven end. An attempt that lists lost ones SHALL close
only as [the rule after a
recovery](#requirement-a-freeze-after-a-recovery-lasts-until-everything-is-accounted-for)
says.

#### Scenario: A permit expires unused
- **WHEN** a permit passes its expiry with no redemption and no recovery has happened since it was issued
- **THEN** the attempt closes as never started and its reservation is released once

#### Scenario: A result was refused
- **WHEN** the machine proves that the work ended, the service refused its result and no stop was requested
- **THEN** the attempt is held, its capacity is released once and no further attempt starts

#### Scenario: A reachable machine reports no start
- **WHEN** a permit was redeemed, the start deadline passes with no report of a start, and the machine still sends health reports
- **THEN** the attempt is held and the alert is raised, so that the right person can settle it

#### Scenario: The input never arrived
- **WHEN** the input was released, the answer was lost, and the machine proves that it received nothing, has closed the attempt in its journal and will not start it
- **THEN** the attempt closes as never started, its capacity is released once, and a further attempt needs no new approval

#### Scenario: The input may still be on its way
- **WHEN** a machine reports that it received no input, and its report does not show that it closed the attempt in its journal
- **THEN** this is no proof, the attempt stays open, and no further attempt starts

#### Scenario: The machine received the input and refused it
- **WHEN** a machine received the input, began no work because a digest differs, proves that it has closed the attempt, and no stop was requested
- **THEN** its capacity is released once as for work that ended, the attempt is held, and a further attempt needs a decision and a new approval

#### Scenario: A stopped job has no result
- **WHEN** a stop was requested and the machine proves that it ended the work, without a result
- **THEN** the attempt closes, its capacity is released once, and nobody has to decide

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
attempt and an attempt that a decision closed. Each reservation SHALL be released once. Proof
that the work ended SHALL also show that nothing of the attempt remains which the next one could
read. Without that, the capacity and the worker copy SHALL stay taken.

A machine that is out of service SHALL receive no job, no redemption, no input and no new
signed copy of a worker record until it has been checked and the operator has put it back. The
check SHALL show that no earlier work still runs there and that nothing of it remains. At each
contact the service SHALL tell the machine to stop any work that it still runs.

#### Scenario: The machine is cut off after the redemption
- **WHEN** a permit was redeemed and neither the machine nor its launcher answers
- **THEN** the attempt is held, its capacity stays reserved and no second attempt starts

#### Scenario: The work has ended but nobody has decided
- **WHEN** the machine proves that the work of a held attempt has ended
- **THEN** its capacity is released once and the job neither closes nor runs again

#### Scenario: Proof arrives after the decision
- **WHEN** a decision has closed an attempt and the machine later proves that its work ended
- **THEN** the capacity of that attempt is released once, its worker copy becomes free once the factory has confirmed the end, and nothing else changes

#### Scenario: A lost machine comes back
- **WHEN** a machine that the operator took out of service makes contact again
- **THEN** its reports are recorded, it is told to stop work that still runs, and it receives no job, no redemption and no input until it has been checked and put back

#### Scenario: Something of the attempt may remain
- **WHEN** a machine reports that the work ended and cannot show that nothing of the attempt remains
- **THEN** its capacity and the worker copy stay taken, also for a job of another ring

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

#### Scenario: A deputy decides
- **WHEN** a deputy that the approver named settles a held attempt
- **THEN** the decision counts, and the record names the deputy and the approver

#### Scenario: Only agents approved the job
- **WHEN** a held attempt belongs to a job that only agents approved
- **THEN** the Foundry owner may settle it, and the service refuses everyone else

#### Scenario: An agent tries to decide
- **WHEN** an agent or automated client tries to settle a held attempt
- **THEN** the service refuses and the attempt stays held

### Requirement: Records are stored before an answer leaves

The service SHALL store each change before it sends the answer. After a restart it SHALL
continue from its records and SHALL rely on nothing that was held in memory alone. It SHALL
store each call that another service must receive together with the change that causes it, and
SHALL repeat that call until it is confirmed. A launch request is the one exception. After a
possible delivery the service SHALL NOT send it again.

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
outgoing call for that change leaves. It SHALL also store the recovery number in the database.

The service SHALL freeze and raise the recovery number when the database is older than the
mark, when the mark is missing for a database that holds records, when the two recovery
numbers differ, or when the operator reports a restore. The new number SHALL be higher than
both. The service SHALL write it outside the database first, and SHALL then store it and the
freeze in the database in one change. When the recovery number outside the database is
missing, it SHALL NOT start. A plain restart SHALL NOT raise the number.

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

#### Scenario: An older backup from before a recovery is restored
- **WHEN** a database was restored and work went on, and then a backup from before that recovery is restored whose last change has a higher number than the mark
- **THEN** the two recovery numbers differ, and the service freezes and raises the number

#### Scenario: The service stops while it raises the number
- **WHEN** the service stops after it wrote the new recovery number outside the database and before it stored the freeze, and starts again
- **THEN** the two recovery numbers differ, and the service freezes and raises the number again

### Requirement: A freeze after a recovery lasts until everything is accounted for

The service SHALL store such a freeze, and a restart SHALL NOT end it. While it lasts, the
service SHALL launch nothing, create no job, accept no choice or redemption and verify no result.
It SHALL record each result and stop request that arrives. A stop request for a job that the
database has lost SHALL apply once the comparison has found that job. The service SHALL refuse
every permit with a lower recovery number at any time. It SHALL compare its records with the
machines' journals, the approval service and the factory's worker record, and SHALL hold every job
that it cannot account for.

An identical repeat of a request from an authorized caller SHALL get its first receipt when the
database still has it. Any other submission during the freeze that no rule here refuses SHALL get
an answer in the unknown class with the job ID. During the freeze, a stop request or a status
question SHALL get that same answer when the database does not have the job, and also when the
caller may not see the job. The answer then does not show whether the job exists.

A job needs a held attempt when a claim shows the job and the database has lost it, or when a
journal or a sign-out shows an attempt or a step of an attempt that the database has lost. This
SHALL also hold when the database still has the job. Each such job SHALL have exactly one held
attempt. An attempt of the job that is still open in the database SHALL be held for this.
Otherwise the service SHALL create one that is marked as reconstructed. Its number, and the
number of every later attempt, SHALL be higher than any number that the comparison shows for
that job.

The held attempt SHALL list each lost attempt, and each attempt that lost a step, with its
number, its machine and its worker copy. These rules SHALL apply to it:

- It closes only by [a recorded decision](#requirement-only-the-right-person-settles-a-held-attempt). No proof, result, expiry or stop closes it, and a further attempt needs a new approval.
- Each listed attempt keeps its place on its machine until that machine proves for that number that the work ended or never started, until the operator takes that machine out of service, or until the machine has been checked and put back after the restore.
- Each listed attempt blocks its worker copy until two things hold: its machine has given that proof or has been checked and put back after the restore, and the factory shows no open sign-out for it.
- A proof that the journal already holds at the comparison counts in the same way.
- A result of the held attempt or of a listed one is recorded, is not verified and is shown to the person who decides. The machine is told to stop work that still runs for them.
- The places of listed attempts may exceed a limit, and several listed attempts may block one worker copy. While a limit is exceeded, nothing else is placed there.
- When the held attempt closes, the service reports the end of each listed attempt to the factory until the factory confirms it, also when the factory shows no open sign-out.

The service SHALL refuse a blocked worker copy to every other attempt. A step that
the service took itself, such as an accepted choice, a sign-out or a redemption, always counts as
lost when the database does not show it. A report of a machine counts as lost too, unless the
machine still has to deliver it.

A comparison without a machine's journal SHALL be complete only while that machine is out of
service. That machine SHALL be put back only after its journal was compared in the same way, or
after it was checked because the journal is lost.

A restored database can also have lost a stop, a decision or the fact that a machine was out
of service. After a recovery, no job that the database holds when the freeze ends and that has
not ended SHALL get a first or further attempt or a verified result until the person who may
settle it confirms that it may continue. The service SHALL show this person what the
comparison found for the job and which journals are missing. The operator SHALL confirm for
each machine whether it is in service. Only a completed comparison that the operator has
confirmed SHALL end the freeze. A machine that has lost its journal SHALL be out of service
until it has been checked, and the service SHALL refuse every permit that it issued to that
machine before.

#### Scenario: The service restarts before the comparison is done
- **WHEN** the service starts again during such a freeze
- **THEN** it is still frozen, even when the database matches the mark

#### Scenario: The approval service knows a job that the database has lost
- **WHEN** the comparison shows a claim that the service holds and has no record of
- **THEN** a held attempt marked as reconstructed exists for that job, a new approval is refused while it is open, and nothing starts

#### Scenario: The database has lost a sign-out
- **WHEN** the comparison shows a sign-out for an attempt whose record has none
- **THEN** the attempt is held, no other attempt gets that worker copy, and the end is reported to the factory once a decision has closed the attempt

#### Scenario: The database has lost a stop
- **WHEN** a waiting job was stopped, the database is restored to a time before the stop and the comparison finds no difference
- **THEN** the job is not placed until the person who approved it confirms that it may continue

#### Scenario: A machine has lost its journal
- **WHEN** a machine reports that it has lost its journal
- **THEN** it receives no job, no redemption and no input until it has been checked, and its earlier permits stay refused after that

#### Scenario: The database has the job and has lost its attempt
- **WHEN** the database is restored to a time after a job was accepted and before it was placed, and a machine's journal shows that the job runs there
- **THEN** a held attempt with a higher number exists and lists the lost one, that machine's place stays taken, a new approval is refused, and no other attempt starts while it is open

#### Scenario: The database has lost a choice
- **WHEN** the database is restored to a time after the permit and before the choice, the job runs, and a decision then closes the held attempt with nothing proven
- **THEN** a choice of that worker copy for another attempt is refused until the machine proves the end of the work or has been checked and put back

#### Scenario: A machine never answers the comparison
- **WHEN** a machine is gone for good and its journal cannot be compared
- **THEN** the freeze can end only after the operator has taken that machine out of service, and its attempts stay held

#### Scenario: The database has lost that a machine was out of service
- **WHEN** the database is restored to a time before a machine was taken out of service
- **THEN** the freeze does not end before the operator has confirmed the state of that machine

#### Scenario: Another machine proves too little
- **WHEN** the restored database shows attempt 1 on one machine, a journal shows attempt 2 of the same job on another one, and the first machine proves that attempt 1 never started
- **THEN** the held attempt stays open, the place and the worker copy of attempt 2 stay taken, and nothing else starts for that job

#### Scenario: Several lost jobs used one worker copy
- **WHEN** the comparison shows five lost jobs that ran one after another on one machine with the same worker copy, and its journal proves the end of the first four
- **THEN** each job has a held attempt, only the fifth keeps its place, and the operator can confirm the comparison

#### Scenario: The factory has no open sign-out
- **WHEN** a decision closes a held attempt whose listed attempt was signed in before the restore
- **THEN** the service reports the end again, and the factory confirms it without any change

#### Scenario: A result arrives for an attempt that lost a step
- **WHEN** the restored database has lost the accepted choice of an attempt, and its machine reports a complete result
- **THEN** the result is recorded and not verified, and the person who decides sees it

#### Scenario: The end is proven and the sign-out is still open
- **WHEN** a journal proves the end of a lost attempt, and the factory still shows its worker copy as signed out
- **THEN** the place is free, the worker copy stays blocked, and it becomes free once a decision has closed the held attempt and the factory has confirmed the end

#### Scenario: A job is sent again during the freeze
- **WHEN** a caller repeats its request during such a freeze and the database has lost the job
- **THEN** no job is created, the caller gets the unknown class with the job ID, and the comparison still finds the lost job by its claim

#### Scenario: A result arrives during the freeze
- **WHEN** a machine delivers a complete result before the comparison is confirmed
- **THEN** the result is recorded and not verified, whichever journal is compared first

#### Scenario: The database has lost a decision
- **WHEN** a decision closed an attempt, the database is restored to a time before that decision, and the machine then delivers a result
- **THEN** the result is not verified before the person who may settle the job has confirmed that it may continue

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
- **THEN** the service waits for the redemption, the machine's proof or the permit's expiry, and no launcher gets the attempt again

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

At each contact from a machine, the service SHALL check for each attempt that the machine
reports or holds whether the attempt is open, current authority holds and the machine is in
service. Its answer SHALL tell the machine to go on or to stop. It SHALL tell the machine to
stop any work that has no open attempt here, and work of [an attempt that is held or listed
after a
recovery](#requirement-a-freeze-after-a-recovery-lasts-until-everything-is-accounted-for). The
service SHALL send a new signed copy of the worker record only after the factory has confirmed
the sign-out again.

#### Scenario: The approval is withdrawn during the work
- **WHEN** the approval, the lease, ring membership, the selection of the ring or consent ends while a job runs
- **THEN** the next answer tells the machine to stop, no further input is released and the capacity stays reserved until the end is proven

#### Scenario: The factory does not confirm the sign-out again
- **WHEN** the signed copy is about to end and the factory has not confirmed the sign-out again
- **THEN** the service sends no new copy

#### Scenario: A machine still works on a closed attempt
- **WHEN** a decision has closed an attempt, and its machine makes contact and reports that the work still runs
- **THEN** the answer tells the machine to stop, and the capacity stays reserved until the end is proven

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
accepted choice and its binding, the source, the ring, the qualified profile, the tools, the
scope, the digests of input and output, the required evidence and current authority, except
that a stop request alone SHALL NOT make a result invalid. The domain that is responsible for
the result SHALL have checked it independently. While that answer is missing, the service
SHALL NOT verify the result and SHALL hold the attempt. Current authority SHALL hold when the
service verifies the result, also when the domain answered late, with the same exception for a
stop. It SHALL record a late, repeated, conflicting or refused result and SHALL NOT use it. It
SHALL keep the measured use with the attempt and mark what is missing.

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

#### Scenario: The responsible domain has not checked the result
- **WHEN** a complete result has arrived, the work has ended and the responsible domain has not answered
- **THEN** the capacity is released once, the attempt is held, and the result is verified only after the domain has confirmed it

#### Scenario: The responsible domain rejects the result
- **WHEN** the responsible domain answers that the result is not right
- **THEN** the service refuses and records the result, and the attempt is held

#### Scenario: The measured use is incomplete
- **WHEN** a result arrives with some of the measured use missing
- **THEN** the attempt keeps what was measured and marks what is missing

#### Scenario: A stop meets a result that nobody has checked
- **WHEN** a stop was requested, the machine proves the end of the work with a complete result, and the responsible domain has not answered
- **THEN** the capacity is released once and the attempt is held until the domain answers or the right person decides, and the job never runs again

#### Scenario: Authority ends while the domain checks
- **WHEN** the lease or the approval ends after the result arrived and before the responsible domain confirms it
- **THEN** the service does not verify the result, and the attempt stays held for the right person

### Requirement: Verified, recorded and approved stay apart

The service SHALL keep three separate facts about a result: that it verified the outcome,
that the approval service recorded it, and that the owning domain approved its use. It SHALL
NOT present one as another. When an attempt closes after a sign-out was requested, the
service SHALL report the end to the factory until the factory confirms it. This version brings
back nothing that a worker copy learned. The service SHALL record that a machine sent such a
proposal, SHALL keep none of its content and SHALL name none in the report.

#### Scenario: The approval service has not confirmed
- **WHEN** the service has verified an outcome and the approval service has not confirmed it
- **THEN** the status shows it as verified and not yet recorded, and the report is repeated

#### Scenario: The report of an ended attempt is lost
- **WHEN** an attempt has closed and the factory has not confirmed the report
- **THEN** the service repeats the same report and the worker copy is signed in once

#### Scenario: The owning domain has not approved the use
- **WHEN** an outcome is verified and recorded, and the owning domain has not approved its use
- **THEN** the status shows the three facts one by one, with the approval of the use as missing

#### Scenario: A worker copy returns something that it learned
- **WHEN** a machine sends a proposal of a worker copy with a result
- **THEN** the service records that it came, keeps none of its content, and the report to the factory names none

### Requirement: An operator can look and freeze

An operator SHALL be able to see which machines are eligible and why not, which worker copies
each machine reports, which choices were refused and why, which launcher serves which kind of
host and which attempts are open. An operator SHALL be able to freeze new launches and to end
that freeze, to report a restored database, to confirm a completed comparison, to allow a
returned job on a machine again and to take a machine out of service or put it back. During a
freeze no permit SHALL be redeemed for the first time. A freeze SHALL NOT block results, stop
requests or health reports. No operator operation SHALL approve a job or issue a permit.

#### Scenario: A freeze during live work
- **WHEN** an operator freezes launches while attempts are running
- **THEN** no new attempt launches, and results, stop requests and health reports are still accepted

#### Scenario: A permit was launched before the freeze
- **WHEN** a machine first redeems a permit during a freeze that was launched before it
- **THEN** the redemption is refused, no input is released and nothing starts

### Requirement: A factory changes settings and never code

Everything that differs between factories SHALL come from settings: its rings, worker
profiles, executors, machines, limits and the parts that the service talks to. The service
SHALL refuse to start with a setting that would allow more than a source rule allows. Real
settings, machine details and keys SHALL stay out of omniGate's public repositories.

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
