## 1. Decide

- [x] 1.1 The owner answers the first [four questions](design.md#answered-questions). Verify that a record under `review/` holds each answer. See the [record](review/decisions.md).
- [x] 1.2 Someone other than the author compares every requirement here with the texts in the [design](design.md#context) and with the code of the service. Verify that each finding has an answer. See the [record](review/independent-review.md).
- [x] 1.3 The owner answers the fifth [question](design.md#answered-questions), which the review raised. Verify that the [record](review/decisions.md) holds the answer.
- [x] 1.4 Have the corrected text read again by someone other than the author. Verify that the record lists each finding. See the [record](review/independent-review.md#second-reading).
- [x] 1.5 Compare this text with the Foundry drafts at their latest revision. Verify that the record names both revisions and every difference. See the [record](review/independent-review.md#comparison-with-the-latest-foundry-drafts).
- [x] 1.6 Repeat task 1.5 if either draft has changed. The owner then ratifies this change together with the changed line of the constitution. Verify that the record names both and the exact revision. See the [record](review/ratification.md).
- [x] 1.7 Change the constitution to version 1.1.0 and keep the copy that it asks for. Verify that both copies are the same.
- [x] 1.8 The owner chooses the programs on a machine and their languages. Verify that a record holds the choice. See the [record](review/decisions.md#the-programs-on-a-machine).
- [x] 1.9 Someone other than the author checks the text after that choice, before task 1.6. Verify that the record lists each finding. See the [record](review/independent-review.md#fourth-reading-after-the-new-split).

## 2. Try the unknown part first

- [x] 2.1 With the owner's yes for this one machine, make a throwaway Windows machine and start Linux in it with nobody signed in. Verify each of these, and delete the machine afterwards. See the [record](review/linux-trial.md).
  - Linux stays up for an hour without work and comes back after a restart of Windows
  - rootless Docker runs a container without a network and removes it again
  - each limit really holds: processors, memory, processes, time and output
  - the observer sees every start, also after a restart
  - no open network port belongs to our programs, and any port of Linux's own is written down
- [ ] 2.2 With the owner's yes for one more throwaway machine, run Linux under a Windows service with an account that nobody can sign in with. Verify that Linux is ready after a restart, comes back when it ends and comes back when the service itself ends. Verify that this service can end Linux while a command in it hangs. Run a stand-in for omniSupervisor as a system service in Linux, and verify that Linux starts it again after ten quick ends and after a freeze. Pause the machine for 10 minutes, and record what the clock of Windows, the clock of Linux and the counter show afterwards. If the service does not work, record that omniKeeper runs as the start-up task of the trial.

## 3. Build

- [ ] 3.1 Hand off to one Speckit feature, 010-omnimanager, that covers the parts below. Verify that its tests name every scenario here, that its plan names the departure from principle VII of the constitution, that it pins Rust, .NET and every library, and that each program is built as one file that runs on a clean machine.
- [ ] 3.2 Service: offer the combination test mode. Verify that every earlier test still passes, except the one that expects this mode to be refused, and that real work is still refused.
- [ ] 3.3 Service: send the source, the named evidence, the cause of a refused choice, its time and its public key. Accept a failed result without an output, a proof that says what ended the command, a machine that is not fit, the end of the signed copy, the two journal marks and the report of a lost journal. Keep the journal marks outside the database, refuse to start without them, answer the report before a start by the rule on repeats, remember a "go on", and send the time to the millisecond. Verify that a made-up machine that knows only what it was sent finishes a job, and that a lost answer with a new signed copy ends no job.
- [ ] 3.4 Service: publish the answers to machines with examples and exact bytes. Verify that a program in another language accepts them and refuses the changed ones.
- [ ] 3.5 Test kit: serve a machine from outside, and lose answers and contact at a named step. Verify that the made-up machine passes the same tests through this way in.
- [ ] 3.6 omniSupervisor in Rust: the six orders, its own list, its measurements and its return after it ends, and the observer beside Docker. Verify with no omniManager present that a second start, a late start and a start of a closed attempt are refused, that it stops the command by itself, also right after its own return, that Docker never starts a container again, that a sandbox from before a new start of Linux is not used and that the slot is empty at the end. Verify that a Windows folder in Linux, a Windows program that starts and a try that shows nothing are each noticed. Verify each limit that root sets around the job's account, and that Docker itself still works inside them. These tests run by hand on an ordinary Linux machine with Docker, with stand-ins for what Linux gets from Windows.
- [ ] 3.7 omniManager in Rust and omniKeeper in .NET, against stand-ins and a clock that the test controls. Verify that ending omniManager after each journal line, losing each answer and setting the disk back to each line never give a second start or a wrong proof, and that omniKeeper passes each order on once and unchanged, and that a stop without a confirmation ends Linux, also while another order waits. These tests run on Windows without Linux, and setting the disk back means putting earlier copies of the files in place.
- [ ] 3.8 Broken versions. Verify that each one fails the test that it names.
- [ ] 3.9 Describe the machine side in the README of omniGate-code. Verify that a reader can build the three programs and run their own tests from it.

## 4. Test together

- [ ] 4.1 With the owner's yes, run the combination test by hand on a throwaway machine. Verify one start, one release of input and one verified result, and then every interruption in the specification.
- [ ] 4.2 Delete the machines and their keys. Verify that the record names the exact versions and what the test did not show.

## 5. Land

- [ ] 5.1 Merge the pull requests of both legs and move the recorded versions in omniGate. Verify that a fresh checkout passes.
- [ ] 5.2 Report the answers to tasks 4.3 and 4.5 of the Triad change to openXfactory. Verify that both tasks name this change.
- [ ] 5.3 Archive this change.
