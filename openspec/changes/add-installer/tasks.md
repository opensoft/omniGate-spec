## 1. Decide

- [ ] 1.1 Brett Heap reviews this change and answers the [open questions](design.md#open-questions). Verify that a record under `review/` names the exact revision and each answer.
- [ ] 1.2 Have an independent reviewer compare every requirement here with the install rules at the recorded revision and with the constitution. Verify that a record under `review/` lists each finding and what was done.

## 2. Build

- [ ] 2.1 Hand off to the feature [008-installer](../../../specs/008-installer/spec.md). Verify that its tests cover every scenario here, and that it changes no file under `src/omnigate/service/` or `testkit/`.
- [ ] 2.2 Verify from a fresh public checkout, with no connection and no key, that a clean install, an upgrade and a rollback each pass, with the install folders of three made-up factories.
- [ ] 2.3 Verify that each deliberately broken installer fails the test that it names.

## 3. Land

- [ ] 3.1 Merge the omniGate-code and omniGate-spec pull requests. Verify that the checks passed on the merged commits.
- [ ] 3.2 Move both recorded versions in omniGate in one pull request. Verify that a fresh checkout passes.
- [ ] 3.3 Update the roadmap's state of stage 3 in omniGate.
- [ ] 3.4 Archive this change after 3.2 has merged.

## 4. Keep it current

- [ ] 4.1 When the install rules are ratified, compare their text with the recorded revision and change the installer to match. Verify this before any install that is not a test install.
- [ ] 4.2 When the public template exists, tell the owner of Opensoft's `omniGate-Install` that its own template can go, as the install rules plan. That change is made there.
- [ ] 4.3 When a version of the service keeps records outside a test, propose in a new change how an upgrade and a rollback treat them, and add backup and restore.
- [ ] 4.4 When codeXfactory's QA Framework can run them, run the three passes through it as the sandbox tests of this stage.
