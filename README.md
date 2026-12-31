# omniGate-spec

The **spec leg** of the `omnigate` project: requirements, decisions and
acceptance criteria. The implementation lives in
[`opensoft/omniGate-code`](https://github.com/opensoft/omniGate-code).

**Clone the assembly root, not this repository.** This leg is mounted as a
submodule at `spec/` inside
[`opensoft/omniGate`](https://github.com/opensoft/omniGate), which
is what pins the commit of this repository that the project currently is:

```sh
git clone --recurse-submodules https://github.com/opensoft/omniGate.git
cd omniGate
make bootstrap
```

Working here directly is fine — it is an ordinary repository with an ordinary
branch. What advancing this leg does NOT do is advance the project: that is a
commit in the assembly root moving the gitlink, `contracts/spec-pin.yaml` and
any workflow `@<sha>` reference together.

Being the spec leg confers no authority over specifications. The split is
navigation; authority travels in grants, and a project that keeps spec and
code in one repository is reviewed identically.

Topic: `xf-project-omnigate`.

## Constitution

The [constitution](constitution.md) holds the principles that bind every feature of omniGate.
The owner ratifies it. This file is the shared copy of the one that Speckit reads from
`.specify/memory/constitution.md` in a working checkout.

## Ring rules

Read the [requirements](openspec/specs/ring-rules/spec.md) and the
[feature](specs/001-ring-rules/spec.md). The
[approved change](openspec/changes/archive/2026-12-30-publish-ring-rules/proposal.md) is archived.

## The service

Read the [requirements](openspec/specs/omnigate-service/spec.md) and the
[feature](specs/002-standalone-service/spec.md). The
[approved change](openspec/changes/archive/2026-12-30-add-standalone-service/proposal.md) is
archived. The service runs standalone tests only.

Still open:

- Follow the source rules when they are ratified, and adopt the shared formats and stand-ins when
  openXfactory publishes them. These are tasks 4.1 and 4.2 of the
  [change](openspec/changes/archive/2026-12-30-add-standalone-service/tasks.md).
- Complete [four tests](openspec/changes/archive/2026-12-30-add-standalone-service/review/code-review.md#four-tests-that-show-too-little)
  that show less than the ratified list of cases asks.
- Have someone other than the author read the
  [last corrections](openspec/changes/archive/2026-12-30-add-standalone-service/review/code-review.md#third-review-the-corrections-themselves)
  of the code.
