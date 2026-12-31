# Reviews of the code

Status: record

Five separate AI reviewers read the code. The first two compared it with the
[ratified requirements](../specs/omnigate-service/spec.md). One read the path from a submission to
the release of the input. The other read what follows: ends, stops, results and recovery. Both began
at commit [`b3ec178`](https://github.com/opensoft/omniGate-code/commit/b3ec178). A small change to
the result file, [`9c804d5`](https://github.com/opensoft/omniGate-code/commit/9c804d5), arrived while
they read. They proved their findings with scripts. The author, also an AI, checked each finding and
corrected the code. This is not an approval.

A finding counted only when the ratified text decided it. Each correction has a test, and the tests
for these corrections were run on `9c804d5` too, where they fail.

## First review: from the submission to the release

| What was wrong | What changed |
| --- | --- |
| The ring's limits on source, kind of work and data were checked at the submission only. | They are checked again at the placement and before every later step. |
| While the owner's pause was on, the service did not notice that authority had ended. | It does, and a stop by the owner ends authority too. |
| When the data or the network was the missing fact, the owner's decision for level 1 had no effect and the job waited for good. | A missing fact then counts as the strictest one that level 1 allows. |
| The executors that a machine's setup covers were not checked. | They are, and a setup without them excludes the machine. |
| A clear "no" to a worker did not use up one of the permitted choices. | It does. |
| Needs in the approved request that this version does not know were ignored. | The request is refused and the need is named. |
| A caller could learn from the reasons whether others had an approval, and could see text of the ring service and evidence names that a machine made up. | Every fault of an approval gives the same text, a refusal by the ring service has a fixed text, and only the evidence that the job asks for is named. The events keep the real reasons. |
| An agent could approve a job that it had submitted or issued itself. | This is refused. |
| The outcome was not sent when a claim was confirmed after the job had ended. | It is sent. |
| Text that the database cannot store caused an error, and the caller could not tell whether anything had happened. | It is refused. |
| A sign-out that arrived during a redemption could tell the machine to stop. | The machine is told to ask again. |
| A proof of the machine without a lease failed without a record. | The refusal is recorded. |
| The permit left out five fields that are not used. | They are named. |
| A machine out of service could still get a launch or a permit. | It gets neither. |
| A sign-out that came after its attempt had ended was never signed in. | Its end is reported. |
| A missing signing key was made anew. | The service does not start. Only the first start makes a key. |
| A read could act on a change before the mark had moved. | The read moves the mark first. |
| The service wrote to a database of another test run that was put in place while it ran. | It leaves that database alone. |
| A worker copy that two machines report became free when one of them lost its journal. | Only an operator who takes a machine out of service frees it. |
| A work order with addresses was accepted for a job without a network. | It is refused. |
| A choice for a place that no longer exists still signed a worker out. | It does not. |

## Second review: ends, stops, results and recovery

| What was wrong | What changed |
| --- | --- |
| A journal that was lost during a recovery was not shown to the person who lets a job go on. | It is shown as missing. A later check of the machine does not hide it. |
| A machine that only the comparison named did not have to be confirmed. | It gets a record, and the comparison cannot end without it. |
| After a recovery, an approval that lost work may have used counted as a new one. This allowed a second start under one approval. | Such an approval never counts as new. |
| One call that always failed kept back every later call to the same part. | It goes behind the others. |
| A proof that came between a journal and its comparison was lost. | It is kept with the journal. |
| A stop was shown as confirmed while the job could still run on a machine. | It is confirmed only after the comparison, with a proof for every attempt. |
| A stop from a freeze also reached a job that was submitted again later. | The third review changed this once more, see R10. |
| A health report from the future stayed the newest one. | It is not used, and an event records it. |
| The report about a lost attempt freed the worker copy of another attempt with the same number. | Only the report of the same machine frees a copy. |
| A machine that was checked before the comparison kept a place for lost work. | It keeps none. |
| A returned job was not offered again when a lost attempt freed its worker copy. | It is. |
| A machine heard only in the answer to its health report that it had to stop. | It hears this in the answer to every call. |
| A restore under an idle service was noticed only at the next change. | The next read notices it. |

Two more points came from the reviewers' doubts. A result is refused when the profile is no longer
qualified. The records say when the ring rules are the reason for waiting.

## Code scanner

SonarCloud reads every pull request. One of its points was a real fault that both reviewers had
missed: the time to check a name in a request grew with the square of its length, so one large
request from an admitted caller could keep the service busy for hours. The check now reads the name
once.

It also reports five security points that are not faults here. Four say that a program opens the
file that its operator named on the command line. One says that the test kit uses a shared folder;
the kit makes a private folder in it.

These five points are still open in SonarCloud, so its check is red on `main` of omniGate-code, and
of omniGate, which contains that code. The check is not required for a merge. Nobody has accepted
the points there. That is for the owner to decide.

## Third review: the corrections themselves

The third reviewer read only what the first two reviews had changed, up to commit
[`528d154`](https://github.com/opensoft/omniGate-code/commit/528d154). About 1,170 random runs found
no second start. A script that restored the database twice did find one, see R1. Points R3 to R8 were
new faults of the corrections. All were accepted.

| Point | What was wrong | What changed |
| --- | --- | --- |
| R1 | A second restore during a comparison could use what the parts had said before it. A finished job then started again. | All changes of one request or one step belong to one recovery. After another one they are refused. |
| R2 | The stop of a job that a comparison had rebuilt was shown as confirmed while a journal was missing. | It is not confirmed until that journal was compared. |
| R3 | One unusable answer about one approval kept the whole recovery frozen. | The service asks for each approval with its own stored call. Only that job waits. |
| R4 | A journal that came later used up an approval that was really new. | Approvals from before the recovery are asked for once, right after the first comparison. |
| R5 | A stop was never confirmed when the machine proved the end after an operator's check, or when another machine lost its journal later. | Both cases are confirmed. |
| R6 | One answer could tell a machine to stop and to go on with the same attempt. | It gets one order for one attempt. |
| R7 | A restore that the last look of an answer noticed did not hold back the input. | The input does not leave. This missed one case, see R12. |
| R8 | A list of needs in the wrong form made the service fail. | It is refused. A test now tries about 470 odd forms of a request. |
| R9 | A returned job was not offered again after a late sign-out was signed in. | It is. |
| R10 | A stop from a freeze was dropped when the caller repeated its first request, so the job could run. The reviewer called this a question of reading. | Such a job is refused by name. The text says that no attempt follows a recorded stop. |

The reviewer's scripts and its random runs were repeated on the corrected code. They showed no second
start and none of these faults.

## Fourth and fifth review: the corrections to R1 to R10

Two more reviewers read what the third review had changed, from `528d154` to
[`a89e3c6`](https://github.com/opensoft/omniGate-code/commit/a89e3c6). They worked separately, and each
missed a fault that the other proved. All three findings were accepted.

- The fourth reviewer read the changes, ran the whole suite and tried R3, R4 and R8 with tests of its
  own. It found R11.
- The fifth reviewer undid each correction in a copy of the code, and a test for that correction then
  failed. About 700 random runs showed no second start. They also noticed few of the versions that were
  broken on purpose, so they say little about other faults. It found R12 and R13.

| Point | What was wrong | What changed |
| --- | --- | --- |
| R11 | After a recovery, any refusal by the approval service counted as "this job has no approval". An approval that lost work had used then counted as new, and the job started again under it. The code did this before the third review too. | Only one exact answer says that a job has no approval. After any other refusal the service asks again, and only that job waits. |
| R12 | The input still left when another request noticed the restore first. No second start followed. | Every read of one request or one step belongs to one recovery too, and not only every change. |
| R13 | A part that called an address under its own name, where it has no operations, made the service fail. The last corrections had caused this. | The call is refused. |

The author corrected R11 in [code 7](https://github.com/opensoft/omniGate-code/pull/7), and R12 and R13
in [code 8](https://github.com/opensoft/omniGate-code/pull/8). The tests for these corrections fail on
the code before them. The fifth reviewer also showed that the test of R7 proved less than it said, so
code 8 replaces it. Nobody but the author has read the corrections to R11 to R13.

## Four tests that show too little

[Decision 8](../design.md#8-prove-it-with-counted-tests) lists 56 cases and what must be seen in each.
When the tests were [offered to openXfactory](https://github.com/opensoft/openXfactory/pull/1427), after the merge, four cases
turned out to have a test that showed less than this list asks. Every one of the 167 scenarios has a
test, but the list of cases is a separate one.

| Case | What its test did not show |
| --- | --- |
| One approved job under two operation IDs | The one start. The test ended before anything started. |
| Two jobs for the last place | The same |
| A normal job on a machine with three copies of one worker | The same |
| The same, but the machine has not closed the attempt, and the answer then arrives late | The late answer. It never arrived in the test. |

The four tests were completed on December 30, 2026 in
[code 6](https://github.com/opensoft/omniGate-code/pull/6). Each now shows its one start, and the
service passed them without a change. The author also broke the service on purpose in seven ways that
the old tests did not notice. The new tests notice each of them.

## Left as it is

The text does not decide these points. Each is a question for the owner before real use, and none
of them allows a second start.

- The first caller who submits an approved job in its own scope owns it. An approval does not name
  the caller.
- A job that asks for private data may run at isolation level 1 when the ring permits that data.
- A job with a missing or wrong tenant is accepted and then waits. The operator sees the reason.
- When an approver is replaced, the text does not say whether the new one may settle older attempts.
- The version knows one need only, the fixed command. It refuses every other need.
- A machine's journal does not say since when it exists. A shortened journal looks complete.
- Each answer to a machine first asks the other parts about each of its attempts, as the text asks. A
  slow part makes these answers slow.
- A machine that shows a used permit again while its job runs is told to stop. The answer to its health
  report says to go on.
- A stop that is requested during a recovery, for a job that the comparison never finds, stays in force.
  The same caller cannot submit that job later.
