# Ratification of the published ring rules

Status: record
Kind: governance

Brett Heap ratified this change in the working session, shortly before 2026-12-30T00:44:49Z,
by choosing this option:

> Approve and merge. I record your approval of the spec, then merge the fix, the code and the spec in order

"I" is Claude, which wrote the option and this record.

## Baseline

Commit [`62faeef1ef39dabc186a655913ac5625d6d33cd3`](https://github.com/opensoft/omniGate-spec/commit/62faeef1ef39dabc186a655913ac5625d6d33cd3)
on [pull request 1](https://github.com/opensoft/omniGate-spec/pull/1), tree `92c35c1de787d63c6b3df35f304337d5b1fab7bc`.

| File | SHA-256 |
| --- | --- |
| `openspec/changes/publish-ring-rules/.openspec.yaml` | `5790a7674568dad7271a915ac0da7e47d46a76be9d0abced36d4b8378e9e81b7` |
| `openspec/changes/publish-ring-rules/design.md` | `9272ffd6655706fa460d59be24780fb464f7cc494cd4fc778334a5e499c11fa5` |
| `openspec/changes/publish-ring-rules/proposal.md` | `35ea7dd665c71a2dbbb27d2bc17f089f8e60b4a11cb0f9cf7e96c18c28ecd160` |
| `openspec/changes/publish-ring-rules/specs/ring-rules/spec.md` | `9c9d4c7f03a8a4c942e4b366635a39a3fb8e60fd58eace804725d73dbc933d48` |
| `openspec/changes/publish-ring-rules/tasks.md` | `f53d350a24f853bcb8365b4a911eb9410d191343561329910754a1e46fde5611` |
| `specs/001-ring-rules/plan.md` | `d1f338ff3c18a008079ccab6a3d3500ffd9af52bd9c28467a48ff09b3e9e7c59` |
| `specs/001-ring-rules/spec.md` | `8d098037c1d51ce327e62cd9114ed654a2fca7c5d22dcbae4c97f78a7712e8f7` |
| `specs/001-ring-rules/tasks.md` | `a146c65933154e4bed2710d00d75cf7890bc09ed87c4c1d96b2d7fb2c19836c7` |

The matching code is
[`9ef3e01f`](https://github.com/opensoft/omniGate-code/commit/9ef3e01f67687bba9aa90236a9660f86a95f3e52)
in omniGate-code. Its source is
[`7a278cf3`](https://github.com/opensoft/openXfoundry-code/commit/7a278cf3552b588c64d8ed2d4e0b3e1d2c24fd68)
in openXfoundry-code.

## Known at the decision

- Strict OpenSpec validation passed on the baseline, and Codex reported no major issues for it.
- All 80 tests of the code passed, with and without a network connection.
- The last automatic review of the code was still running.

## Found right after the decision

That review ended with one remark. The JavaScript reader stops without an answer on some
requests that the Python reader refuses, such as joining a ring that does not exist. The older
code does the same, and neither reader allows such a request. It did not hold up the merge. It
needs its own correction, in both copies.

## Scope

The decision covers this change and the merge of the three pull requests, in the order above.
It does not cover moving the recorded versions in omniGate or openXfoundry, a numbered release,
selecting this copy in another repository, or the omniGate service.
