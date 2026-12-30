# Data model: the omniGate service

The database holds these records. The names are those of the tables. "One" means that the
database itself refuses a second one.

| Table | One | Holds |
| --- | --- | --- |
| `run` | row | The test run, the mode, the recovery number, the number of the last change, both freezes |
| `receipts` | per caller scope and operation ID | The digest of the request and its first answer |
| `jobs` | per job ID | The approved request, its digest, the claim, the level, a stop, and how it ended |
| `approvals` | per approval ID | Each approval of a job, and the change that added it |
| `attempts` | open or held per job, and per job and number | The machine, ring, profile and launcher, its state, the accepted choice, the sign-out, the start and the proven end |
| `permits` | per attempt | Everything the permit binds, its expiry, its one redemption and the one-time value |
| `choices` | per permit and one-time value | Each choice that a machine showed, and whether it was accepted or why not |
| `taken` | not freed per worker and copy number | Which attempt has a worker copy, until it is free again |
| `reservations` | per job and number | The capacity taken from the machine and the ring, and its one release |
| `listed` | per job and number | After a recovery: each lost attempt or step, with its machine and worker copy |
| `results` | - | Each reported result, the checks on it and what was verified |
| `messages` | per part and key | Each call to another part, until it is confirmed |
| `machines` | per machine | Its last report, whether it is in service, whether its journal is compared |
| `returned` | per job and machine | Why a job does not go back to that machine yet |
| `events` | - | Every request, refusal and change in order. A trigger refuses changes to it. |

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

An attempt that lists lost ones leaves `held` only by a decision.

Three questions have their own answers and do not follow from the state: whether the capacity is
released (`reservations`), whether the worker copy is free (`taken`, `listed`), and whether the
job may run again (`jobs`).

## Order of one change

1. Take the shared lock, then the next change number.
2. Write the change, its events and the calls that it causes.
3. Commit.
4. Move the mark.
5. Send the answer or make the calls.
