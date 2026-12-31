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
- **omniSupervisor:** the service inside Linux that prepares, starts, watches, stops and empties the slot.
- **omniKeeper:** the small program in Windows that keeps Linux running and passes orders to omniSupervisor.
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
- **THEN** omniManager does not show the permit, starts nothing, and returns it unused with its proof

### Requirement: Only omniManager opens a connection

omniManager SHALL open every connection itself, one call at a time, and only to the address in the
set-up file. None of the three programs SHALL open a network port, offer a remote command or take an
order from any other program on the machine or in the slot. The one exception is the short command
with which omniKeeper hands an order to omniSupervisor as root inside Linux. omniManager SHALL
accept only omniKeeper on its channel into Linux and SHALL refuse every program on another machine
there. omniKeeper SHALL obey only a channel that belongs to omniManager's account.

#### Scenario: Someone looks for a way in
- **WHEN** the open network ports of the test machine are listed with their owners
- **THEN** none belongs to one of the three programs

#### Scenario: Another program sends an order
- **WHEN** a program under another account connects to omniManager's channel
- **THEN** the connection is refused and nothing starts

#### Scenario: Another machine tries the channel
- **WHEN** a program on the test server tries to open omniManager's channel over the network, also with the name and password of an account of the test machine
- **THEN** the connection is refused and nothing starts

#### Scenario: Another program pretends to be omniManager
- **WHEN** a program under another account opens a channel with the same name while omniManager is down
- **THEN** omniKeeper passes none of its orders on

### Requirement: Three programs with separate rights

The machine side SHALL consist of omniManager, omniKeeper and omniSupervisor, each under its own
account. omniManager SHALL run in Windows and outside Linux. It SHALL be the only one that holds the
machine's key, the set-up file and the journal. omniKeeper SHALL keep Linux running while nobody is
signed in, SHALL start it again by itself when it ends and SHALL pass on only the orders to prepare,
start, extend, look, stop and empty. It SHALL read only the name of an order and how long to wait
for its answer, SHALL pass the content on unchanged and SHALL pass each order on at most once. When
no answer comes in that time, it SHALL give up waiting and answer with an error. It SHALL carry out
one order itself, also while another one waits: to end Linux. omniSupervisor SHALL take orders only
from root inside Linux, SHALL know no other order and SHALL carry out one at a time. Only an order
to stop SHALL NOT wait for another one. The account that runs a job SHALL have no rights over any of
the three.

#### Scenario: omniKeeper looks for the key
- **WHEN** a program under omniKeeper's account or the job's account tries to open the key, the set-up file or the journal
- **THEN** Windows or Linux refuses it

#### Scenario: omniKeeper does not read the content
- **WHEN** an order with a known name has a content that is no valid message
- **THEN** the same bytes arrive at omniSupervisor, which refuses them

#### Scenario: omniKeeper gets an order that it does not know
- **WHEN** an order with another name than these seven arrives at omniKeeper
- **THEN** it passes nothing on and answers with an error

#### Scenario: Windows starts with nobody signed in
- **WHEN** the test machine starts and nobody signs in
- **THEN** Linux is ready within 5 minutes and stays ready for an hour without work, and omniManager asks for work

#### Scenario: Linux ends while Windows keeps running
- **WHEN** Linux is shut down, Windows keeps running and nobody does anything
- **THEN** omniKeeper has Linux ready again within 5 minutes, and omniManager asks for work again

### Requirement: omniManager takes work only when the machine is fit

Before each request for work, omniManager SHALL check that its lease is current, the slot is empty,
omniGate has confirmed the end of every earlier attempt, Linux and omniSupervisor answer, the journal
can be written, enough disk is free and both clocks are right. When a check fails, the machine SHALL
be not fit.

omniManager SHALL judge its own clock by the last answer of omniGate that arrived within 1 second.
The clock is right when the time in that answer is no more than 2 seconds before the call was sent
and no more than 2 seconds after the answer arrived. A slower answer SHALL leave that judgment as it
was, and before the first one after a start of omniManager the clock SHALL NOT count as right.
omniSupervisor SHALL name Linux's time in each answer, and that clock is right when it differs from
omniManager's by at most 2 seconds.

