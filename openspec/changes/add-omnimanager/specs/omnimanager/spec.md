# omnimanager Specification

## Purpose
Say what the first version of omniManager does on a machine, what it refuses and how it is tested.

**omniManager** is the program on each machine. It asks omniGate for work, chooses a worker copy,
runs the job and proves the end. The [omniGate service](../omnigate-service/spec.md) calls it the
machine side. Attempt, permit, choice, worker copy, journal, redeemed, never started and ended mean
what that specification says. These words are added here:

- **Test machine:** a throwaway Windows machine that is made for one combination test and deleted after it.
- **Set-up file:** the one file that tells a test machine which test it belongs to.
- **Slot:** the space in which one job runs. This version has one.
- **Slot tool:** the small program inside Linux that prepares, starts, stops and empties the slot.
- **Command file:** a small file that defines one fixed command: its container image by digest, the program and its arguments, its inputs and its output. The digest of this file is the `command` in a permit.
- **Journal mark:** the digest of the journal's last line. Each line holds the digest of the line before it, so one journal mark stands for the whole journal up to there.
- **Not fit:** the machine asks for no work and says why in its health report.

## ADDED Requirements

### Requirement: This version runs in a combination test only

omniManager SHALL start only on a test machine with a set-up file for a combination test. It SHALL
refuse to start on a machine that is joined to an organization, managed by a device service or
holding a host identity or lease of an enrollment service, and SHALL name the reason. It SHALL
accept one set-up file for the life of the machine. It SHALL take no permit whose mode, test run,
machine or lease differs from that file. This version SHALL offer no way to enroll a machine for
real work and no setting that turns any of these checks off.

#### Scenario: The machine is managed
- **WHEN** omniManager is started on a machine that shows any one of these three signs
- **THEN** it does not start, contacts nobody and names the sign

#### Scenario: A second set-up file arrives
- **WHEN** a test machine that has a set-up file is given another one
- **THEN** omniManager refuses it and keeps the first

#### Scenario: A set-up file is for real work
- **WHEN** a set-up file names the mode for real work or an enrollment service
- **THEN** omniManager refuses it and does not start

#### Scenario: A permit for real work arrives
- **WHEN** a permit names the mode for real work or another test run
- **THEN** omniManager refuses it, starts nothing and records the refusal

### Requirement: The set-up file holds everything that the test decides

The set-up file SHALL name the test run, omniGate's address and public key, the machine's identity,
its lease with an end time, its worker copies with their binding revisions, the executor, the
machine's limits and the command files. omniManager SHALL refuse to start when a part is missing or
unknown, and SHALL name it. It SHALL trust no key, address, worker copy, executor or command from
anywhere else. The set-up file SHALL be readable by omniManager's own account and by administrators
only.

#### Scenario: A part is missing
- **WHEN** the set-up file names no public key of omniGate
- **THEN** omniManager does not start and names the missing part

#### Scenario: A command is not known
- **WHEN** a permit names a command digest that no command file on the machine has
- **THEN** omniManager starts nothing, and returns the permit unused with its proof

### Requirement: Only omniManager opens a connection

omniManager SHALL open every connection itself, one call at a time, and only to the address in the
set-up file. None of the three programs SHALL open a network port, offer a remote command or take an
order from any other program on the machine or in the slot. omniManager SHALL accept only the helper
on its channel into Linux, and the helper SHALL obey only a channel that belongs to omniManager's
account.

#### Scenario: Someone looks for a way in
- **WHEN** the open network ports of the test machine are listed with their owners
- **THEN** none belongs to one of the three programs

#### Scenario: Another program sends an order
- **WHEN** a program under another account connects to omniManager's channel
- **THEN** the connection is refused and nothing starts

#### Scenario: Another program pretends to be omniManager
- **WHEN** a program under another account opens a channel with the same name while omniManager is down
- **THEN** the helper passes none of its orders on

### Requirement: Three programs with separate rights

