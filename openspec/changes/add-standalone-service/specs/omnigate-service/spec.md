## ADDED Requirements

### Requirement: The service follows the Foundry rules at exact revisions

The omniGate service SHALL follow the shared Foundry rules in openXfactory and the Foundry's
working rules in openXfoundry-spec, each at one recorded revision. When a rule here and one
of those rules disagree, that rule SHALL apply. While either set of rules is not ratified,
the service SHALL NOT be offered for a combination test or for real work.

#### Scenario: A draft changes before it is ratified
- **WHEN** the ratified text of a rule differs from the recorded revision
- **THEN** the service is changed to follow the ratified text before any mode other than the standalone test is offered

#### Scenario: A rule here would allow more
- **WHEN** a rule here would allow something that a shared rule refuses
- **THEN** the service refuses it

### Requirement: The first service starts for standalone tests only

The service SHALL read its mode from its settings at start and SHALL NOT change it while it
runs. This version SHALL start only in the standalone test mode. It SHALL refuse to start
in any other mode and SHALL name the setting. The mode SHALL appear in every permit and
every record.

Every part that the service talks to SHALL prove an identity that was issued for that one
test run. The service SHALL refuse to start while its settings name a part without that
identity, and SHALL NOT use an answer from such a part. The service SHALL create its own
signing keys at each start and SHALL refuse a key that its settings supply.

#### Scenario: The settings ask for real work
- **WHEN** the service is started with the mode for real work or for a combination test
- **THEN** it does not start and says that this version does not offer that mode

#### Scenario: A test names a real service
- **WHEN** the settings for a standalone test name a part that has no identity from this test run
- **THEN** the service does not start and names the setting

#### Scenario: A test is given a key
- **WHEN** the settings supply a signing key
- **THEN** the service does not start

#### Scenario: A part from another test answers
- **WHEN** a part with an identity from another test run answers while the service runs
- **THEN** the service does not use the answer, and nothing starts because of it

### Requirement: The first service runs one kind of job

The service SHALL accept a job that runs one fixed command at the standard class, at
isolation level 1, in exactly one ring, on a host outside the governed estate. It SHALL
refuse every other kind of job before it reserves capacity, and the refusal SHALL name what
is not supported. A request SHALL name its version and each need that it has. The service
SHALL refuse a version or a need that it does not know.

#### Scenario: A job asks for an agent
- **WHEN** a request names an agent, a model, a provider or a key reference
- **THEN** the service refuses it before it reserves capacity and names the unsupported need

#### Scenario: A job names no usable ring
- **WHEN** a request names no ring, more than one ring or a ring that no eligible machine has selected
- **THEN** the service refuses it or lets it wait, and never places it in another ring

#### Scenario: A job states a need that has no rule yet
- **WHEN** a request states an urgency, a place where its data must stay or a need for special hardware
- **THEN** the service refuses it as unsupported and reserves nothing

#### Scenario: A job would change an outside service
- **WHEN** a request asks for a change to an outside service
- **THEN** the service refuses it

### Requirement: A repeated request creates one job

The service SHALL bind each submission to the caller's scope, an operation ID and the digest
of the request. An identical repeat from an authorized caller SHALL return the first
receipt. Changed content under the same operation ID SHALL conflict. The service SHALL check
who is calling and what that caller may see on every operation, including a repeat and a
read.

#### Scenario: The answer to a submission is lost
- **WHEN** a caller sends the same request again with the same operation ID
- **THEN** the caller gets the first receipt and there is still one job

#### Scenario: The content changes under one operation ID
- **WHEN** a caller sends different content with an operation ID that was used before
- **THEN** the service answers with a conflict and creates no job

#### Scenario: A caller without access asks about a job
- **WHEN** a caller that may not see a job asks for its status, its evidence or its receipt
- **THEN** the service refuses without showing whether the job exists

### Requirement: Placement and reservation are one step

The service SHALL choose the worker and the machine for an attempt. It SHALL create the
attempt and reserve capacity on the worker, the machine and the ring in one database
transaction. A job SHALL have at most one open attempt, and the database itself SHALL
refuse a second one. Attempt numbers within a job SHALL only go up.

The service SHALL issue no permit before the factory has signed the worker out to the
chosen machine. When the factory refuses, the service SHALL close the attempt as never
started and release its reservation once. While no answer arrives, it SHALL keep the
attempt open and repeat the same request.

#### Scenario: Two jobs compete for the last place
- **WHEN** two jobs are placed at the same time and capacity is left for one
- **THEN** one reservation succeeds, the other job waits, and the recorded use stays within every limit

#### Scenario: The factory refuses the sign-out
- **WHEN** the factory's record shows the worker signed out elsewhere
- **THEN** no permit is issued, no input is released and the reservation is released once

#### Scenario: The factory does not answer
- **WHEN** no answer to a sign-out request arrives
- **THEN** no permit is issued, the attempt stays open and the same request is repeated

### Requirement: One permit allows one start

The service SHALL issue one expiring, single-use permit for each attempt. The permit SHALL
bind what the shared rules list, as far as this version uses it, and the digest of the
approved work order. When a machine redeems a permit, the service SHALL check again that
the approval, the ring membership and selection, the consent, the lease, the sign-out and
the reservation are current. When a check fails, it SHALL release no input.

