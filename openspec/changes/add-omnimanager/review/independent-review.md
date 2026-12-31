# Independent review

On December 30, 2026, a reviewer who had not written this change compared it with the ratified rules,
the Foundry drafts, the constitution and the code of the service. The reviewer changed nothing. The
author then checked each finding in the texts and the code before correcting anything.

The parts up to the third reading keep their words. They call omniSupervisor the slot tool, and all
three programs were still .NET 10 then. The whole record calls omniKeeper the helper.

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
| 20 | Docker's limits may not hold without root | The slot tool sets them and reads them from Linux. Task 2.1 tried each of Docker's limits, and two of them set by root. Task 3.6 tries the rest |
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

The same reviewer read the corrected text on the same day. 25 of the 32 findings were closed and
seven partly: 2, 5, 12, 13, 14, 18 and 23. What was left of them is among the points below, except
for the last one. It asked where omniManager looks for an enrollment, and the feature names that
place. The new text had 18 further problems: two that blocked, seven to fix and nine small ones. All
are answered:

| Finding | Answer |
| --- | --- |
| A machine that was set back before the start was reported could still start twice | omniManager tells omniGate that it is about to start, and waits for the answer |
| omniGate could never accept the report of a lost journal | It accepts that one call with any journal marks |
| No order moved the slot tool's time to stop | A sixth order, extend |
| A result could be lost after the slot was emptied | It is stored first |
| A restored omniGate made a healthy machine count as lost | No journal mark counts as the beginning |
| A sentence on refusing results clashed with three ratified scenarios | It speaks only of the values that are compared |
| "Do nothing else with the call" clashed with the ratified rules on every contact | Such a call does not count as a contact, a report or the use of a permit |
| "Hold the attempt" after a failed result clashed with the ratified rule on stops | Such a result is treated like a refused one |
| A restart of omniManager could stop the job that it should pick up | The reading of the limits from before the start stands |
| Small: "mark" had two meanings | The new one is called "journal mark" |
| Small: an expired permit was both shown and not shown | It is shown only while it is valid |
| Small: input lost from memory narrows the ratified words "never started" | Named as a reading of the rule in the design |
| Small: an unfinished last line would later count as damage | It is cut off |
| Small: a slow answer made a right clock look wrong | The time is taken when the answer leaves |
| Small: a proof that does not count yet left the machine not fit forever | The answer says whether it can still count |
| Small: the journal had no line for an accepted choice | Added |
| Small: a large output did not fit into one message | Both limits are named |
| Small: the proposal called the changes to the service small | Corrected, and the observer has a task |

## Third reading

On December 31, 2026, a second reviewer who had not seen the change before read all of it. That
reviewer read first what nobody except the author had read: the corrections from the second reading,
the four corrections from the comparison below and the lessons of the [trial](linux-trial.md). The
comparison and its four corrections were right. **Result: 20 findings,** one that blocked, five to
fix and 14 small ones. The author checked each one in the texts and the code. All were right, and
all are answered:

| # | Finding | Answer |
| --- | --- | --- |
| 1 | The slot tool's line for a start could be lost when Linux ends, and the order could be given again | The line is on the disk first, the order is given once, and the engine's own record is checked as well |
| 2 | A restored database and a restored machine could agree with each other and call a finished run "never started" | omniGate keeps the journal marks outside its database. The case in which everything goes back is named as a limit |
| 3 | Two scenarios were impossible for one moment just before the start, and the proof could be wrong there | Both name their moments, a new one covers that moment, and the proof says "may have run" |
| 4 | A power cut could take back a line that omniGate already knew, and a healthy machine would count as lost | Every line is on the disk before a call carries its journal mark |
| 5 | Linux could start again between preparing the sandbox and the start, without its limits | The slot tool refuses such a start |
| 6 | Nothing said when omniGate answers "go on" before a start | A requirement of its own, with the same conditions as a repeated redemption |
| 7 | The test cannot run with a made-up clock | The service uses the real one |
| 8 | A named pipe can be reached from another machine | Refused, with a scenario |
| 9 | A helper as a Windows service was never tried | Task 2.2 tries it first, and the design names the other way |
| 10 | Input could be forgotten when the disk is set back | Added to the reading of the rule in the design |
| 11 | A command that ended with Linux could be reported as failed | It has no outcome, whatever exit code the engine names |
| 12 | It was open which limits count as an outside cause | Named for each limit |
| 13 | An unknown command could be noticed too late | It is checked before the permit is shown |
| 14 | One difference from the Foundry drafts was not named | Named in the design |
| 15 | The departure from principle VII did not cover all tests by hand | Extended, with the owner's word through the ratification |
| 16 | The try of a Windows program could pass because nothing ran | Only the known refusal counts |
| 17 | Four gaps about clocks | Time to the millisecond, a rule for slow answers, two clocks for limits and a pause in place of sleep |
| 18 | Some records did not name every finding | They do now |
| 19 | Two rules of the service had no scenario | Two scenarios |
| 20 | "Characters" are counted differently in Python and .NET | Unicode code points, with such characters in the examples |

The same reviewer then checked the corrections. **15 of the 20 were closed.** Findings 9 and 15 were
closed on condition of a later test and of a sentence in the record, and 2, 12 and 18 had a rest.
Seven new points came up, one to fix and six small ones. All are answered:

