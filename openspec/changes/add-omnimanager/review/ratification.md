# Ratification of the first omniManager, for combination tests

Status: record
Kind: governance

Brett Heap ratified this change in the working session at 2026-12-31T19:18:16Z, by choosing this
option:

> Ratify, omniKeeper. I record it, name the Windows app omniKeeper and start. Downloads still need your yes

"I" is Claude, which wrote the option and this record. The question was: "Do you ratify the
omniManager draft at commit c3cc17bc?"

## Baseline

Commit
[`c3cc17bcb68d0f9648bb4cac46caf565553d7c3b`](https://github.com/opensoft/omniGate-spec/commit/c3cc17bcb68d0f9648bb4cac46caf565553d7c3b)
on [pull request 13](https://github.com/opensoft/omniGate-spec/pull/13), tree
`d02a9723347eb9e7a8f0eedd86a58356d423cd2b`.

| File | SHA-256 |
| --- | --- |
| `openspec/changes/add-omnimanager/.openspec.yaml` | `7f046f9f005728bb89133ddae2338bcb8517cdd259c5124c4e3e29dd9674c817` |
| `openspec/changes/add-omnimanager/design.md` | `68c839d535a16ee041a6249a2e8375e1d63bab08e157f325727edcee9e79a9d9` |
| `openspec/changes/add-omnimanager/proposal.md` | `c65cc0df3441a7d8647878090d7f4f8276ff61b1ad04e9fa1a2217c63e125078` |
| `openspec/changes/add-omnimanager/review/decisions.md` | `a3d35861e46c10c4b54876434bb252c8fcc13b4f7594c76d08141e3cc2736545` |
| `openspec/changes/add-omnimanager/review/independent-review.md` | `18f116656a39606976589acc6d481cd0c3d02e28ae5d0bd4b6ba4e6546409e5a` |
| `openspec/changes/add-omnimanager/review/linux-trial.md` | `209bb18684499f6c6d90e21be065c522bb637c754b3d8a37b59d4956be0b7564` |
| `openspec/changes/add-omnimanager/specs/omnigate-service/spec.md` | `bbfe178c7e0dacfb67ea746ed98b12da88f446e6b36c2afacd7a57b65f9c38ff` |
| `openspec/changes/add-omnimanager/specs/omnimanager/spec.md` | `954e8931ec72f5a49ac67d6c40193d0dc88ec882cd4ab79b5ad5716324e73a3e` |
| `openspec/changes/add-omnimanager/tasks.md` | `1f82816a66bf5579b7101aaa5adcb67dd99204772bbc72c2fefa285a0b5b1281` |

## What the decision covers

1. **This change,** with one exception in each of two ratified rules of the service: "One permit
   allows one start" and "Few things close an attempt".
2. **The constitution at version 1.1.0.** The question showed the new line: "The service is Python
   3.12 on Linux, and so is its test kit. The programs on a machine are Rust, except the helper that
   keeps Linux running under Windows. The helper is .NET 10."
3. **The departure from principle VII** for two more parts that run by hand: omniSupervisor's own
   tests and task 2.2. Answer 5 of the [decisions](decisions.md) already covers the combination test.
4. **The name omniKeeper** for the small program in Windows.

## What it does not cover

Merging a pull request, moving the recorded versions in omniGate, a download, a throwaway machine, any
machine of an organization, a numbered release or real work. Each needs its own yes.

## Known at the decision

- Strict OpenSpec validation passed on the baseline.
- The reviewer had found one fault in the last corrections. The author had fixed it, together with
  eight small wishes, and nobody else had read those last edits. The message with the question said so.
- Both Foundry drafts were still at the revisions that the [comparison](independent-review.md#comparison-with-the-latest-foundry-drafts)
  names.
- No code of the machine side existed.

## Changed after the decision, as the option says

- The name omniKeeper in place of "the helper", also in the line of the constitution.
- The constitution itself, the status of the proposal, and tasks 1.6 and 1.7.

No rule changed.