The machine side SHALL consist of omniManager, a Linux helper and the slot tool, each under its own
account. omniManager SHALL be the only one that holds the machine's key, the set-up file and the
journal. The helper SHALL keep Linux running while nobody is signed in and SHALL carry only the
orders to prepare, start, extend, look, stop and empty. The slot tool SHALL know no other order and
SHALL carry out one at a time. The account that runs a job SHALL have no rights over any of the three.

#### Scenario: The helper looks for the key
- **WHEN** a program under the helper's account or the job's account tries to open the key, the set-up file or the journal
- **THEN** Windows or Linux refuses it

#### Scenario: Windows starts with nobody signed in
- **WHEN** the test machine starts and nobody signs in
- **THEN** Linux is ready within 5 minutes and stays ready for an hour without work, and omniManager asks for work

### Requirement: omniManager takes work only when the machine is fit

Before each request for work, omniManager SHALL check that its lease is current, the slot is empty,
omniGate has confirmed the end of every earlier attempt, Linux and the slot tool answer, the journal
can be written, enough disk is free and its clock differs by at most 2 seconds from the time at which
omniGate's last answer left. When a check fails, the machine SHALL be not fit.

omniManager SHALL report its health and its worker copies at least once a minute while omniGate can
be reached. The limits of the machine SHALL come from the set-up file, and the free capacity from a
measurement. The report SHALL say that the limits are enforced only after the slot tool has read
them back from Linux. While a job may still run, the reading from before its start SHALL stand until
a newer one says otherwise. A report SHALL NOT guess.

#### Scenario: Linux has stopped
- **WHEN** Linux does not answer
- **THEN** omniManager reports the machine as not fit with that reason, and asks for work again once Linux is back

#### Scenario: The clock is wrong
- **WHEN** the machine's clock differs from omniGate's time by more than 2 seconds
- **THEN** the machine is not fit, and no permit is shown until the clock is right

#### Scenario: Health during a job
- **WHEN** a job runs for 5 minutes with contact
- **THEN** omniGate gets a health report in each of those minutes

### Requirement: A permit is checked before it is used

omniManager SHALL fetch each permit from omniGate itself. Before it shows the permit, it SHALL
check omniGate's signature, that the permit names this machine, lease, mode and test run and has
not expired, that the class and level are ones that it offers, and that every need the permit marks
as unused stays unused. It SHALL refuse an attempt number that is equal to or lower than the highest
one in its journal for that job, except to go on with its own entry that has not started. A permit
that fails a check SHALL start nothing.

#### Scenario: Somebody else signed the permit
- **WHEN** a permit has a signature that omniGate's public key does not confirm
- **THEN** omniManager starts nothing and records the refusal

#### Scenario: The permit has expired
- **WHEN** a permit has passed its expiry before omniManager shows it
- **THEN** omniManager does not show it, starts nothing, closes the attempt in its journal and sends its proof

#### Scenario: An old attempt comes back
- **WHEN** a permit has a lower attempt number than one that the journal holds for that job
- **THEN** omniManager starts nothing for it

#### Scenario: A permit asks for more
- **WHEN** a permit has another class or level than this version offers
- **THEN** omniManager starts nothing, and returns the permit unused with its proof

### Requirement: The journal is written before the step

omniManager SHALL create the journal once, when it accepts the set-up file. It SHALL write its
intent, and SHALL have it on disk, before it shows a permit, before it orders a start and before it
sends a proof. It SHALL also write down what omniGate has confirmed, the time at which it sent the
last call that omniGate answered during a job and the end of the newest signed copy of the worker
record. Entries SHALL only be added and never changed. An unfinished last line SHALL count as a step
that was not taken, and omniManager SHALL cut it off before it writes the next one.

When omniGate asks for the journal, omniManager SHALL send for each attempt the steps that were
taken and the proof of its end.

