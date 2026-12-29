# Design

## Context

The ring rules have two readers, one in Python and one in JavaScript. Both must give the same
decisions for 40 families, 90 variants and 144 steps of made-up examples. openXmuscle and
openXfactory check that the code comes from openXfoundry's folder, so it cannot simply be
moved in one step.

## Decisions

### 1. Copy first, remove later

omniGate-code gets an unchanged copy. The old copy is removed only when nothing selected uses
it. Until then, a difference between the two would be a mistake, so the tests compare each
copied file with the digest of its source.

### 2. Keep the ring rules in their own folder

The code goes to `omnigate.rings`. The omniGate service can later be built beside it. The
modules import each other by relative names, so they needed no edits.

### 3. Publish one module

`omnigate.ring_rules` has the names that openXmuscle uses today: `collect`, `run`, `compare`,
`independent` and `Difference`. openXmuscle can therefore pass the new module where it passes
the old reader now. `evaluate`, `replay` and `Invalid` cover openXfactory's checks and the
command line.

The module carries an interface version, starting at 1. It goes up only when an existing user
has to change something.

### 4. Leave the command name `omnigate` free

The command is `omnigate-rings`, because the service will need the shorter name.

## Risks / Trade-offs

| Risk | How it is limited |
| --- | --- |
| The two copies drift apart | The tests compare each file with its recorded digest. |
| A component imports an inner module | Each component checks its own imports before it moves here. |
| The numbered release and the minimum list are missing | They are separate steps in the [parent plan](https://github.com/opensoft/openXfactory/pull/1414). No repository may select this copy before them. |
