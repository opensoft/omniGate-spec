# Independent review

On December 30, 2026, a reviewer who had not written this change compared it with the ratified rules,
the Foundry drafts, the constitution and the code of the service. The reviewer changed nothing. The
author then checked each finding in the texts and the code before correcting anything.

**Result: 32 findings.** Four blocked the change, 19 had to be fixed and nine were small. All 32 were
right and are answered below. One of them needed the owner, who has answered it, see question 5 in the
[design](../design.md#answered-questions).

| # | Finding | Answer |
| --- | --- | --- |
| 1 | No result could pass, because the service compares a source and evidence that it never sends | The service sends both |
| 2 | A machine that was set back during an attempt could start a job twice or claim that it never started | Two journal marks in each call, omniGate hears of a start before it happens, and a set-back machine takes no more part. This took three tries, see below |
| 3 | Nothing stopped a start after its deadline | A deadline for the start, and a new question to omniGate before any delayed start |
| 4 | A new machine counted as one that had lost its journal | The journal is created with the set-up file |
| 5 | A proof could be lost after the slot was empty | The journal holds what omniGate has confirmed |
| 6 | No second proof followed after "something may remain" | A second proof |
| 7 | A lost journal never ended | It is final in this version, and the machine is replaced |
| 8 | A freeze looked like a wrong choice | A field for the cause |
| 9 | A start order could arrive after the proof | The slot tool closes attempts for good |
| 10 | Another program could pretend to be omniManager | The helper checks who owns the channel |
| 11 | .NET 10 has no built-in support for the signatures | A pinned library, checked with published examples |
| 12 | A machine could not report that it is not fit | A field for it, and a source for each value |
| 13 | A failed command could not be reported, and some output was repeated forever | A failed result without an output, one limit for text, and no endless repeats |
| 14 | Nothing sent the journal after a recovery of omniGate | A rule and a scenario |
| 15 | One lost answer could end a healthy job | The service goes by the copy that the machine reports |
| 16 | One earlier test has to change | Task 3.2 says so |
| 17 | The design contradicted the owner's fourth answer | Corrected |
| 18 | A restart began the offline limit again | The journal keeps both times, and the slot tool stops by itself |
| 19 | Nothing covered the clocks of both machines | Time in each answer, and a limit of 2 seconds |
| 20 | Docker's limits may not hold without root | The slot tool sets them and reads them from Linux. Task 2.1 tries each one |
| 21 | The constitution wants such tests in codeXfactory's QA Framework | Named in the design. The owner agreed to a run by hand for this version |
| 22 | The change to the constitution was easy to miss | Tasks 1.6 and 1.7 |
| 23 | Several rules had no scenario that could fail | Scenarios added |
| 24 | Input could arrive and then be reported as not received | It stays in memory until the journal says so, and the design names this reading of the rule |
| 25 | The result of a command that ended while omniManager was down was dropped | omniManager takes it |
| 26 | A new attempt needs a person's approval, and the text did not say so | It does now |
| 27 | A lost answer that hands out a job makes the job wait | The design says so |
| 28 | The stand-ins cannot count a stranger's call | The observer on the wire counts it |
| 29 | Nothing gave out omniGate's public key | The service does when it starts |
| 30 | The machine does not report which worker copies are free | Named as a difference from the drafts |
| 31 | No reason was given for the constitution's new version number | A reason, and the test kit is named |
| 32 | The summary for the owner was too sure in two places | Corrected |

## Second reading

The same reviewer read the corrected text on the same day. 25 of the 32 findings were closed and seven
partly. The new text had 18 further problems: two that blocked, seven to fix and nine small ones. All
are answered:

| Finding | Answer |
| --- | --- |
| A machine that was set back before the start was reported could still start twice | omniManager tells omniGate that it is about to start, and waits for the answer |
| omniGate could never accept the report of a lost journal | It accepts that one call with any journal marks |
| No order moved the slot tool's time to stop | A sixth order, extend |
| A result could be lost after the slot was emptied | It is stored first |
| A restored omniGate made a healthy machine count as lost | No journal mark counts as the beginning |
| Three new sentences clashed with ratified rules on results, contacts and stops | Reworded |
| A restart of omniManager could stop the job that it should pick up | The reading of the limits from before the start stands |
| Nine small points | Corrected. The word "journal mark" replaces "mark", which the service already uses |

## Simulation of the start rules

Two readings had missed a way to a second start, so the author did not rely on a third one. A small
throwaway program went through every order of steps and failures that a fixed number of failures
allows: omniManager stops, Windows restarts, the disk is set back, an answer is lost, a call arrives
late, a permit or deadline passes and a person decides.

- **The corrected rules held** in 13 combinations of one to three failures, about 3.6 million
situations, counted once for each combination. No attempt started twice or after it was closed, no
proof was wrong and no machine was stuck. - **Six of seven versions that were wrong on purpose
failed,** among them both earlier corrections. The seventh leaves out the new question to omniGate
after an interruption. It passed, because the call before each start already covers that case. The
rule stays as a second safeguard.

The program is a model of the rules and not of any code. It has one job, at most two attempts and one
machine. It leaves out a restored database of omniGate, the offline limit, clocks that differ, results
and everything about Windows, Linux and Docker. The tests in the task list still have to show all of
that.

**Not covered by either reading.** No real part was run, and the claims about Windows and Docker were
compared with their documentation only. The worker rules were searched and not read in full. Nobody
except the author has read the corrections from the second reading.

## Comparison with the latest Foundry drafts

On December 30, 2026, the author compared this change with the
[shared rules](https://github.com/opensoft/openXfactory/pull/1404) at `18ab8f48` and the
[working rules](https://github.com/opensoft/openXfoundry-spec/pull/2) at `f0e5f5a2`. The parts about
placement, choices, permits, hosts, results and recovery were read in full, and so were the comments
on both pull requests. The service code was checked at `238bfc75`.

| What the drafts say | Before | Now |
| --- | --- | --- |
| A run that a time limit, lost contact or another outside cause stopped has no outcome, and the job may run again | Such a run could be reported as a failed command. The job would then have been finished | No result. The proof names what ended the command |
| A machine offers at most three choices for one attempt. A refusal for a cause outside the choice does not count | No limit was named | The same limit |
| Proposed in a comment and not yet in the text: a machine counts the offline limit from the moment it sent the last call that omniGate answered | It counted from the answer | It counts from the call, which is never later |
| Decided in a comment: a machine that runs only fixed commands needs a shorter list of escape tests, and no openBot | Only the full list was known | The design names it. This version still runs none |

The remaining differences are in the [design](../design.md#11-name-every-difference-from-the-drafts).
Nobody except the author has read this comparison and its four corrections.
