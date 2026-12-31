# Feature 008: the installer

Status: draft. It waits for the owner to ratify the change below. Nothing is built before that.

Implements the change [add-installer](../../openspec/changes/add-installer/proposal.md).
It is stage 3 of the [roadmap](https://github.com/opensoft/omniGate/blob/main/ROADMAP.md):
"A client can install omniGate from a release".

## What a user gets

- **A client** can install the exact omniGate release that it recorded, upgrade it and return
  to the version before. Its own settings are never overwritten.
- **A person outside Opensoft** can make an install folder from the public template and try
  all three steps from a fresh checkout.
- **A reviewer** can see in the record of each run what was checked and what changed.

## Done when

1. A clean install into an empty folder ends with the expected version in use and one record.
2. An upgrade shows its plan first and changes nothing without approval of that plan.
3. During an upgrade the old version stays in use until the new one has passed its check. A failed or interrupted upgrade leaves a complete version in use.
4. A rollback brings back the version and settings from before, with no download.
5. A release that does not match the recorded digest is refused, and nothing changes.
6. A development build is refused outside a test install.
7. A missing or unknown setting, and a limit above a shared rule, are each refused and named.
8. Anything that looks like a key in an install folder is refused, and its value is not repeated.
9. The installer starts no service, touches no database and uses no key.
10. The same tests pass with made-up install folders for three different kinds of factory.
11. Every scenario of the change has a test that can fail, and each deliberately broken installer fails the test that it names.
12. The tests pass on GitHub with no key and no connection outside the test environment.
13. No file under `src/omnigate/service/` or `testkit/` has changed.

## Where it goes

The installer is new code in omniGate-code, in `src/omnigate/install/`, with its tests in
`tests/install/` and its guide in `docs/install.md`. Its command is `omnigate-install`.
`pyproject.toml` and the workflow get additions only.

## Not included

A standing service, a database, backup and restore, enrolling a machine, the program on each
machine, a container image, Windows, the check for real details in public repositories, an
install from Opensoft's private repository, and cutting a release. Each is a later step.

## Open

The plan and the tasks of this feature are written after the owner has answered the
[open questions](../../openspec/changes/add-installer/design.md#open-questions) of the change.