#### Scenario: The power fails while a line is written
- **WHEN** the machine stops in the middle of the journal's last line and starts again
- **THEN** omniManager treats that step as not taken and goes on from the line before it

#### Scenario: omniGate was restored
- **WHEN** omniGate asks for the journal after a recovery
- **THEN** omniManager sends every attempt with its steps and proofs, also when omniGate has gone back to before this machine's first call

### Requirement: A machine that was set back takes no more part

Each call to omniGate SHALL carry two journal marks: the newest one, and the one that omniGate had
from this machine as far as omniManager knows. When omniGate has another one, it does nothing with
the call and answers with its own. omniManager SHALL then look for that journal mark in its journal.
When it is there, only an answer was lost, and omniManager SHALL make the call again with it. When
omniGate has none, that SHALL count as the beginning of the journal. After every start of
omniManager, its first call SHALL be a health report, and it SHALL order no start before omniGate has
accepted one.

The journal SHALL count as lost when omniGate's journal mark is not in it, when it is missing
although a set-up file was accepted or omniGate has a journal mark, or when it is damaged anywhere
but in an unfinished last line. omniManager SHALL then stop any work in the slot, report the loss,
send no proof and ask for no work again. It SHALL repeat that report until omniGate has confirmed it,
and SHALL NOT take over omniGate's journal mark. In this version a loss is final: the test machine is
replaced.

#### Scenario: The machine is set back to the middle of an attempt
- **WHEN** the disk of the test machine is restored to a moment after the input was received and before the start, although the command has run since
- **THEN** omniManager reports a lost journal, starts nothing and claims nothing about that attempt

#### Scenario: Nobody heard of the start before the machine was set back
- **WHEN** the command has started, contact is lost before the start is reported, and the disk is then restored to a moment before the start
- **THEN** omniManager reports a lost journal, and the command does not start a second time

#### Scenario: The machine is set back to before an attempt
- **WHEN** the disk is restored to a moment before the machine showed the permit of an attempt
- **THEN** omniManager reports a lost journal, starts nothing and asks for no work

#### Scenario: The first answer after that is lost
- **WHEN** a machine that was set back makes its first call and the answer does not arrive
- **THEN** its next call gets the same journal mark from omniGate, and omniManager reports a lost journal

#### Scenario: Only an answer was lost
- **WHEN** omniGate has a newer journal mark than omniManager expects, and it is in the journal
- **THEN** omniManager makes the call again with it and goes on

#### Scenario: A new machine makes its first call
- **WHEN** a new test machine has accepted its set-up file and omniGate has no journal mark from it
- **THEN** its empty journal counts as right, and it can take work

#### Scenario: A line in the middle is damaged
- **WHEN** a line other than the last one does not fit the digest in the line after it
- **THEN** omniManager reports a lost journal and asks for no work

### Requirement: omniManager chooses a worker copy and waits for the answer

omniManager SHALL choose one worker copy from its set-up file that has the profile in the permit and
does no other work, and the executor from that file. It SHALL show the choice with the permit, a new
one-time value and a fresh proof of the machine. While omniGate says to ask again, it SHALL repeat
the same choice and the same one-time value with a new proof. When omniGate refuses the choice
because of the choice itself, omniManager MAY show another fitting copy with a new one-time value,
until three choices or the lower number that omniGate allows have been refused for that cause. When
the refusal had another cause, it SHALL show the same copy again with a new one-time value until the
permit expires. When no copy or no choice is left, it SHALL return the permit with its proof that
the work never started.

It SHALL act on no input before omniGate has said to start. Once it has closed an attempt, it SHALL
refuse any input that still arrives for it.

#### Scenario: The answer is lost
- **WHEN** omniGate's answer to a shown permit does not arrive
- **THEN** omniManager repeats the same choice with the same one-time value, and one start at most follows

#### Scenario: No copy fits
- **WHEN** no worker copy in the set-up file has the profile that the permit names
- **THEN** omniManager closes the attempt in its journal and returns the permit unused