The service SHALL refuse a permit that was redeemed before, has expired or is shown by
another machine, and SHALL record each such use. When the same machine repeats a redemption
with the same one-time value before it reports a start, the service SHALL give the same
answer. A permit that expires without a redemption SHALL close the attempt as never started
and SHALL release its reservation once.

#### Scenario: The approval is withdrawn just before the start
- **WHEN** the approval is withdrawn after the launch and before the redemption
- **THEN** the redemption fails, no input is released, nothing starts and the refusal is recorded

#### Scenario: A permit is used wrongly
- **WHEN** a permit is shown a second time, after its expiry or by another machine
- **THEN** the service refuses it, releases no input and records the use

#### Scenario: The answer to a redemption is lost
- **WHEN** the same machine redeems again with the same one-time value before it reports a start
- **THEN** it gets the same answer and one start at most is possible

#### Scenario: A permit expires unused
- **WHEN** a permit passes its expiry with no redemption
- **THEN** the attempt closes as never started and its reservation is released once

### Requirement: A lost answer or a restart never causes a second start

The service SHALL store each change before it sends the answer. After a restart it SHALL
continue from its records and SHALL rely on nothing that was held in memory alone. It SHALL
store each call that another service must receive with the change that causes it, and SHALL
repeat that call until it is confirmed. The recovery number SHALL be kept outside the
database, and the service SHALL refuse a permit that was issued under a lower number.

A launcher's report SHALL count as an observation only. The service SHALL NOT send an
attempt to a second launcher. Only evidence from the machine, an unused expired permit or a
recorded decision SHALL close an attempt.

#### Scenario: The service restarts during a job
- **WHEN** the service stops and starts again at any step between the submission and the recorded result
- **THEN** the job continues from its records and one start at most is seen

#### Scenario: A launcher delivers twice
- **WHEN** a launch request for one attempt reaches the machine more than once
- **THEN** one start occurs and each later delivery is refused and recorded

#### Scenario: A launcher stays silent
- **WHEN** a launcher gives no answer after a possible delivery
- **THEN** the service waits for the redemption or for the permit's expiry and resends nothing through another launcher

#### Scenario: The database is restored to an earlier time
- **WHEN** the service starts with a database from before a permit was redeemed
- **THEN** it starts frozen, the recovery number goes up and the earlier permit is refused

### Requirement: Results and stop requests are checked

A request to stop SHALL have the same effect however often it is sent. The service SHALL
keep a request to stop apart from a confirmed stop, and SHALL keep the capacity until the
machine proves the end, a permit expires unused or no permit was issued.

Before the service verifies a result, it SHALL check the attempt number, the worker, the
machine, the digests of input and output and the current approval. It SHALL record a late,
repeated or conflicting result and SHALL NOT use it. When an attempt closes, the service
SHALL report the end to the factory until the factory confirms it. An attempt whose end is
uncertain SHALL be held, and passing time SHALL NOT close it, release its capacity or start
another attempt.

#### Scenario: A stop request meets a finished job
- **WHEN** a request to stop is waiting and the machine reports the result
- **THEN** one final outcome is recorded with both events, and the capacity is released once

#### Scenario: A closed attempt reports a result
- **WHEN** a result carries the number of a closed or earlier attempt
- **THEN** it is recorded and changes neither the accepted state nor any reservation

#### Scenario: The machine is cut off after the redemption
- **WHEN** a permit was redeemed and neither the machine nor its launcher answers
- **THEN** the attempt is held, its capacity stays reserved and no second attempt starts

### Requirement: A factory changes settings and never code

Everything that differs between factories SHALL come from settings: its rings, worker
profiles, machines, limits and the parts that the service talks to. The service SHALL
refuse to start with a setting that would allow more than a shared rule allows. Real
settings, machine details and keys SHALL stay out of omniGate's public repositories.

#### Scenario: Three kinds of factory
- **WHEN** the same tests run with made-up settings for three different kinds of factory
- **THEN** they pass each time with the same code

#### Scenario: A setting would allow more
- **WHEN** a setting gives a limit above the one that a shared rule fixes
- **THEN** the service does not start and names the setting

### Requirement: The service is tested alone, with counted effects

The service's tests SHALL pass from a public checkout with no key, no other Foundry
repository and no connection outside the test environment, once the listed dependencies are
installed. They SHALL use the same code and the same kind of database as real work. An
observer that the service cannot influence SHALL count every start and every release of
input. A required test that is skipped, interrupted or without a result SHALL count as
failed.

The test kit SHALL hold a deliberately broken version for each group of tests and SHALL
name the test that must notice it. A broken version SHALL refuse settings for real work.

Until openXfactory publishes the shared formats and stand-ins, the service SHALL use its own
and SHALL mark each as provisional. It SHALL replace each one in the change that adopts the
shared one.

#### Scenario: A developer tests the service alone
- **WHEN** a developer starts the service and its stand-ins from a public checkout
- **THEN** a made-up job goes from the request to a recorded result with one start and one release of input

#### Scenario: A broken version is tested
- **WHEN** the tests run against the version that accepts a used permit a second time
- **THEN** the named test fails

#### Scenario: A shared format is published
- **WHEN** openXfactory publishes the shared format for the permit
- **THEN** the change that adopts it removes the provisional one
