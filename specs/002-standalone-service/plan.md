# Plan

Status: draft

Use Python 3.12 on Linux, as the ring rules do, and PostgreSQL for the
records, as the owner decided.

| Part | Place in omniGate-code |
| --- | --- |
| The service and its command `omnigate` | `src/omnigate/service/` |
| The four ways in: caller, host, operator, decision | `src/omnigate/service/api/` |
| Records and the database steps | `src/omnigate/service/records/` |
| One interface for each part that omniGate asks | `src/omnigate/service/ports/` |
| Provisional formats for the request, the permit and the launcher contract | `src/omnigate/service/formats/` |
| Stand-ins, the counting observer and the test clock | `testkit/` |
| Made-up settings for three kinds of factory | `testkit/settings/` |
| Deliberately broken versions | `testkit/broken/` |
| Tests of the service | `tests/service/` |
| Check on each pull request | `.github/workflows/standalone.yml` |

## Order of work

1. **Try the ring rules as they are,** with the pass conditions in [decision 7](../../openspec/changes/add-standalone-service/design.md#7-take-ring-decisions-from-the-ring-rules).
   Record the result before any other step.
2. **Records first.** Build the database steps and test them alone: one job for each job ID,
   one open attempt, one receipt, one redemption, the race for the last place, and the
   recovery number with its mark.
3. **Then the path of one job,** with the stand-ins.
4. **Then every refusal and every fault:** repeats, lost answers, restarts at each step, a
   restored database and held attempts.
5. **Then the three settings, the broken versions and the check on GitHub.**

## The ratified testing rules, scenario by scenario

The [testing rules](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/give-omnigate-its-own-triad/specs/factory-component-assembly/spec.md)
are an entry condition for this feature. This table says what this version does for each
scenario of the three requirements on testing. The other three requirements concern how the
repositories fit together. One of their scenarios reaches this version, "A factory setting would
allow more". It is covered: the service refuses to start with such a setting.

| Scenario | This version |
| --- | --- |
| A developer tests omniGate alone | Covered. The database belongs to one test run, so its records stay apart from real ones. |
| A release without the service is tested alone | Unchanged. The ring rule tests keep passing alone. |
| A test does not finish | Covered. A skipped or unfinished required test fails the run. |
| A release passes alone and fails in the combination | Not here. openXfoundry tests the combination, and this version offers no combination test. |
| Fake approvals meet a real machine | Covered for omniGate: it does not start. The machine's own refusal belongs to the machine side. |
| A test names a real service | Covered |
| A stand-in is left in the settings for real work | Covered more strictly: this version starts for no real work at all. |
| A volunteer's machine joins an open ring | Not here. It needs real work. |
| A component with the wrong identity answers | Covered |
| A test is given a real key | Covered. Every supplied key is refused. |
| Someone gives an enrolled machine the keys of a test | Not here. It belongs to the machine side. |
| A test permit reaches a real machine | Prepared: every permit names its mode. The refusal itself needs a machine side and real work. |
| A release drops a required test | Waits for the minimum list in openXfactory |
| A release empties a required test | Prepared: the observer's counts are part of each result. |
| A release empties a test that no stand-in sees | Prepared: each result carries the digest of its settings and steps. |
| A release calls a group not applicable | Waits for the minimum list |
| The list gains a case | Not here. openXfoundry judges its selected release. |
| A shared contract changes | Not here. openXfactory tests it with the shared stand-ins. |
| Someone starts a broken version for real work | Covered |

## Shape check

Code goes to the code leg and decisions stay here. The root moves its recorded versions
only after both pull requests have merged. This feature enrolls no machine, uses no key and
starts no real work.