#### Scenario: The choices are used up
- **WHEN** omniGate has refused three choices for one permit because of the choice itself, and a fourth copy would fit
- **THEN** omniManager shows no fourth choice and returns the permit unused with its proof

#### Scenario: Launches are frozen for a moment
- **WHEN** omniGate refuses the only fitting copy because launches are frozen, and the freeze ends before the permit expires
- **THEN** omniManager shows the same copy again, the job runs and the permit was not returned

#### Scenario: Input arrives after the attempt was closed
- **WHEN** a late answer brings input for an attempt that omniManager has closed
- **THEN** omniManager keeps none of it and starts nothing

#### Scenario: omniGate says to stop
- **WHEN** omniGate answers a shown permit with an order to stop
- **THEN** omniManager starts nothing, closes the attempt in its journal and sends its proof

### Requirement: Input is checked before the start

omniManager SHALL compare the digests of the input, the work order and the command with the permit
before it orders a start. When one differs, it SHALL start nothing, SHALL close the attempt in its
journal and SHALL report that it received the input. It SHALL keep input in memory only, until the
journal says that the input was received. Input that is lost from memory before that counts as not
received. This version SHALL accept text input of at most 1,000,000
characters. The input SHALL reach the command as files that it can read and cannot change.

#### Scenario: The input was changed
- **WHEN** the input that arrives has another digest than the permit names
- **THEN** no container starts, and omniGate gets the proof that the work ended without a start

#### Scenario: The input is too large
- **WHEN** the input is larger than the limit
- **THEN** no container starts, and the attempt closes in the same way

#### Scenario: omniManager stops as the input arrives
- **WHEN** omniManager is ended by force after the input arrived and before the journal says so
- **THEN** nothing of the input is on the disk or in the slot

### Requirement: One attempt starts at most once

omniManager SHALL write to the journal that it is about to start. It SHALL then make a health report
that carries this journal mark, and SHALL give the order only after omniGate has accepted it and said
to go on. It SHALL order no start after the start deadline in the permit. After any interruption it
SHALL NOT order a start for an attempt that the journal says it was about to start. For an earlier
attempt it SHALL first show the same permit with the same choice and one-time value again, and SHALL
go on only with what that answer brings. When the permit has expired, it SHALL close the attempt and
send its proof. It SHALL report the start once the
container runs, and SHALL repeat that report until omniGate has confirmed it.

The slot tool SHALL keep its own list of attempts and SHALL write an attempt down before it starts
it. An order to start SHALL name the start deadline. An order to stop or to empty SHALL close the
attempt in that list for good. The slot tool SHALL refuse to start an attempt that is already in its
list, is closed or is past its start deadline.

#### Scenario: omniManager is stopped at any step
- **WHEN** omniManager is ended by force after each journal line in turn and starts again
- **THEN** the container engine's own events show at most one start for the attempt

#### Scenario: Windows restarts during the job
- **WHEN** the test machine restarts while the command runs
- **THEN** the command is not started again, the slot is emptied and omniGate gets the proof that the work ended

#### Scenario: Only omniManager restarts
- **WHEN** omniManager restarts while the command keeps running, or after it has finished
- **THEN** it finds the attempt through the slot tool, applies its limits again and reports its result

#### Scenario: omniManager comes back too late
- **WHEN** omniManager stops after it received the input and comes back after the start deadline
- **THEN** it starts nothing, closes the attempt and sends its proof

#### Scenario: An order arrives late
- **WHEN** an order to start reaches the slot tool after the attempt was closed there
- **THEN** the slot tool refuses it, and no container starts

### Requirement: The command runs in one fixed sandbox

Each command SHALL run in a new container with one fixed set of limits. The container SHALL have no
network, no administrator rights, no Windows files, no container engine socket and no writable part
except one output folder of limited size. It SHALL have limits on processors, memory, number of
processes, run time and output. The slot tool SHALL set these limits from outside the job's account.
Before the command begins, it SHALL read the container's settings back from the engine and the
limits back from Linux itself, and SHALL start nothing when one differs. The image SHALL be on the
machine already and SHALL be named by its digest. A setting of the sandbox SHALL NOT come from the
permit, the input or omniGate.