Linux SHALL get no drive or folder of Windows and SHALL NOT be able to start a Windows program. After
each start of Linux, before the next request for work and before it prepares anything, omniSupervisor
SHALL look for such a folder. It SHALL then check the digest of a harmless Windows program and try to
start it. Only the refusal that a machine gives when Windows programs are switched off SHALL count as
right. After a folder, a start, another error or another digest, the machine SHALL be not fit. A
setting or an entry in Linux SHALL NOT count in place of that try.

omniManager SHALL report its health and its worker copies at least once a minute while omniGate can
be reached. The limits of the machine SHALL come from the set-up file, and the free capacity from a
measurement. The report SHALL say that the limits are enforced only after omniSupervisor has read
them back from Linux. While a job may still run, the reading from before its start SHALL stand until
a newer one says otherwise. A report SHALL NOT guess.

#### Scenario: Linux has stopped
- **WHEN** Linux does not answer
- **THEN** omniManager reports the machine as not fit with that reason, and asks for work again once Linux is back

#### Scenario: Linux can reach into Windows
- **WHEN** Linux is set up with a Windows folder in it, or so that it can start Windows programs, each in turn
- **THEN** omniManager reports the machine as not fit with that reason and asks for no work

#### Scenario: The try itself fails
- **WHEN** the harmless Windows program is missing or was changed
- **THEN** the machine is not fit, because nothing was shown

#### Scenario: The clock is wrong
- **WHEN** the clock of Windows or of Linux is set 5 seconds ahead or 5 seconds behind, each in turn
- **THEN** the machine is not fit, and no permit is shown and no start is ordered until the clock is right

#### Scenario: The clock is right and an answer is slow
- **WHEN** an answer arrives 10 seconds after its call was sent and the machine's clock is right
- **THEN** the machine stays fit, and with a wrong clock it stays not fit

#### Scenario: Health during a job
- **WHEN** a job runs for 5 minutes with contact
- **THEN** omniGate gets a health report in each of those minutes

### Requirement: A permit is checked before it is used

omniManager SHALL fetch each permit from omniGate itself. Before it shows the permit, it SHALL check
omniGate's signature, that the permit names this machine, lease, mode and test run and has not
expired, that the class and level are ones that it offers, that a command file on the machine has
the digest of the command, and that every need the permit marks as unused stays unused. It SHALL
refuse an attempt number that is equal to or lower than the highest one in its journal for that job,
except to go on with its own entry that has not started. A permit that fails a check SHALL start
nothing.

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
intent before it shows a permit, before it orders a start and before it sends a proof. Every line
SHALL be on the disk before any call that carries its journal mark and before the step that it
announces. It SHALL also write down what omniGate has confirmed, the time at which it sent the last
call that omniGate answered during a job and the end of the newest signed copy of the worker record.
Entries SHALL only be added and never changed. Each line SHALL hold its time and a new one-time
value, so no two lines have the same digest. An unfinished last line SHALL count as a step that was
not taken, and omniManager SHALL cut it off before it writes the next one.

When omniGate asks for the journal, omniManager SHALL send for each attempt the steps that were
taken and the proof of its end.

#### Scenario: The power fails while a line is written
- **WHEN** the machine stops in the middle of the journal's last line and starts again
- **THEN** omniManager treats that step as not taken and goes on from the line before it

#### Scenario: The power fails right after a call
- **WHEN** the power fails right after omniGate accepted a call, at each kind of line in turn
- **THEN** the journal still holds the line of that call after the restart, and the machine does not count as set back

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
- **WHEN** the disk of the test machine is restored to a moment between the received input and the line that says that it is about to start, although the command has run since
- **THEN** omniManager reports a lost journal, starts nothing and claims nothing about that attempt

#### Scenario: Nobody heard of the start before the machine was set back
- **WHEN** the command has started, contact is lost before the start is reported, and the disk is then restored to any moment before the line that says that it is about to start
- **THEN** omniManager reports a lost journal, and the command does not start a second time

#### Scenario: The machine is set back to just before the start
- **WHEN** the command has started, contact is lost before the start is reported, and the disk is then restored to a moment between the line that says that it is about to start and the start
- **THEN** the journal fits omniGate's journal mark, omniManager orders no start, and its proof says that the command may have run

