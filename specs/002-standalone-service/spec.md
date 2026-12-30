# Feature 002: the omniGate service for standalone tests

Status: ratified with the change below

Implements the change [add-standalone-service](../../openspec/changes/archive/2026-12-30-add-standalone-service/proposal.md).
It is stage 2 of the [roadmap](https://github.com/opensoft/omniGate/blob/main/ROADMAP.md).
The owner ratified that change on December 30, 2026, see the [record](../../openspec/changes/archive/2026-12-30-add-standalone-service/review/ratification.md).

## What a user gets

- **A developer** can start omniGate with stand-ins from a public checkout and send a
  made-up job from the request to a recorded result.
- **A reviewer** can see, as counted starts and releases of input, that no test case led to
  a second start.
- **A factory** can see that its own settings, and no change of code, are enough.

## Done when

1. A normal job gives one start, one release of input and one verified result.
2. The same request sent twice gives one job. Changed content under the same operation ID conflicts.
3. Two jobs that compete for the last place give one start.
4. An approval withdrawn just before the start gives no release of input and no start.
5. A reused, expired or wrong-machine permit is refused and recorded each time.
6. A lost answer, a restart at any step of a job or a restored database gives one start at most.
7. The same tests pass with made-up settings for three different kinds of factory.
8. The service refuses to start in any mode but the standalone test, with a part or a database from outside the test run, or with a supplied key.
9. Every scenario of the change has a test that can fail, including the ones for sign-outs, held attempts, stops and operators.
10. Each deliberately broken version fails the test that it names.
11. The tests pass on GitHub with no key and no connection outside the test environment.
12. A machine's choice of worker is checked before any input is released. A refused choice, a silent factory and a returned permit each give no release of input and no start.
13. Several copies of one worker can work at the same time, and no copy does two jobs at once.

## Not included

A combination test, real work, agents, keys, sandboxes, node maintenance, governed hosts,
the installer, GitHub Actions jobs and a numbered release. Each is a later step.
