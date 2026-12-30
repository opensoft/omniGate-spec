## 1. Decide

- [ ] 1.1 Brett Heap reviews this change and answers the [open questions](design.md#open-questions). Verify that a record under `review/` names the exact revision and each answer.
- [ ] 1.2 Compare every requirement here with the two drafts at the recorded revisions. Verify that none allows what a draft refuses.

## 2. Build

- [ ] 2.1 Hand off to the feature [002-standalone-service](../../../specs/002-standalone-service/spec.md). Verify that its tasks cover every scenario here and every scenario of the three ratified testing rules, with a stated reason for each one that this version cannot meet yet.

## 3. Land

- [ ] 3.1 Merge the omniGate-code and omniGate-spec pull requests. Verify that both checks passed on the merged commits.
- [ ] 3.2 Move both recorded versions in omniGate in one pull request. Verify that a fresh checkout passes.
- [ ] 3.3 Change the roadmap as the owner decided in 1.1.
- [ ] 3.4 Offer the tests of this service to openXfactory as a first draft of the service cases on the minimum list.
- [ ] 3.5 Archive this change after 3.2 has merged.
