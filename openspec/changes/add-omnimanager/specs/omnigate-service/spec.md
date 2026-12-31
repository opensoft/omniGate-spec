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
ratifying this change, and they SHALL hold in the two test modes only. There the rule here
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
test run, except that the real clock MAY be used. Nothing else about the service SHALL differ
between the two modes. The input SHALL be made up.

#### Scenario: The settings ask for real work
- **WHEN** the service is started with the mode for real work
- **THEN** it does not start and says that this version does not offer that mode

#### Scenario: A combination test starts
- **WHEN** the service is started in the combination test mode with stand-ins and one real machine side of the same test run
- **THEN** it starts, and every permit and record names that mode

#### Scenario: A combination test names a real service
- **WHEN** the settings for a combination test name a real service for approvals, workers or leases
- **THEN** the service does not start and names the setting

## ADDED Requirements

### Requirement: A machine can check what the service sends

The service SHALL publish a format for every answer that it gives a machine, for the permit and for
the signed copy of the worker record, beside the format of what a machine sends. It SHALL publish
examples with their exact bytes, digests and signatures, made with keys that exist for the examples
only. A machine side in another programming language SHALL be able to pass them without omniGate's
code. A change that breaks a published example SHALL be named in the list of changes. These formats
SHALL be marked as provisional until openXfactory publishes the shared ones.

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
which it leaves. The service SHALL give out its public key when it starts.

A result SHALL be able to say that the command failed and why, and it then MAY carry no output. The
service SHALL record a failed result without an output and SHALL treat it like a refused one. A
proof that the work ended SHALL be able to say what ended the command and to carry the measured use.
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

#### Scenario: A machine is not fit
- **WHEN** a health report says that the machine is not fit while a job still runs there
- **THEN** the job may go on, an operator can see the reason and no further job is placed there

### Requirement: A lost answer does not end a healthy job

A machine SHALL report until when its signed copy of the worker record holds. The service SHALL send
a new copy once that reported copy is in the second half of its time, whatever it has sent before.
[The rule on each contact](#requirement-each-contact-tells-a-machine-whether-to-go-on) SHALL still
apply, so the factory has to confirm the sign-out first. The service SHALL refuse a setting for the
offline limit that is shorter than 5 minutes, because a machine reports about once a minute.

#### Scenario: The answer with the new copy is lost
- **WHEN** the answer that carries a new signed copy does not arrive, and the machine makes contact again before the old copy ends
- **THEN** that answer carries a new copy too, and the job goes on

### Requirement: A machine can notice that it was set back

A **journal mark** is the digest of the last line of a machine's journal. It is not the mark that the
service keeps outside its own database.

Each call of a machine SHALL carry two journal marks: its newest one, and the one that the machine
believes the service has. When the service has another one, or none, it SHALL keep what it has and
SHALL answer with that. Such a call SHALL change nothing else, and under every other rule it SHALL NOT
count as a contact, a report or the use of a permit. When the two agree, the service SHALL store the
newest journal mark together with whatever the call changes. The service SHALL NOT judge what a
journal mark means.

One call is the exception: the service SHALL accept the report of a lost journal with any journal
marks or none, SHALL keep the one that it has and SHALL take the machine out of service.

#### Scenario: A machine was set back
- **WHEN** a machine calls after its disk was restored to an earlier moment
- **THEN** the service changes nothing and answers with the journal mark that it has, also when the machine calls a second time

#### Scenario: A machine reports that its journal is lost
- **WHEN** a machine that was set back, or that has no journal at all, reports the loss
- **THEN** the machine is out of service, the service keeps its journal mark, and a later health report with the old journal is still answered with that one

#### Scenario: An answer was lost
- **WHEN** the service stored a new journal mark, its answer was lost and the machine calls with the one before it
- **THEN** the service answers with the newer one, and the call counts once the machine names it

#### Scenario: A machine calls for the first time
- **WHEN** a machine that has never called in this test run says that the service has no journal mark
- **THEN** the service stores the first one and carries out the call

#### Scenario: The service forgot a machine
- **WHEN** the service's database was restored to a moment before a machine's first call, and the machine names a journal mark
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