| New point | Answer |
| --- | --- |
| Without its journal marks, omniGate would accept a machine that was set back | It does not start without them, and it no longer accepts "never started" once it has said "go on" |
| Small: a slow answer could hide a wrong clock | Only an answer within 1 second counts for the clock |
| Small: a paused machine may not notice it, and nobody checked Linux's clock | Every limit is checked before each call and order. Linux's clock is checked too |
| Small: a new start of Linux could lose a healthy job, and the proof after a refused start was open | The sandbox is prepared again, and the proof says what the slot tool shows |
| Small: a person could decide without knowing that a start was allowed | omniGate remembers its "go on" and shows it |
| Small: limits around the job's account also hold Docker itself | Named in the design, and task 3.6 tries them |
| Small: two records were incomplete | Completed here and in the [decisions](decisions.md) |

The author found one more case with the simulation: when only omniGate's journal marks and the
machine went back together, a job could start twice. After "go on", omniGate therefore releases no
more input for the attempt.

In a last check the reviewer found all of these points closed and one more to fix: the rule on "go
on" changed two ratified rules of the service without saying so. The change now lists both, [one
permit allows one start](../specs/omnigate-service/spec.md#requirement-one-permit-allows-one-start)
and [few things close an
attempt](../specs/omnigate-service/spec.md#requirement-few-things-close-an-attempt), each with that
one exception. Three small wishes were taken on as well: "go on" is repeated only for the same
journal mark, a machine that reports a lost journal first gets an entry, and the text says who sets
which limit. The reviewer read those edits too and found the change fit to ratify. Four small points
were left. Three sentences in the two specifications answer three of them, and only the author has
read those. The fourth is for the tests: a real service allows three refused choices today, so the
scenario with four needs the stand-in.

## Fourth reading, after the new split

On December 31 the owner chose other programs and languages for the machine, see the
[decisions](decisions.md#the-programs-on-a-machine). The same reviewer read the changed text.
**Result: one finding to fix and five small ones,** and some notes on claims and scenarios. The
reviewer found no new way to a second start. All are answered:

| Point | Answer |
| --- | --- |
| **To fix:** if omniSupervisor stays down, nothing stops the command at its time | omniManager orders the stop as well. Without a confirmation within 45 seconds the helper ends Linux |
| A rule said that no program takes orders from another one | It names the one exception |
| omniSupervisor's own line could count as proof that the command ran | Only the container engine shows that |
| The highest values were lost when omniSupervisor restarts | They outlive it, or the answer says that they cover a part |
| An interrupted preparation lost a healthy job | The sandbox is prepared again, and what is left of the first try is removed |
| A slow order could hold up the watching and the stop | Both go on during an order |
| Three claims on Rust, .NET and Linux's service manager were too strong | Reworded, and tasks 2.2 and 3.1 check them |
| Five scenarios were vague, or a rule had none that could fail | Reworded or added |

The reviewer then checked the corrections and found all of these points closed. One new fault was in
the correction of an interrupted preparation: emptying the sandbox closes the attempt, so the job
could not run after it. An order to prepare now removes what is left by itself. Eight small wishes
were taken on as well, such as an order to stop that waits for no other one. Only the author has
read these last edits.

## Simulation of the start rules

Two readings had missed a way to a second start, so the author did not rely on another one. A small
throwaway program goes through every order of steps and failures that a fixed number of failures
allows: omniManager stops, omniSupervisor ends during a start, Windows restarts, Linux ends, the
disk is set back, omniGate's database is restored, an answer is lost, a call arrives late, omniGate
stops halfway, a permit or deadline passes and a person decides. After the third reading it was
extended with its findings and run again.

- **The corrected rules held** in 37 combinations of one to three failures, about 10.4 million
  situations, counted once for each combination. No attempt started twice, after it was closed or
  without its limits. No proof was wrong, no machine was stuck and no healthy machine counted as lost.
- **All 15 versions that were wrong on purpose failed,** among them the state before findings 1 to 5 of
  the third reading and a service that starts without its journal marks.
- **Eight rules have a second one behind them.** With only the first one taken out, the other held each time.

The program is a model of the rules and not of any code. It has one job, at most two attempts and
one machine. It leaves out requests to stop, the time to stop of a running command, an operator's
freeze, authority that ends, the offline limit, clocks that differ, results and everything about
Windows, Linux and Docker. The tests in the task list still have to show all of that.

**Not covered by any reading.** The only real part that was run is Linux with Docker inside Windows,
in the trial. The other claims about Windows were compared with documentation or known behavior
only. The worker rules and the longer Foundry drafts were searched and not read in full.

## Comparison with the latest Foundry drafts

On December 30 and 31, 2026, the author compared this change with the
[shared rules](https://github.com/opensoft/openXfactory/pull/1404) at `6161a530` and the
[working rules](https://github.com/opensoft/openXfoundry-spec/pull/2) at `c7d0ef79`. The parts about
placement, choices, permits, hosts, results and recovery were read in full, and so were the comments
on both pull requests. The service code was checked at `238bfc75`.

| What the drafts say | Before | Now |
| --- | --- | --- |
| A run that a time limit, lost contact or another outside cause stopped has no outcome, and the job may run again | Such a run could be reported as a failed command. The job would then have been finished | No result. The proof names what ended the command |
| After its first choice, a machine offers at most three more for one attempt. A refusal for a cause outside the choice does not count | No limit was named | The same limit |
| Proposed in a comment and not yet in the text: a machine counts the offline limit from the moment it sent the last call that omniGate answered | It counted from the answer | It counts from the call, which is never later |
| Decided in a comment: a machine that runs only fixed commands needs a shorter list of escape tests, and no openBot | Only the full list was known | The design names it. This version still runs none |

The remaining differences are in the [design](../design.md#11-name-every-difference-from-the-drafts). The
third reading checked this comparison and its four corrections at the drafts' earlier revisions, `18ab8f48` and
`f0e5f5a2`. Both drafts changed later that day. The author read every changed rule. One of them changed a value
here, the number of choices, and one added a line to the list of differences.
