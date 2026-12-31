## RENAMED Requirements

- FROM: `### Requirement: The first service starts for standalone tests only`
- TO: `### Requirement: The service starts for tests only`

## MODIFIED Requirements

### Requirement: The source rules come first

The service SHALL follow the source rules at their recorded revisions. When a rule here and a
source rule disagree, the source rule SHALL apply, and the difference SHALL be recorded in the
design for the Foundry owner. A rule here that is stricter and keeps every limit of the source
rules is not a disagreement. The service SHALL NOT be offered for real work while a source rule is
not ratified. The two test modes MAY be offered before that.

These eight differences from the draft source rules are exceptions. The owner approves them by
ratifying this change, and they SHALL hold in the two test modes only. There the rule here SHALL
apply. The
[design](../../changes/archive/2026-12-30-add-standalone-service/design.md#9-let-the-machine-side-choose-the-worker)
quotes the words of each draft.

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

#### Scenario: A combination test comes before the source rules are ratified
- **WHEN** a combination test is started while a source rule is still a draft
- **THEN** the service may start in that mode, and the test record names the revision of each draft that it followed

### Requirement: The service starts for tests only

The service SHALL read its mode from its settings at start and SHALL NOT change it while it
runs. This version SHALL start only in the standalone test mode or the combination test mode. In
any other mode it SHALL refuse to start and SHALL name the setting. The mode SHALL appear in every
permit and record.

In the combination test mode, the machine side and any launcher outside omniGate SHALL be the real
programs, on machines made for that one test. Every other part SHALL stay a stand-in of the same
test run, except that the service SHALL use the real clock, because a real machine does. Nothing
else about the service SHALL differ between the two modes. The input SHALL be made up.

#### Scenario: The settings ask for real work
- **WHEN** the service is started with the mode for real work
- **THEN** it does not start and says that this version does not offer that mode

#### Scenario: A combination test starts
- **WHEN** the service is started in the combination test mode with stand-ins and one real machine side of the same test run
- **THEN** it starts, and every permit and record names that mode

#### Scenario: A combination test names a real service
- **WHEN** the settings for a combination test name a real service for approvals, workers or leases
- **THEN** the service does not start and names the setting

### Requirement: One permit allows one start

The service SHALL refuse a permit that was redeemed before, has expired or is shown by another
machine, and SHALL record each such use. When the same machine repeats a redemption with the same
one-time value, before it reports a start, before the service has said to [go on with the
start](#requirement-the-service-has-the-last-word-before-a-start) and before the permit expires, the
service SHALL give the same answer, with the same choice. It SHALL refuse the same one-time value
with another choice and SHALL record it.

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
- **WHEN** the same machine redeems again with the same one-time value before it reports a start, before the service has said to go on with the start and before the permit expires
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
- the machine's proof that the work never started, unless the service has said to [go on with the start](#requirement-the-service-has-the-last-word-before-a-start)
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
- **WHEN** the input was released, the answer was lost, the service has not said to go on with the start, and the machine proves that it received nothing, has closed the attempt in its journal and will not start it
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

## ADDED Requirements

### Requirement: A machine can check what the service sends

The service SHALL publish a format for every answer that it gives a machine, for the permit and for
the signed copy of the worker record, beside the format of what a machine sends. It SHALL publish
examples with their exact bytes, digests and signatures, made with keys that exist for the examples
only. Some examples SHALL hold characters that programming languages count or write differently,
such as an emoji and a control character. A machine side in another programming language SHALL be
able to pass them without omniGate's code. A change that breaks a published example SHALL be named
in the list of changes. These formats SHALL be marked as provisional until openXfactory publishes
the shared ones.

#### Scenario: Another program reads a permit
- **WHEN** a program in another language checks the published permit example with the published key
- **THEN** it gets the same digest, accepts the signature and refuses each published example that was changed

#### Scenario: An answer changes its form
- **WHEN** a change to the service gives a machine an answer that does not fit the published format
- **THEN** a test of the service fails

### Requirement: A machine gets everything that it has to report

The service SHALL compare a result only with values that the machine was sent or has in its set-up
file. Every other check of a result stays as it is. The answer that releases input SHALL therefore
name the source of the job and the evidence that the result needs. A refusal of a choice SHALL say
in a field of its own whether the choice itself was the cause. An answer that does not count a proof
SHALL say whether the proof can still count later. Each answer to a machine SHALL carry the time at
which it leaves, to the millisecond. The service SHALL give out its public key when it starts.

A result SHALL be able to say that the command failed and why, and it then MAY carry no output. The
service SHALL record a failed result without an output and SHALL treat it like a refused one. A
proof that the work ended SHALL be able to say what ended the command, whether the command ran, did
not run or may have run, and to carry the measured use.
The service SHALL keep both with the attempt, SHALL show them to an operator and SHALL NOT take such
a proof as an outcome of the job. A health report SHALL be able to say that the machine is not fit,
and why. The service SHALL then place no job there, and SHALL NOT stop running work for that reason
alone.

#### Scenario: A machine knows only what it was sent
- **WHEN** a machine side that has nothing but its set-up file, the permit and the service's answers reports a right result
- **THEN** the service finds every value that it compares and refuses none of them

#### Scenario: A command fails without an output
- **WHEN** a result says that the command failed and carries no output
- **THEN** the service records it with the reason, verifies nothing and holds the attempt

#### Scenario: A time limit ended the work
- **WHEN** a machine proves that the work ended at its run deadline, sends no result and nobody asked for a stop
- **THEN** the capacity is released once, the attempt is held, an operator can see the limit, and the job may run again only after a decision and a new approval

#### Scenario: The command may have run
- **WHEN** a proof says that the work ended and that the command may have run
- **THEN** the attempt is held as for work that ended, and the person who decides sees those words

#### Scenario: A proof comes too early
- **WHEN** a machine proves the end of a lost attempt after it sent its journal and before the comparison is done
- **THEN** the answer says that the proof does not count yet, and the same proof counts after the comparison

#### Scenario: A machine is not fit
- **WHEN** a health report says that the machine is not fit while a job still runs there
- **THEN** the job may go on, an operator can see the reason and no further job is placed there

### Requirement: The service has the last word before a start

A health report SHALL be able to name one attempt that the machine is about to start. For that attempt
the service SHALL answer "go on" only while [the rule on
repeats](#requirement-one-permit-allows-one-start) would release the input again
to a repeat: the attempt is open, the machine is in service and every check of a redemption still
holds. The start deadline SHALL count here in place of the permit's expiry. An operator's freeze SHALL
NOT stop such a start, and a freeze after a recovery SHALL. In every other case the service SHALL
answer "stop". The report SHALL NOT count as a report of the start.

The service SHALL store with the attempt that it said "go on", before that answer leaves. From then
on a proof that the work never started SHALL NOT close the attempt. The service SHALL hold it
instead. It SHALL release no more input for that attempt. It SHALL answer a repeated redemption with
"stop" and SHALL say that it had already said to go on. The same report before the start, with the
same newest journal mark, SHALL still get its answer again. With another one the answer SHALL be
"stop". Whoever decides about such an attempt SHALL see that the command may have started.

#### Scenario: The start may go ahead
- **WHEN** a machine that has received its input names the attempt as about to start, and nothing has changed
- **THEN** the answer says to go on, and the attempt does not yet count as started

#### Scenario: The attempt was held in the meantime
- **WHEN** the attempt was held or closed after its input was released, or its start deadline has passed, and the machine names it as about to start
- **THEN** the answer says to stop

#### Scenario: A machine denies a start that was allowed
- **WHEN** the service has said to go on with the start, and the machine later claims that the work never started
- **THEN** the attempt is held, no further attempt starts without a decision and a new approval, and the person who decides sees that the command may have started

#### Scenario: A machine asks for its input again after that
- **WHEN** the service has said to go on with the start, and the machine repeats its redemption before it reports a start and before the permit expires
- **THEN** the service releases no input, answers "stop" and says that it had already said to go on

#### Scenario: The answer before the start is lost
- **WHEN** the service has said to go on with the start, that answer is lost, and the machine sends the same report again
- **THEN** it gets the answer to go on again, as long as every condition still holds and its journal has no new line

#### Scenario: The start meets a recovery
- **WHEN** a stop was requested, the service's database is restored to a moment before that request, and the machine names the attempt as about to start during the freeze
- **THEN** the answer says to stop

### Requirement: A lost answer does not end a healthy job

A machine SHALL report until when its signed copy of the worker record holds. The service SHALL send
a new copy once that reported copy is in the second half of its time, whatever it has sent before.
[The rule on each contact](#requirement-each-contact-tells-a-machine-whether-to-go-on) SHALL still
apply, so the factory has to confirm the sign-out first. The service SHALL refuse a setting for the
offline limit that is shorter than 5 minutes, because a machine reports about once a minute.

#### Scenario: The answer with the new copy is lost
- **WHEN** the answer that carries a new signed copy does not arrive, and the machine makes contact again before the old copy ends
- **THEN** that answer carries a new copy too, and the job goes on

#### Scenario: The offline limit is too short
- **WHEN** the settings name an offline limit of 4 minutes
- **THEN** the service does not start and names the setting

### Requirement: A machine can notice that it was set back

A **journal mark** is the digest of the last line of a machine's journal. It is not the service's
own mark, which holds the number of its last change. The service SHALL keep the newest journal mark
of each machine beside its own mark, outside the database and its backups, and nowhere else. When
the journal marks are missing for a database that holds records, or one is missing for a machine
whose calls the database shows, the service SHALL NOT start.

Each call of a machine SHALL carry two journal marks: its newest one, and the one that the machine
believes the service has. When the service has another one, or none, it SHALL keep what it has and
SHALL answer with that. Such a call SHALL change nothing else, and under every other rule it SHALL
NOT count as a contact, a report or the use of a permit. When the two agree, the service SHALL first
have the machine's newest journal mark on the disk and SHALL only then carry out the call. The
service SHALL NOT judge what a journal mark means.

One call is the exception: the service SHALL accept the report of a lost journal with any journal
marks or none, SHALL keep the one that it has and SHALL take the machine out of service. When it has
none, it SHALL store in its place that this journal is lost.

#### Scenario: A machine was set back
- **WHEN** a machine calls after its disk was restored to an earlier moment
- **THEN** the service changes nothing and answers with the journal mark that it has, also when the machine calls a second time

#### Scenario: A machine reports that its journal is lost
- **WHEN** a machine that was set back, or that has no journal at all, reports the loss
- **THEN** the machine is out of service, the service keeps its journal mark, and a later health report with the old journal is still answered with that one

#### Scenario: An answer was lost
- **WHEN** the service stored a new journal mark, its answer was lost and the machine calls with the one before it
- **THEN** the service answers with the newer one, and the call counts once the machine names it

#### Scenario: The service stops halfway
- **WHEN** the service stops after it stored a machine's journal mark and before it carried out the call, and the machine calls again
- **THEN** the service answers with the newer one, and carries out the call once the machine names it

#### Scenario: The journal marks are gone
- **WHEN** the service starts with a database that shows a machine's calls, and that machine's journal mark is missing
- **THEN** it does not start and names what is missing, because it could no longer notice that the machine was set back

#### Scenario: Only the journal marks were set back
- **WHEN** the command has run, and then only what the service keeps outside its database and the machine's disk go back to a moment right after the redemption
- **THEN** the service tells the machine to stop, the command does not start a second time, and the attempt does not count as never started

#### Scenario: Only the database was restored
- **WHEN** the service's database is restored to an earlier moment and a healthy machine calls
- **THEN** the service still has that machine's newest journal mark, and the call is not refused for it

#### Scenario: A machine calls for the first time
- **WHEN** a machine that has never called in this test run says that the service has no journal mark
- **THEN** the service stores the first one and carries out the call

#### Scenario: The service forgot a machine
- **WHEN** the service's database and everything that it keeps outside were restored to a moment before a machine's first call, and the machine names a journal mark
- **THEN** the service answers that it has none, and accepts the call once the machine says so too

### Requirement: The test kit can serve a machine from outside

The test kit SHALL be able to start the service and its stand-ins for one combination test and to
keep them running for a real machine side elsewhere. It SHALL write the set-up file for that machine,
with an identity that belongs to this test run only. It SHALL be able to withdraw an approval, lose
an answer, request a stop and cut contact at a named step. It SHALL listen only on the address that
the test names and SHALL end, with its keys and records, when the test ends. Its made-up machine SHALL
use only what a real machine side gets.

#### Scenario: A machine joins the test
- **WHEN** a machine side starts with the set-up file of the running test
- **THEN** the service accepts its health report and can send it a job

#### Scenario: A machine from another test calls
- **WHEN** a machine side calls with a set-up file from an earlier test
- **THEN** the service refuses it, and the observer on the wire counts one refused call

#### Scenario: An answer is lost on purpose
- **WHEN** the test tells the kit to lose the answer to the next redemption
- **THEN** the service has stored the redemption, the machine side gets no answer, and it gets the same one once it repeats the call with the newer journal mark
