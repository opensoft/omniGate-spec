# Publish the ring rules from omniGate

Status: ratified
Ratified: 2026-12-30 by Brett Heap at `62faeef1`. See the [record](review/ratification.md).

## Why

**omniGate** decides which worker and machine run an approved job. The **ring rules** are the
part that decides whether a machine in a shared group may take a job. They work offline
today, but their code is in openXfoundry-code. The
[plan for omniGate's own repositories](https://github.com/opensoft/openXfactory/pull/1414)
moves them here.

## What Changes

- **Copy the ring rules and their tests** into omniGate-code, unchanged. Record the source and
  digest of each file.
- **Publish one interface**, the module `omnigate.ring_rules`. Other components use only that.
- **Test them alone**, with no other Foundry repository and no network connection.

The old copy stays in openXfoundry-code until openXfoundry, openXmuscle and openXfactory have
moved to the new one. The rule for what the ring rules decide,
[`managed-attempts`](https://github.com/opensoft/openXfoundry-spec/tree/main/openspec/changes/extract-managed-attempts),
also stays in openXfoundry-spec until then. This change does not repeat it.

## Capabilities

### New Capabilities

- `ring-rules`: the interface that omniGate publishes for the ring rules, and what a copy must keep

### Modified Capabilities

None.

## Impact

- **omniGate-code** gets its first code.
- **Nothing else changes yet.** No other repository uses this copy. Each one moves in its own
  reviewed change.
- No service, permission, key or real job is involved. All examples are made up.
