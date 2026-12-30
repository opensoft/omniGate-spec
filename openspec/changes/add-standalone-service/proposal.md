# Add the omniGate service, for standalone tests only

Status: draft

## Why

**omniGate** decides which machine runs an approved job. The program on that machine then
chooses the worker, and omniGate checks that choice. Today omniGate-code holds
only the ring rules, which check made-up examples and start nothing. The
[roadmap](https://github.com/opensoft/omniGate/blob/main/ROADMAP.md) asks next for a real
service that works with stand-ins around it. A **stand-in** is a small fake that uses the
same interface as the real part.

The rules that the service must follow are already written. Most are in two pull requests that
are not ratified yet:

- the [shared Foundry rules](https://github.com/opensoft/openXfactory/blob/020191d65ed85df27f743145e1496865f94b3b47/openspec/changes/define-foundry-orchestration/specs/foundry-orchestration/spec.md)
  in openXfactory, which callers, launchers and machine owners rely on, and the worker rules
  beside them
- the [Foundry's working rules](https://github.com/opensoft/openXfoundry-spec/blob/b75a0065f9076722bd3c675b148b67bd2b2efabc/openspec/changes/define-foundry-operations/specs/foundry-operations/spec.md)
  in openXfoundry-spec, which say how omniGate keeps those promises

The ratified ring rules and testing rules apply too. The [design](design.md#context) lists all
five texts.

This change states how the service meets those rules and changes none of them. In eight places
it differs from the three drafts. Seven follow from the owner's wish that the machine chooses the
worker. The eighth keeps one machine's lost records from stopping all others. The [design](design.md#9-let-the-machine-side-choose-the-worker) lists them. It decides
what only omniGate has to decide: which part of them the first service covers, how the
service is built and how it keeps its records.

## What Changes

- **Add a service to omniGate-code** that takes a job from request to recorded result. It
  admits the job, picks a machine, reserves capacity and issues one permit. The machine
  chooses a worker for the job. The service checks that choice, lets the machine redeem the
  permit and checks the result.
- **Start it in one mode only, the standalone test.** Every part around omniGate is a
  stand-in. The service refuses to start for a combination test or for real work, so this
  version cannot start real work.
- **Cover one kind of job first:** a fixed command with no agent, at the standard class.
  The service refuses every other kind before it reserves anything.
- **Keep every record in omniGate's own database,** and write each change before the answer
  goes out. A repeated request, a lost answer or a restart then cannot cause a second start.
- **Use provisional formats** for the request, the permit and the launcher contract. The
  shared ones are planned in openXfactory and do not exist yet. The provisional ones are
  taken from the drafts at the exact revisions above, and nothing outside omniGate may rely
  on them.
- **Let a factory change settings, never code.** The same tests pass with made-up settings
  for three different kinds of factory.

## Capabilities

### New Capabilities

- `omnigate-service`: what the first omniGate service does, what it refuses, how it keeps
  its records and how it is tested alone

### Modified Capabilities

None. The `ring-rules` capability stays as it is. The service uses the ring rules and does
not change them.

## Impact

- **omniGate-code** gets the service beside the ring rules, in the same package. It needs a
  database for its tests.
- **No release that a parent may select.** The
  [ratified testing rules](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/give-omnigate-its-own-triad/specs/factory-component-assembly/spec.md)
  require a service release to pass a minimum list of tests that openXfactory keeps. That
  list has no service cases yet. Until it has, this service is a development version. The
  first numbered release of the ring rules has to be cut before the service merges, or from
  the commit before it.
- **One exception to a ratified rule.** The owner allows omniGate's own stand-ins until
  openXfactory publishes the shared ones, for development versions only.
- **Eight differences from the three draft texts.** The drafts let omniGate choose the worker and
  allow one active copy of a worker. This version lets the machine choose among several
  copies. The drafts have to change in their own repositories before any real use.
- **Three draft texts must be ratified before any real use.** If their final text differs from the
  revisions above, the service follows the final text. The [design](design.md) says how.
- **The roadmap changes in one place.** It says that four more rules must be written before
  this stage. The [design](design.md#6-do-not-wait-for-the-four-open-rules) proposes to build
  without them and explains why that is safe.
- No machine is enrolled, no key is used and no real job runs. All settings and examples are
  made up.
