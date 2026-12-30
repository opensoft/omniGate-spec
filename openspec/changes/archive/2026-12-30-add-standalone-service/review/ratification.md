# Ratification of the omniGate service for standalone tests

Status: record
Kind: governance

Brett Heap ratified this change in the working session at 2026-12-30T12:48:32Z, by choosing
this option:

> Ratify, build here. I record it, add the three wording points, put the tasks in Speckit format and start building

"I" is Claude, which wrote the option and this record. The question was: "Do you ratify the
omniGate service proposal at commit b4cb490?"

## Baseline

Commit [`b4cb490f5edd65cafcaeeb7e83d4c41a0ba18fbb`](https://github.com/opensoft/omniGate-spec/commit/b4cb490f5edd65cafcaeeb7e83d4c41a0ba18fbb)
on [pull request 3](https://github.com/opensoft/omniGate-spec/pull/3), tree `6e1ad27dc84948d2635ce5ac9cde108e055c53e3`.

| File | SHA-256 |
| --- | --- |
| `openspec/changes/add-standalone-service/.openspec.yaml` | `9ac86cf3501065e3f371e80c10953f5109999328f6027cdcd1bcbbeab3811e0c` |
| `openspec/changes/add-standalone-service/design.md` | `9010e87d4dbb0441979ff90ac0794e5bc9518753d7011ba68bf89038f202559e` |
| `openspec/changes/add-standalone-service/proposal.md` | `b0163a1f1a49bf8f018de034a335488c04f7dede64cce7fb03609226e3c12f4b` |
| `openspec/changes/add-standalone-service/review/independent-review.md` | `fa301d7927258ab46c58605420495f26ac2832b1584143d1d7522e69df8e1936` |
| `openspec/changes/add-standalone-service/specs/omnigate-service/spec.md` | `e945e95e5942429040a2843412f0868aded1ae33a3bd0a2cfdc7335d0353ed58` |
| `openspec/changes/add-standalone-service/tasks.md` | `c7c7084c0542797d08774208b3da46c17014d283e41af9ca1fb74f655845598c` |
| `specs/002-standalone-service/plan.md` | `19a50512eebc8ea1efe5895a8308948d30bbdca9223663fbb79b2c1f047a201e` |
| `specs/002-standalone-service/spec.md` | `db90abfa6534fcf2910cde5c36eb91fb965f72f0c4fdae2fdb892736d1ce9e71` |
| `specs/002-standalone-service/tasks.md` | `a95bf4ed787a8663a7f580049f7eb90b5c365619b89d10fff419a4a974d8c504` |

## Answers to the open questions

He changed none of the suggested answers in the [design](../design.md#open-questions), so each
one is accepted.

| Question | Answer |
| --- | --- |
| May a repeated redemption release no input once any check of a redemption fails? | Yes, the stricter reading |
| How is the first numbered release of the ring rules kept apart from the service? | It is cut from the commit before the service merges. |
| Do the four open rules of the roadmap still come first? | No |
| Where does the machine-side program live? | Still open. The roadmap's first real machine needs the answer. |
| May omniGate differ from the three drafts in the eight listed places? | Yes, for standalone tests only. The drafts change before any other mode. |
| Does the job go to another machine when no worker on a machine fits? | Yes, or it waits |
| How often may a machine choose again after a refused choice? | Three times. A factory may lower this. |
| Does each worker copy get its own copy number? | Yes |
| Does a worker copy run one job at a time, and stay taken until its work is proven to have ended? | Yes |
| Is the executor checked against the settings and against what was tested on the machine? | Yes, by version and digest |
| Does "omniGate holds the identity of a worker" mean more than storing its ID, version and copy number? | Not in this version |
| Is there a limit on how many copies of one worker may work at once? | Not in this version |
| Who writes the service cases of the minimum list? | openXfactory |

The [choices by the author](independent-review.md#choices-by-the-author-that-go-beyond-the-source-rules)
that are stricter than the source rules are accepted too.

## Known at the decision

- Strict OpenSpec validation passed on the baseline.
- The independent review of the baseline found nothing blocking or important, and three minor
  wording points.
- No code of the service existed.

## Changed after the decision, as the option says

- `specs/omnigate-service/spec.md`: the three wording points, all in the requirement "A freeze
  after a recovery lasts until everything is accounted for". A first receipt goes to an authorized
  caller only. Rules that refuse a submission still apply during the freeze. A caller cannot tell
  a job that it may not see from a lost one. A stop for a lost job applies once the job is found.
- `specs/002-standalone-service/plan.md` and `tasks.md`: brought to the Speckit format.
- The status of the proposal, task 1.1 and one inaccurate sentence in the review record.

Sentences in the design that call something not yet approved describe the time before this
decision.

## Scope

The decision covers this change and building feature 002 in omniGate-code. It does not cover
merging a pull request, moving the recorded versions in omniGate, a numbered release, a change to
the three draft texts, any mode other than the standalone test, or real work.

## Later decision: the commit for the first ring rules release

On December 30, 2026 Brett Heap decided this in the working session, by choosing a step that Claude
had proposed:

> Name the commit for the first ring rules release: 8923753, newest main without the service

The first numbered release of the ring rules is cut from this commit of omniGate-code:
[`89237537c686b5ab857d8b52e12dbf447c3d4a60`](https://github.com/opensoft/omniGate-code/commit/89237537c686b5ab857d8b52e12dbf447c3d4a60).

It was the newest commit on `main`, and the service had not merged. It holds the ring rules with the
fix for incomplete ring requests. Checked on the same day:

- Both checks of this commit passed on GitHub.
- Installed alone, it has one command, `omnigate-rings`, and no package but the ring rules.
- It cannot start as a service. There is no command `omnigate` and no module `omnigate.service`.

The decision names the commit only. It makes no release and no tag.
