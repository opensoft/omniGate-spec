## 1. Decide

- [x] 1.1 Brett Heap reviews and ratifies this change. Verify that a record under `review/` names the exact revision. See the [record](review/ratification.md).

## 2. Build

- [x] 2.1 Hand off to the feature [001-ring-rules](../../../../specs/001-ring-rules/spec.md). Verify that its tasks cover every scenario. One part waits for the first release: the list of changes that must name a removed name.

## 3. Land

- [x] 3.1 Merge the omniGate-code and omniGate-spec pull requests. Verify that both checks passed on the merged commits. Done on December 30, 2026 (UTC) in [code 1](https://github.com/opensoft/omniGate-code/pull/1) and [spec 1](https://github.com/opensoft/omniGate-spec/pull/1). A correction followed in [code 2](https://github.com/opensoft/omniGate-code/pull/2) and [spec 5](https://github.com/opensoft/omniGate-spec/pull/5).
- [x] 3.2 Move both recorded versions in omniGate in one pull request. Add the ring rule check to its workflow. Verify that a fresh checkout passes. Done on December 30, 2026: [omniGate 3](https://github.com/opensoft/omniGate/pull/3) moved both versions, [omniGate 4](https://github.com/opensoft/omniGate/pull/4) added the check as its own workflow, and [omniGate 8](https://github.com/opensoft/omniGate/pull/8) took over the correction.
- [x] 3.3 Archive this change after 3.2 has merged.
