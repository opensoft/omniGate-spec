# Feature 010: the first omniManager, for combination tests

Status: ratified with the change below

Implements the change [add-omnimanager](../../openspec/changes/add-omnimanager/proposal.md). It is stage 3 of the
[roadmap](https://github.com/opensoft/omniGate/blob/main/ROADMAP.md). The owner ratified that change
on December 31, 2026, see the [record](../../openspec/changes/add-omnimanager/review/ratification.md).

## What a user gets

- **A tester** can send one approved, made-up job to a throwaway machine and see it run there once,
  with one recorded result.
- **A reviewer** can see, as counted starts and releases of input, that no interruption leads to a
  second start.
- **An author of another machine side** can check every message with published examples and without
  omniGate's code.

## Done when

1. The service starts in a combination test too, and still refuses real work.
2. A made-up machine that knows only its set-up file and the service's answers finishes a job.
3. A lost answer with a new signed copy ends no healthy job.
4. The service has the last word before a start and remembers that it said so.
5. The service notices a machine that was set back, also when its own database was set back too.
6. A program in another language accepts the published examples and refuses each changed one.
7. The test kit serves a machine from outside, loses answers and cuts contact at a named step.
8. omniSupervisor passes its own tests with no omniManager present.
9. omniManager and omniKeeper pass their own tests on Windows without Linux.
10. Each broken version fails the test that it names.
11. The combination test passes by hand on a throwaway machine: one start, one release of input and
    one verified result, and then every interruption in the specification.
12. Every scenario of the change has a test, or a named step of the combination test.

## Not included

Real work, enrollment, installation, updates, agents, keys, openBot, several slots, Windows jobs,
virtual machines, clean-up of old files and a numbered release. Each is a later change.
