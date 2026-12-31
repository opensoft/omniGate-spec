# Data model: what the service and a machine say to each other

What changes in feature 010. The rest stays as in [feature 002](../002-standalone-service/data-model.md).
Every format is `provisional` and lives in `src/omnigate/service/formats/` of omniGate-code. The
examples with exact bytes are in `examples/machine/` there.

## A call of a machine

| Field | Meaning |
| --- | --- |
| `marks.newest` | The digest of the last line of the machine's journal |
| `marks.known` | The journal mark that the machine believes the service has. `null` when it believes that there is none |
| `call` | What the operation needs, as before |

Only the report of a lost journal may come without `marks`. When `marks.known` is not what the
service has, the answer has status 409 and the class `other journal mark`. Its field `journal` names
what the service has: a digest, `null` or the word `lost`. Nothing else happens then.

## What is new in a call

| Call | Field | Meaning |
| --- | --- | --- |
| `health` | `report.not_fit` | Why the machine takes no work. Missing when it is fit |
| `health` | `attempts[].until` | The end of the signed copy that the machine has, or `null` |
| `health` | `start` | The one attempt that the machine is about to start |
| `result` | `failed` | Why the command failed. `output` may be missing then |
| any proof | `ended_by` | What ended the command |
| any proof | `command` | `ran`, `did not run` or `may have run` |
| any proof | `used` | The measured use, when there is no result |
| `journal` | the step `start allowed` | The service said to go on with this start |

## What is new in an answer

| Answer to | Field | Meaning |
| --- | --- | --- |
| every call | `time` | When the answer leaves, to the millisecond |
| `redeem`, do `start` | `source`, `evidence` | What the result has to name |
| `redeem`, do `choose again` | `choice_at_fault` | Whether the choice itself was the cause |
| `redeem`, do `stop` | `start_allowed` | The service had already said to go on with this start |
| `health` | `start` | `go on` or `stop` for the attempt that is about to start |
| a proof | `proof`, `later` | Whether the proof counts, and when not, whether it still can |

## Records

| Where | Field | Meaning |
| --- | --- | --- |
| `attempts` | `allowed` | When the service said to go on with the start |
| `attempts` | `asked` | A digest of that report, to tell the same one from another |
| `attempts`, `listed` | `ending` | What the machine's proof says about the end of the command |
| `machines` | `called` | The machine has called at least once, so its journal mark must exist |
| every record | `mode` | The mode of this test. A database holds one mode only |
| The state folder | `journals/<machine>.json` | The newest journal mark, or the word `lost`. Never in the database |

## The set-up file of a machine

One JSON file: `version`, `mode`, `run`, the `service` with its address and public key, the `machine`
with its name, kind, token and key, the `lease` with its end, the worker `copies` with their binding
revisions, the `executor`, the `limits` of the machine and the `commands`. Nothing in it is worth
anything outside the test.
