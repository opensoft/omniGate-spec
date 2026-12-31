# Design: the first omniManager

## Context

These texts bind this change:

| Text | State |
| --- | --- |
| [omniGate service](https://github.com/opensoft/omniGate-spec/blob/626f2146/openspec/specs/omnigate-service/spec.md) | Ratified |
| [Three modes and the testing rules](https://github.com/opensoft/openXfactory/tree/main/openspec/changes/give-omnigate-its-own-triad) | Ratified |
| [Shared Foundry rules](https://github.com/opensoft/openXfactory/pull/1404) | Draft |
| [The Foundry's working rules](https://github.com/opensoft/openXfoundry-spec/pull/2) | Draft |

The last two may still change. Task 1.5 compared this text
with them on December 30, and task 1.6 does it again if either has changed. See the
[record](review/independent-review.md#comparison-with-the-latest-foundry-drafts).

## Goals / Non-Goals

**Goals.** One fixed command runs once on a real Windows machine with Linux inside, under the
control of the real omniGate service. Every way to interrupt it is tried on purpose.

**Non-Goals.** Proving that the container holds against an attacker, that a real machine may join, or
that the installer works. Each needs its own test.

## Decisions

### 1. Keep the code in omniGate-code

omniManager is one of the four parts of the product, and the roadmap gives it a version there. The
service and the machine side also share one message format, so one repository lets both change in one
commit. The checks of a public repository can use GitHub's own Windows machines.

The alternative is a repository of its own. That is cleaner when other teams build machine sides, and
it can still be split off later. An installation's signing, values and packages stay in its own
private repositories in both cases.

### 2. Three programs, two languages

| Program | Language | Runs as | Holds |
| --- | --- | --- | --- |
| **omniManager** | Rust | Its own Windows service account without a password | The machine's key, the set-up file and the journal |
| **omniKeeper** | .NET 10 | A second Windows account that owns the Linux system. Nobody can sign in with it | Nothing |
| **omniSupervisor** | Rust | A system service in Linux, as root and outside every container | Its own list of attempts that it was ordered to start |

The owner chose this split and the name omniKeeper on December 31. See the
[record](review/decisions.md#the-programs-on-a-machine).

**omniManager stays in Windows, outside Linux.** The jobs run in Linux. A job that broke out of its
container could reach whatever Linux holds, so the key and the journal are not there. The journal
also has to survive when Linux ends or is replaced. And one machine has one program that answers to
omniGate, with one journal.

**The rights and the key are apart.** omniKeeper owns Linux, so Windows lets it become root inside
Linux. It holds no key. omniManager holds the key and has few rights in Windows. So nothing in Linux
is trusted with the key, the set-up file or the journal, and omniManager treats every answer from
Linux as a claim that it checks where it can.

**omniSupervisor runs beside the containers and not in one.** To start, limit and stop containers it
needs root anyway, so a container around it would protect little. It has to stop a job also when
Docker hangs. And a job cannot loosen a limit that was set above its container.

**Rust for the two programs that decide.** They share one reader for messages, one set of format
tests and the exact bytes that get signed. Each is built as one file that needs nothing else on the
machine, which the feature has to set up and check on a clean one. That matters most inside Linux,
where omniSupervisor is root. Rust is also the same on a machine that has no Windows. Python, the
language of the service, would bring its own runtime and many files to each machine.

**.NET for omniKeeper.** It does the Windows work: it is a service, owns Linux and will later create
virtual machines. Microsoft supports .NET for Windows services and for the interfaces that manage
virtual machines. Linux inside Windows is managed by Windows' own `wsl` command in any language.
omniKeeper stays small. It reads only the name of an order and how long to wait, and passes the
content on unchanged. So it needs no second reader for messages. It ships as one file with its own
runtime.

**The name.** omniKeeper sets Linux up once and then keeps it running all the time. Earlier texts
call it omniKeeper.

This has a price. omniGate-code gets two new languages, each with its own folder, tools and checks.
Rust's own library has no signatures, no JSON and no Windows services. The feature chooses a short
list of maintained libraries for that, pins each one and shows with the published examples that the
signatures agree with the service. The examples also fix the exact bytes of every message. The calls
to Windows and Linux that Rust cannot check itself stay in one small part with its own tests.

The constitution says today: "The code is Python 3.12 on Linux." It would say: "The service is
Python 3.12 on Linux, and so is its test kit. The programs on a machine are Rust, except omniKeeper,
which keeps Linux running under Windows. omniKeeper is .NET 10." It becomes version 1.1.0, because
the new text allows something that the old one did not.

**omniKeeper should run as a Windows service,** because Windows starts a service again when it ends.
The trial showed Linux under a Windows start-up task and not under a service. Task 2.2 tries the
service before anything builds on it. If that fails, omniKeeper runs as the start-up task of the
trial.

### 3. omniManager owns the channel

omniManager opens a named pipe that only omniKeeper's account may use, and refuses to start when the
name is taken. omniKeeper connects, reads which account owns the pipe, starts a short command as
root in Linux for each order, once, and hands back the answer. That command gives the order to
omniSupervisor over a local socket that only root may open. Without that check, another program
could take the name while omniManager is down. Windows also offers such pipes to other machines
through file sharing, so omniManager refuses every client from the network. It opens no port of its
own. There are six orders for omniSupervisor: prepare, start, extend, look, stop and empty. A
seventh is for omniKeeper itself: end Linux.

omniKeeper also keeps Linux running. It starts Linux again in a loop of its own, because the retry
of a Windows task did not do that in the [trial](review/linux-trial.md#what-else-it-showed).

### 4. The journal decides, not memory

| Line in the journal | Written before |
| --- | --- |
| Set-up file accepted | The first call |
| Permit received | Anything is shown to omniGate |
| Choice and one-time value | Each new choice |
| Choice accepted | The permit is shown again |
| Input received, with its digests | The input leaves memory |
| About to start, after the sandbox was prepared and its limits were read | The health report that names the attempt and comes before the order |
| Start confirmed by omniGate | The result is sent |
| Contact: when the answered call was sent, and the end of the signed copy | omniSupervisor gets a later time to stop |
| An order from omniGate to stop, with its time | The command is stopped |
| Linux is ended on purpose | omniKeeper ends it |
| Result stored, with its digest | The slot is emptied |
| Ended, or never started | Any proof is sent |
| Result confirmed, proof confirmed, slot empty | The next request for work |

Each line is on the disk before a call carries its journal mark. Otherwise a power cut could take
back a line that omniGate already knows, and a healthy machine would count as set back.

After an interruption, omniManager first reports its health. That answer shows whether the machine was
set back. The last line then says what may have happened:

| Last line | What omniManager does |
| --- | --- |
| Permit received | Chooses, while the permit is valid. Otherwise it closes the attempt as never started |
| Choice, choice accepted or input received | Shows the same choice again while the permit is valid. omniGate answers with the input or says to stop, and it knows whether the attempt is still open. Otherwise it closes the attempt |
| About to start, or later | Never orders a start again. It looks, and then follows the running command, takes its result or closes the attempt as ended. Unless omniSupervisor shows that the command ran, the proof says that it may have run |
| Result stored, ended or never started | Repeats what omniGate has not confirmed yet |

Going back to omniGate before a delayed start matters. In the meantime a person may have decided about
the attempt, and the same job may already run elsewhere.

An interruption between "about to start" and the start itself loses the attempt. That is on purpose:
a person can approve a new attempt for a job that did not run, and a job that ran twice cannot be
undone. That person sees whether the command ran, did not run or may have run.

When the answer that hands out a job is lost, the machine never hears of it. The job waits until its
permit expires and is then placed again. That is slow and safe.

### 5. Notice a machine that was set back

A restored disk takes the journal and omniSupervisor's list back together. Both then look right, and
the job could start twice. Only omniGate remembers more. So each call names the journal mark that
omniGate should have, and omniGate does nothing with a call that names another one. A lost answer
looks the same at first, and the journal tells the two apart.

**This works only when omniGate has heard of the start before it happens.** So omniManager writes
that it is about to start, tells omniGate and waits for the answer. Only then does it give the
order. That costs one short call for each job. Without contact nothing starts, which is right
anyway. The answer to that call follows the same rule as a repeated redemption, so a stop, a held
attempt or a recovery of omniGate still ends the attempt there.

**omniGate keeps the journal marks outside its database.** If they were in it, a restored database
and a restored machine could agree with each other, and a command that has run would count as never
started.

**One limit remains.** When the machine, omniGate's database and everything that omniGate keeps
outside it all go back together, nothing is left that remembers. No program can notice that. In this
version the test then ends and its machines are replaced. A later version for real machines needs
its own answer.

Two safeguards cover the case that only the journal marks get lost or go back. omniGate does not
start without them. And its database remembers that it said "go on" before a start. After that it
hands out no input for the attempt again and accepts no proof that nothing started.

A saved state that includes the memory of a running machine is not covered completely. When it was
saved between that answer and the order, the program goes on without asking again. The test uses saved
disks only, and the record says so.

### 6. One fixed sandbox

Docker runs rootless under the job's own Linux account. Each container has no network, a read-only
system, no extra rights, no way to gain any, a fixed limit on processors, memory, processes and time,
one read-only input folder and one output folder of limited size.

A rootless engine may ignore some limits when Linux does not hand them to ordinary accounts.
omniSupervisor is root, so it sets the limits on everything that the job's account runs, and reads
them back from Linux and not only from Docker. Rootless Docker runs under the same account, so the
limits around the account leave room for it, and the container has its own smaller ones. The limits
end with Linux. So a sandbox that was prepared before Linux started again is never used. Docker can
also start a container again by itself after a restart. That is switched off and read back like a
limit, because it would be a second start.

Linux gets no Windows drives or folders and cannot start Windows programs. That takes three
switches: drives, Windows programs and graphics, which otherwise brings in a folder with drivers.
Linux shows the same entry for Windows programs whether they are on or off, so omniSupervisor tries
one after each start of Linux. The program for it only prints a line. These are settings, and root
in Linux could undo them. The wall behind them is omniKeeper's Windows account, which may read
nothing of omniManager's. The executor in a choice is this sandbox, named by the version and digest
of omniSupervisor.

omniSupervisor also watches the job. It measures processor time, memory, processes and output at
least every 2 seconds, stops the command at its time and never raises a limit. Linux itself starts it
again when it ends or freezes. That needs three settings, because by default Linux gives up after a
few quick restarts and does not notice a freeze: the service manager is on, restarts have no limit,
and omniSupervisor has to give a sign of life. Task 2.2 tries this with a stand-in. Linux keeps the
limits on processors, memory and processes in force in the meantime.

**The time to stop has a second guard.** It would be lost if omniSupervisor stayed down. omniGate
could then count the work as over while it still runs. So omniManager also orders the stop, and
without a confirmation it has omniKeeper end the whole Linux. That is slow and sure.

### 7. A throwaway machine with a private network

The test uses two virtual machines on one private switch without a way out:

| Machine | Holds |
| --- | --- |
| **Test machine** | Windows, Linux inside it, omniManager, omniKeeper and omniSupervisor |
| **Test server** | The omniGate service, its database, the stand-ins and the test kit |

Both take their time from the computer that hosts them, and the service uses its real clock.
Everything that the test needs is copied in before it starts. A virtual machine of this kind cannot
sleep, so the host pauses it where a scenario speaks of sleep.

Microsoft
[supports](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/nested-virtualization)
Linux inside a Windows virtual machine. Depending on the processor, it
[needs](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/enable-nested-virtualization)
Windows 11 on the host and configuration version 9.3 or later for the virtual machine. The setting
is made while the machine is off.

omniManager refuses to start when Windows is joined to an organization or managed by a device service,
or when it finds an enrollment. Later versions will keep an enrollment in one fixed place. The feature
names that place now, and this version already looks there.

Linux inside Windows was the first thing to try, because the rest depends on it and this version
cannot run on a managed machine. **It works.** See the [record of the trial](review/linux-trial.md),
which also says what it did not show.

### 8. Count from two places

The test kit counts each release of input on the wire. A small observer beside Docker follows its
events and keeps its own file. It runs as root, because only root and the job's account may follow
Docker, and it exists in the test only. After each restart it begins before omniSupervisor. It writes
each event to the disk at once, so that it does not lose the same start as omniSupervisor. At the end
its file is compared with omniSupervisor's list and with omniGate's records. omniManager can change
neither count.

### 9. Say what the test does not show

The service talks to machines over plain `http` today. That is enough on a private switch with keys
that are worth nothing elsewhere. **It is not enough for real work,** where an answer such as "start"
or "go on" needs protection on its way. That belongs to a later change of the service.

The evidence about isolation, the lease and the worker records are made up in this test. A pass
therefore says nothing about a real machine. The test also leaves out the case in which everything
goes back together, see [decision 5](#5-notice-a-machine-that-was-set-back).

### 10. Leave the Foundry's own test to the Foundry

openXfoundry decides which versions of omniGate, the launcher and the machine side belong together,
and it tests that combination itself. The test here comes earlier and is ours. It shows that the two
programs understand each other. It selects nothing and replaces nothing.

### 11. Name every difference from the drafts

| Draft rule | In this version |
| --- | --- |
| A fixed command uses a sandbox that has passed the escape tests. On December 30 the owner [approved a shorter list](https://github.com/opensoft/openXfoundry-spec/pull/2) for machines that run only fixed commands | The limits are the same kind, but no escape test has run. The evidence is made up, on a throwaway machine with made-up input. A real machine needs at least the shorter list |
| The enrollment service issues each short-lived proof of the machine | The machine signs its own proof with a key from the set-up file, as the omniGate service expects today |
| omniManager renews its lease, looks for security updates every day and runs the escape tests on its machine | None of these. The machine exists for one test |
| omniManager reports which worker copies are free | It reports the copies. With one slot, the only busy one is in the open attempt that omniGate knows |
| Escape tests run again on the machine | Not here. That needs a real machine and its own tests |
| omniManager reaches every executor, the part that runs the job, through one shared contract with a version | No such contract exists yet. omniSupervisor has its own six orders. They change when the contract exists |
| omniManager itself sets the limits and starts and stops the work | omniSupervisor does that on its order. The drafts do not name such a part. omniManager alone decides and answers to omniGate |
| A machine that lost its journal can be put back after a check | Not in this version. The test machine is replaced |
| A run that an outside cause stopped has no outcome. The drafts do not say whether a memory limit is such a cause | It is one here. The job can then still run again after a decision, and a finished job never could. The limits on processors, processes and output only slow or refuse, so what the command then does is its own outcome |
| A run that ended by itself finishes the job, also when it failed | A failed run without a usable output is held for a person. The ratified rules of the service verify no result that lacks required evidence |

**One reading of a ratified rule.** The service calls an attempt never started when the machine
received no input. Input can reach omniManager's memory just before the program is ended. Or the
disk is set back to a moment before the line that says that input was received, and no call had
carried that line yet. Nothing has run and nothing remains in either case. This change counts both
as not received, and a proof that says so is not a wrong one.

An earlier task of the service says that no other mode is proposed until the drafts are ratified and
compared. This change proposes one before that, for made-up jobs only. The owner agreed to that, see
question 2.

**One departure from the constitution.** Principle VII says that sandbox and integration tests run
through codeXfactory's QA Framework. That framework cannot run omniGate's tests yet, so this test
runs by hand. The owner agreed to that for this version, see question 5. Two parts need the same
before that test: omniSupervisor's own tests use a real sandbox, and task 2.2 uses a throwaway
machine. **By ratifying this change the owner agrees to those as well.** Every throwaway machine
still needs the owner's yes. The tests move to the framework when it can run omniGate's tests. The
rest of the principle still applies, and the result file keeps the fields that the framework's
receipt needs.

### 12. Settle two open tasks of the Triad

[The change that gave omniGate its
Triad](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/give-omnigate-its-own-triad/tasks.md)
left two tasks to this moment. Task 4.3 asks where the code of the machine side lives, and decision
1 answers it. Task 4.5 asks for the matching rule on the machine. The first requirement of
omniManager is that rule for a test machine. The part about an enrolled machine follows with the
version that can be enrolled.

### 13. Leave room for what comes next

Nothing in this part is built now. It says why the pieces are cut this way.

- **openBot.** Later each job of an agent gets its own container with openBot in it. omniSupervisor then
  starts, limits, watches and stops that container as it does here. openBot watches the agent inside: its
  actions, its model keys and its spending.
- **Jobs that need Windows.** They run in a virtual machine with Windows, which omniKeeper creates. The
  same omniSupervisor, built for Windows, runs in it beside the job. What starts, watches and counts is
  shared code. What sets a limit differs in Windows, so that part is kept apart from the beginning.
- **Jobs with administrator rights in their own Linux.** Such a job could change omniSupervisor. The
  limits then have to come from Windows, which can cap or shut down that whole Linux.
- **Machines without Windows.** omniManager and omniSupervisor stay, and omniKeeper is left out.

Each of these needs its own change.

## Risks / Trade-offs

| Risk | Answer |
| --- | --- |
| Linux's clock may stand still while the computer sleeps | omniManager checks every limit before each call and order, and no job starts while the two clocks differ. Only when omniManager is down too, omniSupervisor stops the command late |
| The draft Foundry rules change | Task 1.6 compares again, and both formats stay provisional |
| Two new languages in omniGate-code | Each stays in its own folder with its own checks. The published examples are the only link to the service, and omniKeeper reads no content |
| omniSupervisor ends or freezes during a job | Linux starts it again, and the time to stop is on the disk. If it stays down, omniManager has omniKeeper end Linux at that time. Only when omniManager is down for good as well, the command stops late |
| Someone uses this version for real work | It has no such mode, refuses managed machines and is not packaged for installation |
| A power cut loses the observer's last event | It writes each event to the disk at once, and omniSupervisor's list is compared with it. A difference fails the test |
| The test machine is slow | Time limits belong to the test's settings. No rule depends on speed |

## Answered questions

The owner answered these on December 30, 2026. See the [record](review/decisions.md).

| # | Question | Answer |
| --- | --- | --- |
| 1 | Where does the code live? | In omniGate-code, as [decision 1](#1-keep-the-code-in-omnigate-code) says |
| 2 | May the combination test run while the Foundry rules are still drafts? | Yes, with provisional formats. Real work still waits for them |
| 3 | May the test use a sandbox that no escape test has checked? | Yes, only on a throwaway machine, with a harmless command and made-up input |
| 4 | What if Linux does not run inside a throwaway machine? | Stop and ask the owner. No real machine is used without a new yes |
| 5 | May this test run by hand, before codeXfactory's QA Framework can run it? | Yes, for this version. It moves there when the framework can run omniGate's tests |