#### Scenario: omniGate's database is set back too
- **WHEN** the command has run, and both omniGate's database and the machine's disk are then restored to a moment right after the redemption
- **THEN** omniManager reports a lost journal, because omniGate keeps the journal mark outside its database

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
because of the choice itself, omniManager MAY show another fitting copy with a new one-time value.
After the first choice of an attempt it MAY show at most three more, or fewer when omniGate allows
fewer. When the refusal had another cause, it SHALL show the same copy again with a new one-time
value until the permit expires. When no copy or no choice is left, it SHALL return the permit with
its proof that the work never started.

It SHALL act on no input before omniGate has said to start. Once it has closed an attempt, it SHALL
refuse any input that still arrives for it.

#### Scenario: The answer is lost
- **WHEN** omniGate's answer to a shown permit does not arrive
- **THEN** omniManager repeats the same choice with the same one-time value, and one start at most follows

#### Scenario: No copy fits
- **WHEN** no worker copy in the set-up file has the profile that the permit names
- **THEN** omniManager closes the attempt in its journal and returns the permit unused

#### Scenario: The choices are used up
- **WHEN** omniGate has refused four choices for one permit because of the choice itself, and a fifth copy would fit
- **THEN** omniManager shows no fifth choice and returns the permit unused with its proof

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
received. This version SHALL accept text input of at most 1,000,000 characters, counted as Unicode
code points. The input SHALL reach the command as files that it can read and cannot change.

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

Before omniManager writes to the journal that it is about to start, it SHALL check that both clocks
are right and that Linux has not started again since the sandbox was prepared. When Linux has, or
when preparing failed or gave no answer, it SHALL have the sandbox prepared again. An order to
prepare SHALL first remove what is left of an earlier preparation, and SHALL NOT close the attempt.
It SHALL then write that line and make a health report that names this attempt and carries this
journal mark, and SHALL give the order only after omniGate has accepted it and said to go on with
this attempt. It SHALL give that order at most once for each attempt. An error or a missing answer
to it SHALL count as an interruption. A refusal by omniSupervisor SHALL NOT, and the attempt then
closes with what omniSupervisor shows. It SHALL order no start after the start deadline in the
permit.

After any interruption omniManager SHALL NOT order a start for an attempt that the journal says it
was about to start. For an earlier attempt it SHALL first show the same permit with the same choice
and one-time value again, and SHALL go on only with what that answer brings. When the permit has
expired, it SHALL close the attempt and send its proof. It SHALL report the start once the container
runs, and SHALL repeat that report until omniGate has confirmed it.

omniSupervisor SHALL keep its own list of attempts, and the line for a start SHALL be on the disk
before the start. An order to start SHALL name the start deadline. An order to stop or to empty SHALL
close the attempt in that list for good, whether or not the list has it. omniSupervisor SHALL refuse
to start an attempt when any of these is true:

- its list shows that attempt as started or closed
- the container engine shows that a container of that attempt has run
- the start deadline has passed
- Linux has started again since the sandbox was prepared, because the limits and the check for Windows folders and programs belong to one start of Linux

For a closed attempt it SHALL carry out no order except look, stop and empty.

#### Scenario: omniManager is stopped at any step
- **WHEN** omniManager is ended by force after each journal line in turn and starts again
- **THEN** the container engine's own events show at most one start for the attempt

#### Scenario: Windows restarts during the job
- **WHEN** the test machine restarts while the command runs
- **THEN** the command is not started again, the slot is emptied, and omniGate gets the proof that the work ended and no result

#### Scenario: Linux ends during the job
- **WHEN** Linux is shut down while the command runs, and omniKeeper starts it again
- **THEN** neither omniSupervisor nor the container engine starts the command again, the slot is emptied, and omniGate gets the proof that the work ended and no result

#### Scenario: The order to start gets no answer
- **WHEN** Linux ends right after omniSupervisor started the command and before its answer reaches omniManager
- **THEN** omniManager gives no second order, the command is not started again, and the proof does not say that it never ran

#### Scenario: Linux starts again before the line
- **WHEN** Linux ends after the sandbox was prepared, and is back before the journal says that omniManager is about to start
- **THEN** the sandbox is prepared again, and the job runs

