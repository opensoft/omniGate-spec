# Independent review of the first draft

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

## Choices by the author that go beyond the source rules

- **A repeated redemption releases no input once current authority has ended.** The source rules
  promise the same answer to a repeat, and also no further input after a withdrawal. The
  stricter reading is used.
- **No permit is redeemed for the first time during a freeze.** The source rules only stop new
  launches.
- **A stopped job never runs again,** even with a new approval. It has to be approved as a new job.
- **After a recovery, each unfinished job waits for its approver.** The source rules ask only
  that jobs which cannot be accounted for are held. A lost stop cannot be seen, so all wait.

The reviewer found that the first three do not allow more than a source rule. The first differs from
the wording of a source rule, so the owner should confirm it. The fourth came after the last
check.