These limits SHALL NOT count as escape test evidence. In a combination test that evidence is made
up, and the input is too. A real machine still needs a set of limits that has passed those tests.

#### Scenario: A setting differs
- **WHEN** the engine or Linux shows a network, a right, a folder or a limit that the fixed set does not have
- **THEN** the command does not begin, and the attempt closes with the reason

#### Scenario: The command looks around
- **WHEN** the command tries to open a Windows drive, the container engine or any network address
- **THEN** each try fails, and the job still ends normally

#### Scenario: The command uses too much
- **WHEN** the command in turn needs more processor time, memory, processes, time or output than its limit
- **THEN** each limit holds, the command is slowed or ended, and omniManager and Windows keep working

### Requirement: Work stops at the earliest limit

omniManager SHALL stop the command at the earliest of these: an order from omniGate to stop, the run
deadline, the end of the lease, the end of the signed copy of the worker record, or the offline
limit, counted from the moment when omniManager sent the last call that omniGate answered. A restart
of omniManager SHALL NOT begin any of these again. It SHALL measure time with a clock that keeps
counting while the machine sleeps, and SHALL check every limit on waking before anything else.

omniManager SHALL give the slot tool the earliest of these times with the start. It SHALL extend that
time only after an answer from omniGate, and never beyond the run deadline. The slot tool SHALL stop
the command at that time by itself.

#### Scenario: The network is cut
- **WHEN** the machine loses omniGate during a job and the offline limit passes
- **THEN** the command is stopped and the slot is emptied, and omniGate gets the proof at the next contact

#### Scenario: An answer is slow
- **WHEN** omniGate's last answer arrives 20 seconds after its call was sent, and contact is then lost
- **THEN** the offline limit counts from the moment of the call, so the command stops 20 seconds earlier than the answer alone would suggest

#### Scenario: A job takes longer than the offline limit
- **WHEN** a job runs for twice the offline limit and contact never breaks
- **THEN** the job ends normally

#### Scenario: The network comes back in time
- **WHEN** contact returns before the offline limit and omniGate says to go on
- **THEN** the job goes on and its result is delivered once

#### Scenario: omniGate says to stop during the job
- **WHEN** an answer from omniGate orders a stop for the running attempt
- **THEN** the command is stopped, the slot is emptied and the proof is sent

#### Scenario: Another limit comes first
- **WHEN** the run deadline, the end of the lease and the end of the signed copy each in turn come first while omniGate can be reached
- **THEN** the command is stopped at that time each time

#### Scenario: omniManager stays away
- **WHEN** omniManager is stopped during a job and does not come back
- **THEN** the slot tool stops the command at the last time that it was given

#### Scenario: The machine sleeps past a limit
- **WHEN** the clock shows on waking that the offline limit has passed
- **THEN** the command is stopped before omniManager makes any call

### Requirement: The end is proven and not claimed

omniManager SHALL send a proof that the work ended only after the slot tool has closed the attempt
in its list and omniManager has closed it in the journal. The proof SHALL say that nothing remains
only after the slot tool has removed the container and its files and has then looked and found none
left. Otherwise the proof SHALL say that something may remain, and the machine SHALL be not fit. Once
the slot is empty, omniManager SHALL send a second proof that says so.

omniManager SHALL store the result on its own disk before the slot is emptied, and SHALL delete it
once omniGate has confirmed it. It SHALL repeat a result or a proof until then, also after a restart.
When omniGate answers that a message is malformed or that it does not count a proof, the machine
SHALL be not fit and SHALL say why. omniManager SHALL repeat such a message only when omniGate says
that it can still count later.

