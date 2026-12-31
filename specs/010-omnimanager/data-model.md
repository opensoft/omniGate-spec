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

## The orders to omniSupervisor

Their formats are in `machine/formats/`, because omniGate never sees them. An order is one object
with one name in it.

| Order | Carries | Done means |
| --- | --- | --- |
| `prepare` | The attempt, the command file, the text of each input | The container is there, and its settings were read back |
| `start` | The attempt, the start deadline, the time to stop | The engine shows that the command began |
| `extend` | The attempt, a later time to stop | The new time is on the disk |
| `look` | An attempt or none | The answer says what is there now |
| `stop` | The attempt | It is closed for good, and nothing of it runs |
| `empty` | The attempt | The same, and a look found nothing left of it |

| Field of the answer | Meaning |
| --- | --- |
| `class` | `done`, `refused` when no command began because of the order, or `failed` when something went wrong on the way |
| `reason` | For people, when the order was not done |
| `time`, `linux` | The time of Linux, and a name for this start of Linux |
| `not_fit` | What speaks against work here. Empty when nothing does |
| `attempt.state` | `not known`, `preparing`, `prepared`, `started` or `closed` |
| `attempt.command` | `ran`, `did not run` or `may have run` |
| `attempt.end` | What ended the command, and its exit code. Only `the command itself` is an outcome |
| `attempt.used` | What the command used, once it ran. See below |
| `attempt.output`, `attempt.log` | In the answer to `look`, once the command ended by itself |
| `slot` | Whether a look found the slot empty, and what is left. In the answers to `look` and `empty` |

omniSupervisor's list is one file. It holds a digest of its attempts, so a damaged or missing one is
noticed, and then nothing starts.

## The fixed sandbox

These values are in omniSupervisor's program. No order, permit or input can change one.

| What | The container | Around all that the job's account runs |
| --- | --- | --- |
| Processor | 1 | 1.5 |
| Memory | 512 MiB, no swap | 1,536 MiB, no swap |
| Processes | 64 | 400 |
| Output folder | 16 MiB and 1,024 files, a file system of its own | |
| What the command prints | 2 files of 1 MB are kept. When it was more, the answer has no `attempt.log` | |

The container has no network, no rights and a root folder that nobody can change. It sees three
folders: `/in` and `/omni` to read, and `/out` to write. In `/omni` is the small program that waits,
and the file that lets the command begin. Its account has a number that belongs to nobody in Linux.

omniSupervisor compares every setting that the container engine shows. A setting that it does not
know counts as a wrong one, unless it is empty. From Linux it reads the limits, the number of
processes, the rights, the network and every folder of the container that waits.

## What omniSupervisor measures

Once a second it reads processor time, memory, the number of processes and the size of the output
from Linux. This never asks the container engine, so an engine that hangs delays neither a look nor
the stop at the time to stop. Each look is one line in the file `used` beside the files of the
attempt. So the values outlive omniSupervisor, and a gap in the record can be seen.

| Field of `attempt.used` | Meaning |
| --- | --- |
| `ms` | From the moment when the command was let go to its end, as the container engine names it. Missing after an end of Linux |
| `newest` | The values of the last look, and its time |
| `highest` | The highest values so far. For all but the output, Linux itself keeps them |
| `partly` | The highest values that cover only a part of the run, because nobody looked for more than 2 seconds |

A value that Linux does not show is missing. When the container is removed, these values move to the
list.

## omniSupervisor as a service

It has a part that measures, a part that looks at the container engine, and a part that takes
orders. Each gives a sign of life, and an order gives one with every step. When a part gives none for
30 seconds, omniSupervisor ends itself. When omniSupervisor as a whole gives none, Linux ends it.
Linux starts it again after 1 second, however often that happens. It takes the first order only after
it has compared its list, the container engine and the time to stop.

Right after an installation, an operator has the empty list made once, and names a harmless Windows
program. A machine whose list is gone never gets a new one by itself, because that would allow a
second start.

## The look for Windows

| What | How often | What makes the machine unfit |
| --- | --- | --- |
| Folders and drives of Windows | Once a second | Any mount of the kinds `9p`, `drvfs`, `virtiofs`, `cifs`, `smb3`, `ntfs` or `ntfs3` |
| The harmless Windows program | Once for each start of Linux | Everything except the known refusal, and also that nobody has tried yet |

The known refusal is the one that the [trial](../../openspec/changes/add-omnimanager/review/linux-trial.md)
measured: the try ends with code 1, prints nothing, and Linux says `UtilAcceptVsock` and
`accept4 failed 110`. When another version of Windows Subsystem for Linux says something else, the
machine is unfit until that text was tried and added.

## The observer's file

omniObserver writes one JSON line for each event to `/var/lib/omniobserver/starts`, and reads the
next event only when the line is on the disk.

| `event` | Meaning |
| --- | --- |
| `start` | A container started: `time_nano`, `container`, and `job` and `number` when it has them |
| `watching` | The observer follows the container engine from now on. `whole` is false when the engine may have forgotten a start since the last line |
| `away` | The engine or the connection ended |
| `not readable` | The engine said something that is no start of a container |

## The set-up file of a machine

One JSON file: `version`, `mode`, `run`, the `service` with its address and public key, the `machine`
with its name, kind, token and key, the `lease` with its end, the worker `copies` with their binding
revisions, the `executor`, the `limits` of the machine and the `commands`. Nothing in it is worth
anything outside the test.
