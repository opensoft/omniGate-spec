# Independent reviews

Status: record

A separate AI reviewer compared commit
[`35f6f70a40c08917bcdb0f979eb179e5156369f1`](https://github.com/opensoft/omniGate-spec/commit/35f6f70a40c08917bcdb0f979eb179e5156369f1) with the source rules. It had
the texts and no view from the author. The author, also an AI, then checked its findings
against the sources and changed the draft. This is not an approval.

The reviewer found 10 blocking, 13 important and 6 minor points. All were accepted.

## Blocking

| Point | What was wrong | What changed |
| --- | --- | --- |
| B1 | A permit from before a restore could expire and free the job for a second start. | Such an attempt is now held. |
| B2 | Nothing said what a further attempt needs. | It needs proof that no input arrived, or a new approval. |
| B3 | One approval could give two jobs under two operation IDs. | The approval and its single claim are checked first. The second review completed this, see N2. |
| B4 | A stop request did not block a later redemption. | It does now. |
| B5 | The redemption left out qualifications, isolation evidence and the host proof. | All checks that apply are listed. |
| B6 | Nothing said which worker or machine is eligible. | A new requirement lists the evidence. |
| B7 | The operator could settle a held attempt, and closing it could free capacity. | Only the approver, a deputy or the Foundry owner decides. Capacity is a separate question. |
| B8 | A redemption could be repeated after the permit had expired. | The repeat ends with the permit. |
| B9 | The checks on a result were incomplete. | The full list is there, with ring membership. |
| B10 | A job without a usable ring could wait. | It is refused. |

## Important

| Point | What changed |
| --- | --- |
| I1 | The full list of what closes an attempt, and a cancellation while the factory is silent |
| I2 | Signing keys last for one test run, not one start |
| I3 | A mark outside the database shows most restores. The second review completed this, see N4 and N5. |
| I4 | The service sets the isolation level from facts |
| I5 | The ring and the needs travel in a provisional job record that the approval covers |
| I6 | The permit's fields are listed |
| I7 | The launcher rules are complete, and host pull is a launcher |
| I8 | Each contact tells a machine whether to go on |
| I9 | Three classes of unsuccessful answers, and three separate facts about a result |
| I10 | A database belongs to one test run |
| I11 | Every scenario needs a test, and the operator operations have a requirement |
| I12 | The limits of the ring code are stated, and its trial has pass conditions |
| I13 | The own stand-ins and the pending ring rules release are now questions for the owner |

## Minor

The worker rules and the ring rules are now among the source rules. Differences are recorded
for the Foundry owner. Two scenarios about future changes became tasks. A saved copy of a
worker record does not count as a sign-out. Measured use is kept with the attempt. The
description of SQLite is corrected.

## Second review

The same reviewer read the corrected text at
[`b772a4d`](https://github.com/opensoft/omniGate-spec/commit/b772a4d). It found 24 of the 29
points resolved and 5 partly resolved, and reported 2 blocking, 7 important and 4 minor points.
All were accepted.

| Point | What was wrong | What changed |
| --- | --- | --- |
| N1, blocking | A stopped job could be placed again, because its approval was still current. | A stop ends the job. |
| N2, blocking | A new approval could open a second job beside a held attempt. | A job is known by the approval service's job ID, and a new approval joins that job. |
| N3 | A person with several roles could not settle a held job. | A role gives no right to decide and takes none away. |
| N4 | The mark missed some restores. | Changes are numbered in their final order, the mark moves before anything leaves, and the operator reports each restore. |
| N5 | A restart could end the freeze. | The freeze is stored until the comparison is confirmed. |
| N6 | Four places checked four different lists. | All use one list, current authority. |
| N7 | It was unclear what closes a held attempt. | Results, proof of an end and decisions are kept apart. |
| N8 | The ring's permitted sources and data were missing. | They are checked at placement and in current authority. |
| N9 | Two rules on capacity disagreed. | There is one rule, and "out of service" is defined. |
| N10 to N13 | A waiting job had no way out, and some rules had no scenario. | The Foundry owner may decide a level, and the scenarios exist. |

## Final check

The same reviewer checked the changes at
[`2608715`](https://github.com/opensoft/omniGate-spec/commit/2608715) and followed each path of
a job through the rules. It found no blocking point, 4 important ones and 1 minor one. All were
accepted. The changes below have not been reviewed again.

| Point | What was wrong | What changed |
| --- | --- | --- |
| F1 | A restored database could have lost a stop, and the job could then start. | After a recovery, each unfinished job waits for its approver. |
| F2 | A job that the database had lost had no attempt to settle. | A held attempt is reconstructed for it. |
| F3 | A machine out of service could be told to go on. | It is told to stop. |
| F4 | "The job has ended" was not defined. | It is, and a verified result ends a job. |
| F5 | A stopped job with a refused result fitted two rules. | The stop rule applies. |

## Review after the choice of the worker moved to the machine

The owner asked that omniGate picks the machine and that the machine picks the worker. Another AI
session drafted that change, and the author corrected it. A new AI reviewer then compared
[`c552a69`](https://github.com/opensoft/omniGate-spec/commit/c552a692dfaa2de3a60a139faac95dd3275afabd)
with the source rules. It read this record only after it had written down its own findings. It
reported 5 blocking, 13 important and 9 minor points. All were accepted. Several of them were
already in the earlier text.

| Point | What was wrong | What changed |
| --- | --- | --- |
| V1, blocking | A repeated redemption could get input after a decision had closed the attempt, so a job could start twice. | Input goes only to an open attempt whose checks all hold. |
| V2, blocking | After a restore, a lost attempt was rebuilt only when its job was lost too. | It is rebuilt in both cases. |
| V3, blocking | After a restore, a lost choice freed its worker copy. | The copy stays blocked until its work is proven to have ended. |
| V4, blocking | An executor had to be listed, but not tested on that machine. | The escape tests and the qualification must cover it. |
| V5, blocking | The list of differences from the drafts was incomplete. | It has seven entries and stands in the rules. |
| V6 | A returned job could wait for ever. | A closed attempt there or the operator lifts the block, and a taken copy no longer counts as left. |
| V7 | "Never started" did not fit an answer that was lost. | It now means that the machine received nothing and began nothing. |
| V8 | A silent attempt on a reachable machine was never held. | It is held when a deadline passes. |
| V9 to V11 | A lost machine, a lost out-of-service note or a second restore could block or escape the freeze. | Each has a rule. |
| V12 | It was unclear when a worker copy is free again. | One list says so. |
| V13 | A choice was accepted for a closed attempt. | It is refused. |
| V14 | Work of a closed attempt was not told to stop. | It is. |
| V15 | Two rules disagreed on repeating a launch. | A launch is not sent again. |
| V16, V17 | Two ratified ring rules had no place: the domain's own check of a result, and proof that nothing of an attempt remains. | Both are required. |
| V18 | The owner's wishes on a worker's identity and on lessons were not carried out. | Decision 9 says how, and what is still open. |

Nine rules had no scenario and now have one. The minor points were corrected too.

The same reviewer then checked
[`f67c866`](https://github.com/opensoft/omniGate-spec/commit/f67c866807f8ec71a46be7f6b319a91e8c9393b8).
All five blocking points were resolved for the reported cases. The fixes had added 2 blocking
points, and the reviewer also found 6 important and 8 minor ones. All were accepted.

| Point | What was wrong | What changed |
| --- | --- | --- |
| W1, blocking | After a restore, one held attempt stood for several lost ones, and proof from one machine closed it for all. | It lists each lost attempt, and only a decision closes it. Each place and worker copy needs proof from its own machine. |
| W2, blocking | A machine could prove that it received nothing, and the input could still arrive and start the job. | The proof must show that the machine closed the attempt in its journal. |
| W3 | Some checks of a choice could not hold any more at the redemption. | The redemption names the checks that it repeats. |
| W4 | A stop and a missing answer of the domain gave opposite orders. | The attempt stays held until the domain answers or a person decides. |
| W5 | A job could be placed for a worker copy that was not free yet, and then wait for the operator. | Only free copies count, and a freed copy lifts the block. |
| W6, W7 | After a restore, a worker copy could stay blocked for ever, and several lost jobs could not share a place. | The end is reported in any case, and work with a proven end keeps nothing. |
| W8 | Input that arrived and was refused fitted no rule. | It counts as work that ended. |

An eighth difference from the drafts is now listed. The rule on waiting security updates was
missing and is there.

The reviewer then checked
[`930017c`](https://github.com/opensoft/omniGate-spec/commit/930017c5921d86839fc936519bebf65b9c3547da)
and found no blocking point, 6 important ones and 8 minor ones. All were accepted.

| Point | What was wrong | What changed |
| --- | --- | --- |
| X1 | A machine that waited for the sign-out was told both to ask again and to stop. | It asks again while only the sign-out or the end of an operator's freeze is missing. |
| X2 | A stopped job without a result could stay held. | It closes. |
| X3 | After a restore, a worker copy could look free while its sign-out was still open. | It stays blocked until the factory shows none. |
| X4 | Nothing said what happens to a result of an attempt that lists lost ones. | It is recorded and shown to the person who decides. |
| X5 | A lost job that was sent again during the freeze could escape the comparison and run twice. | No job is created during such a freeze. |
| X6 | The eighth difference named only half of the draft rule. | Both texts are quoted. |

The reviewer last checked only the changes in
[`990524a`](https://github.com/opensoft/omniGate-spec/commit/990524a5ae8f667a5e20c455d7301086693623ff).
It found no blocking point and no way to a second start. Three important points and six minor
ones were left, all about restored databases, this record and one sentence of the proposal. All
were accepted: a caller now
learns during the freeze that the effect is unknown, each lost step of the service counts as lost,
and no result is verified before the comparison is confirmed.

The reviewer then read
[`b4cb490`](https://github.com/opensoft/omniGate-spec/commit/b4cb490f5edd65cafcaeeb7e83d4c41a0ba18fbb)
and found nothing blocking or important. Three minor wording points were left, all about what a
caller is told during the freeze after a recovery. They were added with the
[ratification](ratification.md).

## Choices by the author that go beyond the source rules

- **A repeated redemption releases no input once current authority has ended.** The source rules
  promise the same answer to a repeat, and also no further input after a withdrawal. The
  stricter reading is used.
- **No permit is redeemed for the first time during a freeze.** The source rules only stop new
  launches.
- **A stopped job never runs again,** even with a new approval. It has to be approved as a new job.
- **After a recovery, each unfinished job waits for its approver.** The source rules ask only
  that jobs which cannot be accounted for are held. A lost stop cannot be seen, so all wait.
- **After a recovery, work that lost a step is stopped** and its approver decides, even when it was
  going well.
- **A worker copy stays taken after a decision** until its work is proven to have ended or its
  machine was checked. The source rules let the factory sign the worker in earlier.

The reviewer found that the first three do not allow more than a source rule. The first differs from
the wording of a source rule, so the owner should confirm it. The fourth came after the last
check.
