# Data model: the omniGate service

The database holds these records. The names are those of the tables. "One" means that the
database itself refuses a second one.

| Table | One | Holds |
| --- | --- | --- |
| `run` | row | The test run, the mode, the recovery number, the number of the last change, both freezes |
| `receipts` | per caller scope and operation ID | The digest of the request and its first answer |
| `jobs` | per job ID | The approved request, its digest, the claim, the level, a stop, and how it ended |
| `approvals` | per approval ID | Each approval of a job, and the change that added it. The change is 0 when a comparison found the approval, so it never counts as a new one. |
| `attempts` | open or held per job, and per job and number | The machine, ring, profile and launcher, its state, the accepted choice, the sign-out, the start and the proven end. Also what the ring rules read when it was placed. |
| `permits` | per attempt | Everything the permit binds, and its expiry |
| `choices` | per permit and one-time value, and accepted per permit | Each choice that a machine showed, and whether it was accepted or why not |
| `redemptions` | per permit | The one-time value that released the input |
| `taken` | not freed per worker and copy number | Which attempt has a worker copy, until it is free again |
| `reservations` | not released per job, number and machine | The capacity taken from the machine and the ring, and its one release |
| `listed` | per job, number and machine | After a recovery: each lost attempt or step, with its worker copy, its proof and the held attempt that lists it |
| `results` | verified per job | Each reported result, the checks on it and what was verified |
| `messages` | per part, call and key | Each call to another part, until it is confirmed. The end of a sign-out that came late has its own key, so it is reported as well. |
| `machines` | per machine | Its last report, whether it is in service and who took it out, its journal with the proofs that came after it, whether that is compared, and whether it was lost before that |
| `returned` | per job and machine | Why a job does not go back to that machine yet |
| `stops` | per job and caller scope | A stop for a job that the database has lost. It applies when the comparison finds that job for that caller. After the freeze it refuses a new submission of that job. |
| `events` | - | Every request, refusal and change in order |

A trigger refuses every change to `events`, `receipts`, `choices` and `redemptions`.

After a recovery, the service asks for the present approval of each unfinished job. These are calls in
`messages` like all others. Until the answer is there, no approval of that job counts as a new one.

A machine that only the comparison names gets a row in `machines` too. The operator
then has to say what became of it.

The machine belongs to the key of a place and of a lost attempt. After a restore, the database can
number a new attempt as a lost one that runs on another machine.

Three things are files outside the database: the recovery number with the test run, the mark with
the number of the last change, and the service's signing key.

## States of an attempt

An attempt is `open`, `held` or `closed`. Only one attempt of a job is not closed.

| From | To | When |
| --- | --- | --- |
| open | closed, never started | Refused sign-out, stop before the factory has answered, expiry without a redemption, or the machine's proof |
| open | held | The outcome is uncertain, the result is refused or waits for the domain, or a deadline passed |
| open or held | closed, verified | The service verified a result |
| open or held | closed, stopped | A stop was requested and the end is proven, unless a complete result waits for the domain |
| held | closed, decided | The right person recorded a decision |

An attempt that lists lost ones leaves `held` only by a decision. The database refuses every other
end. When the comparison makes a held attempt for a job, that attempt gets a number above every
number that the comparison shows for the job.

Three questions have their own answers and do not follow from the state: whether the capacity is
released (`reservations`), whether the worker copy is free (`taken`, `listed`), and whether the
job may run again (`jobs`).

## Order of one change

1. Take the shared lock, then the next change number.
2. Write the change, its events and the calls that it causes.
3. Commit.
4. Move the mark.
5. Send the answer or make the calls.

A read can see a change between steps 3 and 4. It then moves the mark itself before anyone uses what
it read. A read that finds an older database than the mark starts a recovery.

All changes of one request or one step belong to the recovery number under which it began. After
another recovery they are refused, because what was read or asked before no longer counts.