#### Scenario: Preparing is interrupted
- **WHEN** omniSupervisor is ended by force while it prepares the sandbox
- **THEN** what is left of that sandbox is removed, it is prepared again, and the job runs

#### Scenario: Linux starts again before the order
- **WHEN** Linux ends after that line was written, and is back before omniManager gives the order to start
- **THEN** omniSupervisor refuses the order, no container starts, the attempt closes, and its proof says that the command did not run

#### Scenario: omniGate stops the job just before the start
- **WHEN** the answer to the report before the start says to stop, or does not name this attempt
- **THEN** omniManager gives no order to start, closes the attempt, and its proof says that the command did not run

#### Scenario: Only omniManager restarts
- **WHEN** omniManager restarts while the command keeps running, or after it has finished
- **THEN** it finds the attempt through omniSupervisor, applies its limits again and reports its result

#### Scenario: omniManager comes back too late
- **WHEN** omniManager stops after it received the input and comes back after the start deadline
- **THEN** it starts nothing, closes the attempt and sends its proof

#### Scenario: An order arrives late
- **WHEN** an order to start reaches omniSupervisor after the attempt was closed there
- **THEN** omniSupervisor refuses it, and no container starts

### Requirement: The command runs in one fixed sandbox

Each command SHALL run in a new container with one fixed set of limits. The container SHALL have no
network, no administrator rights, no Windows files, no container engine socket and no writable part
except one output folder of limited size. The container engine SHALL NOT be told to start it again
by itself. It SHALL have limits on processors, memory, number of processes, run time and output.
omniSupervisor SHALL have the container engine set them for the container. As root it SHALL also set
limits on processors, memory and number of processes around everything that the job's account runs.
Before the command begins, it SHALL read the container's settings back from the engine and both
kinds of limits back from Linux itself, and SHALL start nothing when one differs. The image SHALL be
on the machine already and SHALL be named by its digest. A setting of the sandbox SHALL NOT come
from the permit, the input or omniGate.

These limits SHALL NOT count as escape test evidence. In a combination test that evidence is made
up, and the input is too. A real machine still needs a set of limits that has passed those tests.

#### Scenario: A setting differs
- **WHEN** the engine or Linux shows a network, a right, a folder, an automatic restart or a limit that the fixed set does not have
- **THEN** the command does not begin, and the attempt closes with the reason

#### Scenario: The command looks around
- **WHEN** the command tries to open a Windows drive, the container engine or any network address
- **THEN** each try fails, and the job still ends normally

#### Scenario: The command uses too much
- **WHEN** the command in turn needs more processor time, memory, processes, time or output than its limit
- **THEN** each limit holds, the command is slowed or ended, and omniManager and Windows keep working

### Requirement: omniSupervisor watches the job from outside

omniSupervisor SHALL run as a system service of Linux and outside every container. Linux SHALL start
it again when it ends, however often that happens, and when it freezes. It counts as frozen when the
part of it that measures or the part that takes orders has given no sign of life for 30 seconds. The
part that takes orders SHALL give that sign also while it carries out an order. The command and the
job's account SHALL NOT be able to stop it, change its files or give it an order.

While a command runs, omniSupervisor SHALL measure at least every 2 seconds whether it still runs,
its processor time, its memory, its number of processes and the size of its output. It SHALL do
that, and SHALL stop the command at its time, by itself: also while omniManager and omniKeeper are
down and while it carries out another order. The highest values SHALL outlive omniSupervisor itself.
Its answer to the order to look SHALL carry the newest and the highest values, SHALL leave out what
it could not measure and SHALL say so when a value covers only a part of the run. It SHALL say that
a command ran only when the container engine shows it. A line in its own list alone SHALL mean that
the command may have run.

omniSupervisor SHALL NOT raise a limit. Only the order to extend SHALL move the time to stop, and no
order SHALL change another limit of a command that runs.

The time to stop SHALL be on the disk before the start, and each later one before the answer to the
order to extend. After each start of its own, omniSupervisor SHALL first compare its list, the
container engine and that time, and SHALL stop a command whose time has passed or is not known. Only
then SHALL it take an order. It SHALL NOT start a command without a new order. When it cannot read
its list, it SHALL refuse every start and SHALL say so, and the machine SHALL be not fit. The limits
on processors, memory and number of processes SHALL stay in force while it is down.

