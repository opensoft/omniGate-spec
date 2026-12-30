# Independent review of the first draft

Status: record

A separate AI reviewer compared commit
[`35f6f70a40c08917bcdb0f979eb179e5156369f1`](https://github.com/opensoft/omniGate-spec/commit/35f6f70a40c08917bcdb0f979eb179e5156369f1) with the source rules. It had
the texts and no view from the author. The author, also an AI, then checked its findings
against the sources and changed the draft. This is not an approval, and the corrected text has
not been reviewed again.

The reviewer found 10 blocking, 13 important and 6 minor points. All were accepted.

## Blocking

| Point | What was wrong | What changed |
| --- | --- | --- |
| B1 | A permit from before a restore could expire and free the job for a second start. | Such an attempt is now held. |
| B2 | Nothing said what a further attempt needs. | It needs proof that no input arrived, or a new approval. |
| B3 | One approval could give two jobs under two operation IDs. | The approval and its single claim are checked first, and one approval gives one job. |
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
| I3 | A mark outside the database shows that it was restored |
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

## Added by the author

A repeated redemption releases no input after a stop or a withdrawn approval. The source rules
promise the same answer to a repeat, and also no further input after a withdrawal. The
stricter reading is used here.