#### Scenario: The command leaves something behind
- **WHEN** a command leaves a file and a process behind in the slot
- **THEN** both are gone before the proof says that nothing remains, and the next job finds neither

#### Scenario: Emptying the slot fails at first
- **WHEN** the slot tool cannot remove a file of the attempt, and can remove it later
- **THEN** the first proof says that something may remain, a second one says that nothing remains, and only then omniGate can place work there again

#### Scenario: The confirmation is lost
- **WHEN** omniGate's answer to a result or a proof does not arrive, or omniManager stops before it does
- **THEN** omniManager sends the same one again before it asks for work, and omniGate records one outcome

#### Scenario: omniManager stops before the result is sent
- **WHEN** omniManager is ended by force after the slot was emptied and before the result was sent
- **THEN** it sends the complete result after its next start

#### Scenario: omniGate does not count the proof
- **WHEN** omniGate accepts the call and answers that the proof does not count
- **THEN** the machine is not fit, and omniManager names that attempt in its health report

### Requirement: A result says only what was measured

A result SHALL carry everything that omniGate compares: the accepted choice, the source, ring and
profile, the actions, addresses and scope of the work order, the digests of command, input and
output, the exit code and the named evidence. It SHALL carry the measured time, processor use and
memory. omniManager SHALL take the first part from the permit and omniGate's answer. It SHALL leave
out a value that it could not measure and SHALL NOT fill it in.

omniManager SHALL send a result only when the command ended by itself, as a success or a failure. When
a limit, an order to stop, lost contact or a restart ended it, the run has no outcome. omniManager
SHALL then send no result, and its proof SHALL say what ended the command and carry the measured use.

omniManager SHALL take only one ordinary text file from the slot as the output, of at most 1,000,000
characters and small enough for one message to omniGate. When there is none, the result SHALL say
that the command failed and why, and SHALL carry no output. The output and the log SHALL stay out of
omniManager's own log.

#### Scenario: Memory was not measured
- **WHEN** Linux gives no value for memory
- **THEN** the result has no value for it, and omniGate marks it as missing

#### Scenario: A time limit ends the command
- **WHEN** the command is stopped at its run time or at any limit of the attempt, and has already written an output file
- **THEN** omniManager sends no result and keeps nothing of the output, and its proof names that limit

#### Scenario: The command fails by itself
- **WHEN** the command ends with an exit code that is not zero and leaves a usable output file
- **THEN** omniManager reports the result with that exit code

#### Scenario: The output cannot be used
- **WHEN** the command leaves a link, a folder, a device, a text that is too long or one with a forbidden character in place of its output file
- **THEN** omniManager takes nothing from it, reports the command as failed with the reason, and omniGate records that report

### Requirement: omniManager is tested alone and then with omniGate

omniManager SHALL first pass its own tests with a stand-in for omniGate and a stand-in for the slot
tool, from a public checkout, with no key and no outside connection. It SHALL then pass the
combination test: the real omniGate service, the real omniManager and the real slot tool on a test
machine. The network of that test SHALL reach nothing except its own machines. An observer that
omniManager cannot influence SHALL count each start, from the container engine's own events. A test
that is skipped or gives no result SHALL count as failed. The tests SHALL have deliberately broken
versions, and each SHALL name the test that must notice it.

A pass of the combination test SHALL say nothing about the isolation of a real machine, its
enrollment or its installation.

#### Scenario: One job goes all the way
- **WHEN** one approved job with made-up input is submitted in the combination test
- **THEN** omniGate records one verified result, and the observer counts one start and one release of input

#### Scenario: The test machine looks for the outside
- **WHEN** a program on the test machine tries to reach an address outside the test's own network
- **THEN** it gets no answer

#### Scenario: A broken version is tested
- **WHEN** the tests run against a version that orders the start before it writes the journal
- **THEN** the named test fails

#### Scenario: The test ends
- **WHEN** the combination test is over
- **THEN** the test machine and its keys are deleted, and the record names the exact versions that were tested