#### Scenario: omniSupervisor ends or freezes during the job
- **WHEN** omniSupervisor is ended by force ten times in a row while the command runs, or is frozen whole or in one of its two parts, each in turn
- **THEN** it is back within 1 minute, and the command kept running within its limits and was not started again

#### Scenario: The time to stop passes while omniSupervisor is down
- **WHEN** omniSupervisor is down when the command's time to stop comes, and is back a few seconds later
- **THEN** it stops the command before it takes any order

#### Scenario: The list cannot be read
- **WHEN** omniSupervisor's list is damaged and omniSupervisor starts
- **THEN** it refuses every start, stops a command that still runs, and the machine is not fit

#### Scenario: omniSupervisor ends during a start
- **WHEN** omniSupervisor is ended by force before its line for the start, after that line, after the container started and before its answer, each in turn
- **THEN** the container engine's own events show at most one start for the attempt, and the proof says that the command ran, did not run or may have run as far as these events allow

#### Scenario: Nobody asks for a while
- **WHEN** omniManager and omniKeeper are down for 1 minute, the command's memory rises and falls again in that time, and omniSupervisor then restarts
- **THEN** its record shows no gap of more than 2 seconds before that restart, and the next answer to look carries the highest value

#### Scenario: An order asks for more
- **WHEN** an order to extend also names more memory or more processors
- **THEN** omniSupervisor refuses it, and Linux shows the same limits as before

#### Scenario: Another order takes long
- **WHEN** the command's time to stop comes while omniSupervisor carries out a slow order to look
- **THEN** the command is stopped at that time

#### Scenario: The command reaches for omniSupervisor
- **WHEN** the command or a program under the job's account tries to stop omniSupervisor, change its list or give it an order
- **THEN** each try fails, and the job still ends normally

### Requirement: Work stops at the earliest limit

omniManager SHALL stop the command at the earliest of these: an order from omniGate to stop, the run
deadline, the end of the lease, the end of the signed copy of the worker record, or the offline
limit, counted from the moment when omniManager sent the last call that omniGate answered. A call
that omniGate did not carry out because of its journal marks SHALL NOT count. A restart of
omniManager SHALL NOT begin any of these again, so it SHALL write each one down as a time in UTC.
While it runs, it SHALL also measure them with a counter that nobody can set. Whichever ends first
SHALL count. It SHALL check every limit before each call and each order, and at once when the
machine wakes, because a machine that was paused may not notice it.

omniManager SHALL give omniSupervisor the earliest of these times with the start. It SHALL extend
that time only after an answer from omniGate, and never beyond the run deadline. omniSupervisor
SHALL stop the command at that time by itself.

omniManager SHALL order the stop as well when one of these ends comes. When omniSupervisor has not
confirmed within 45 seconds after that end that the command has stopped, omniManager SHALL write to
the journal that it ends Linux, and SHALL have omniKeeper do it. It SHALL count from the time in the
journal, also after a restart of its own. For an order from omniGate to stop, that is the time at
which the order arrived. The run then has no outcome, and its proof SHALL name the end of Linux.
Until the end of the command is shown, omniManager SHALL send no proof that it ended, and the
machine SHALL be not fit.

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
- **THEN** omniSupervisor stops the command at the last time that it was given

#### Scenario: omniSupervisor does not come back
- **WHEN** omniSupervisor is kept down or frozen until Linux is ended, and an order from omniGate to stop, the run deadline or the offline limit comes, each in turn
- **THEN** Linux is ended within 1 minute after that, the command no longer runs, no result is sent, and omniGate gets the proof once Linux is back and the slot is empty

#### Scenario: Linux is ended while another order waits
- **WHEN** omniSupervisor does not answer an order, and the order to end Linux arrives at omniKeeper in the meantime
- **THEN** Linux is ended at once, the waiting order gets an error, and it is not given again

#### Scenario: Linux cannot be ended
- **WHEN** omniKeeper answers that it could not end Linux
- **THEN** omniManager sends no proof, reports the machine as not fit and says that the command may still run

