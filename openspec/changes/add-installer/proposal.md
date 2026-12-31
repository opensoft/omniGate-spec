# Add the installer: clean install, upgrade and rollback

Status: draft. Not ratified. This installs nothing and cuts no release.

## Why

Every client installs omniGate for itself. Today a client can only clone omniGate-code and
follow its README by hand. Nothing checks which version it got, nothing checks its settings
before they are used, and nothing brings back the version it had before.

The [roadmap](https://github.com/opensoft/omniGate/blob/main/ROADMAP.md) asks for this next, as
stage 3: "A client can install omniGate from a release", finished when "a clean install, an
upgrade and a rollback each pass".

Where the parts belong is written in openXfactory, in
[pull request 1417](https://github.com/opensoft/openXfactory/pull/1417). The installer and its
templates are part of omniGate-code. Each client keeps its own values in a private
`omniGate-Install` repository, and its keys in its own key store. That pull request is a draft
and not ratified. This change follows it at one recorded revision and changes none of it.

This change says what the installer does. A **client** is a company that runs its own omniGate,
and Opensoft is one of them.

## What Changes

- **Add an installer to omniGate-code,** beside the service and the ring rules. It is released
  with them, so every release has an installer that fits it.
- **Say what a release contains:** the package, the locked list of what it depends on, and a
  release record that names the version, the commit and the digest of every file.
- **Clean install.** The installer checks the release against the digest that the client
  recorded, checks the client's settings, puts the version in place and runs its check.
- **Upgrade.** The installer first shows what would change. The version in use stays in use
  until the new one has passed its check. A client's setting is never overwritten.
- **Rollback.** The installer returns to the version and settings that were in use before. It
  needs no download for this.
- **Take a client's values from its own install folder,** at one exact commit of its private
  repository. The installer holds no value of its own and reads no key.
- **Refuse what is not safe or not known:** a release that does not match its digest, a
  development build outside a test install, a missing or unknown setting, a setting that
  allows more than a shared rule, anything that looks like a key, and a platform or a kind of
  install that this version does not offer.
- **Start no real work.** The service of this stage still offers standalone tests only. The
  installer therefore starts no standing service and touches no database.

## Capabilities

### New Capabilities

- `omnigate-install`: what a release contains, how a client installs, upgrades and returns to
  an earlier version, where its values come from, and what the installer refuses

### Modified Capabilities

None. The `omnigate-service` and `ring-rules` capabilities stay as they are. The installer
uses the service's own check of its settings and does not change it.

## Impact

- **omniGate-code** gets new files only: the installer, its templates, its tests and its
  guides. The code under `src/omnigate/service/` and the test kit under `testkit/` do not
  change. Two shared files get additions: `pyproject.toml` lists the new package and its
  command, and the workflow runs the new tests.
- **No release is cut by this change.** A release with the service cannot have a number yet.
  The constitution allows none while the service relies on provisional formats and on
  omniGate's own stand-ins. The tests therefore install **development builds** that they make
  themselves from the checkout. The [design](design.md#2-two-kinds-of-release) explains this.
- **One draft rule must be ratified before any real install.** If the final text of pull
  request 1417 differs from the recorded revision, the installer follows the final text.
- **Opensoft's private `omniGate-Install`** keeps its own template for now. It goes away when
  the public one exists, as pull request 1417 plans. That is a change in that repository, and
  not part of this one.
- **The owner has open questions to answer** before this is built. The
  [design](design.md#open-questions) lists them, each with a proposed answer.
- No machine is enrolled, no key is used and no real job runs. All settings and examples in
  the public repositories are made up.
