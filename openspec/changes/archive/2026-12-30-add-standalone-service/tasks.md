## 1. Decide

- [x] 1.1 Brett Heap reviews this change and answers the [open questions](design.md#open-questions). Verify that a record under `review/` names the exact revision and each answer. See the [record](review/ratification.md).
- [x] 1.2 Have an independent reviewer compare every requirement here with the source rules. The [record](review/independent-review.md) lists each finding and what was done.
- [x] 1.3 Repeat that comparison on the corrected text and correct it again. The same [record](review/independent-review.md) lists the result.
- [x] 1.4 Have a second reviewer compare the text again after the choice of the worker moved to the machine, and correct it. The same [record](review/independent-review.md) lists each finding.

## 2. Build

- [x] 2.1 Hand off to the feature [002-standalone-service](../../../../specs/002-standalone-service/spec.md). Verify that its tests cover every scenario here and every scenario of the three ratified testing rules, with a stated reason for each one that this version cannot meet yet.
- [x] 2.2 Before the service merges, name the commit from which the first numbered release of the ring rules is cut. Verify that this commit cannot start as a service. See the [decision](review/ratification.md#later-decision-the-commit-for-the-first-ring-rules-release).

## 3. Land

- [x] 3.1 Merge the omniGate-code and omniGate-spec pull requests. Verify that both checks passed on the merged commits. Done on December 30, 2026 in [code 3](https://github.com/opensoft/omniGate-code/pull/3) and [spec 3](https://github.com/opensoft/omniGate-spec/pull/3). `service` and `standalone` passed on the merged commit of the code. omniGate-spec got its `openspec` check minutes later, in [spec 2](https://github.com/opensoft/omniGate-spec/pull/2), and it passed on `main` with this text. SonarCloud is red for the code, see the [record](review/code-review.md#code-scanner).
- [x] 3.2 Move both recorded versions in omniGate in one pull request. Verify that a fresh checkout passes. Done on December 30, 2026 in [omniGate 9](https://github.com/opensoft/omniGate/pull/9). A fresh checkout passes the three validators of the project, and the `ring-rules` check passes on GitHub.
- [x] 3.3 Change the roadmap as the owner decided in 1.1. Done on December 30, 2026 in [omniGate 7](https://github.com/opensoft/omniGate/pull/7).
- [x] 3.4 Offer the tests of this service to openXfactory as a first draft of the service cases on the minimum list. Offered on December 30, 2026 in [openXfactory 1427](https://github.com/opensoft/openXfactory/pull/1427), a draft. Its maintainers decide. Four of the 56 cases were incomplete at first, see the [record](review/code-review.md#four-tests-that-show-too-little).
- [x] 3.5 Archive this change after 3.2 has merged.

## 4. Keep it current

- [ ] 4.1 When a draft source rule is ratified, compare its text with the recorded revision and change the service to match. Verify this before any mode other than the standalone test is proposed.
- [ ] 4.2 When openXfactory publishes a shared format or the shared stand-ins, adopt them and remove the provisional ones in the same change.