#### Scenario: The machine sleeps past a limit
- **WHEN** the test machine is paused by its host during a job and goes on after the offline limit has passed
- **THEN** the command is stopped before omniManager makes any call

### Requirement: The end is proven and not claimed

omniManager SHALL send a proof that the work ended only after omniSupervisor has closed the attempt
in its list and omniManager has closed it in the journal. It SHALL write the proof from
omniSupervisor's answer to the order that closed the attempt.

The proof SHALL say whether the command ran, did not run or may have run. After an interruption of
an attempt that the journal says it was about to start, omniManager SHALL say that the command may
have run, unless omniSupervisor shows that it ran. It SHALL say the same when omniGate answers that
it had already said to go on with an attempt whose start this journal does not know. The proof SHALL
say that nothing remains only after omniSupervisor has removed the container and its files and has
then looked and found none left. Otherwise the proof SHALL say that something may remain, and the
machine SHALL be not fit. Once the slot is empty, omniManager SHALL send a second proof that says
so.

omniManager SHALL store the result on its own disk before the slot is emptied, and SHALL delete it
once omniGate has confirmed it. It SHALL repeat a result or a proof until then, also after a restart.
When omniGate answers that a message is malformed or that it does not count a proof, the machine
SHALL be not fit and SHALL say why. omniManager SHALL repeat such a message only when omniGate says
that it can still count later.

#### Scenario: The command leaves something behind
- **WHEN** a command leaves a file and a process behind in the slot
- **THEN** both are gone before the proof says that nothing remains, and the next job finds neither

#### Scenario: Emptying the slot fails at first
- **WHEN** omniSupervisor cannot remove a file of the attempt, and can remove it later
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

omniManager SHALL send a result only when the command ended by itself, as a success or a failure.
When a time limit, the memory limit, an order to stop, lost contact or the end of Linux or Windows
ended it, the run has no outcome, whatever exit code the container engine names. The memory limit
has ended a command once it has ended any process under the job's account. omniManager SHALL then
send no result, and its proof SHALL say what ended the command and carry the measured use. The
limits on processors, on the number of processes and on output only slow the command or refuse it
something. What the command does then SHALL count as its own outcome.

omniManager SHALL take only one ordinary text file from the slot as the output, of at most 1,000,000
characters, counted as Unicode code points, and small enough for one message to omniGate. When there
is none, the result SHALL say that the command failed and why, and SHALL carry no output. The output
and the log SHALL stay out of omniManager's own log.

#### Scenario: Memory was not measured
- **WHEN** Linux gives no value for memory
- **THEN** the result has no value for it, and omniGate marks it as missing

#### Scenario: A time limit ends the command
- **WHEN** the command is stopped at its run time or at any limit of the attempt, and has already written an output file
- **THEN** omniManager sends no result and keeps nothing of the output, and its proof names that limit

#### Scenario: The memory limit ends one process
- **WHEN** the memory limit ends one process of the command, and the command itself then ends with an exit code
- **THEN** omniManager sends no result, and its proof names the memory limit

#### Scenario: The command may start no more processes
- **WHEN** the limit on processes refuses the command a new process, and the command then ends with an exit code that is not zero
- **THEN** omniManager reports the result with that exit code

#### Scenario: The command fails by itself
- **WHEN** the command ends with an exit code that is not zero and leaves a usable output file
- **THEN** omniManager reports the result with that exit code

#### Scenario: The output cannot be used
- **WHEN** the command leaves a link, a folder, a device, a text that is too long or one with a forbidden character in place of its output file
- **THEN** omniManager takes nothing from it, reports the command as failed with the reason, and omniGate records that report

### Requirement: omniManager is tested alone and then with omniGate

omniManager SHALL first pass its own tests with a stand-in for omniGate and a stand-in for
omniSupervisor, from a public checkout, with no key and no outside connection. It SHALL then pass
the combination test: the real omniGate service, the real omniManager and the real omniSupervisor on
a test machine. The network of that test SHALL reach nothing except its own machines. An observer
that omniManager cannot influence SHALL count each start, from the container engine's own events,
and SHALL have each one on the disk at once. A test that is skipped or gives no result SHALL count
as failed. The tests SHALL have deliberately broken versions, and each SHALL name the test that must
notice it.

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
