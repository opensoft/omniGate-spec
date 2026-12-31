# Decisions on this change

Brett Heap answered all five [questions](../design.md#answered-questions) on December 30, 2026 and
took the suggested answer to each. The [independent review](independent-review.md) raised the fifth
one.

| # | Question | Answer |
| --- | --- | --- |
| 1 | Where does the code live? | In omniGate-code |
| 2 | May the combination test run while the Foundry rules are still drafts? | Yes, with provisional formats and made-up jobs only. Real work still waits for them |
| 3 | May the test use a sandbox that no escape test has checked? | Yes, only on a throwaway machine, with a harmless command and made-up input |
| 4 | What if Linux does not run inside a throwaway machine? | Stop and ask the owner. No real machine is used without a new yes |
| 5 | May this test run by hand, before codeXfactory's QA Framework can run it? | Yes, for this version. It moves there when the framework can run omniGate's tests |

Answer 5 is the owner's word that the constitution asks for when a change departs from it. It covers
principle VII, and only for the combination test of this version. The third review found two more
parts that run by hand. The [design](../design.md#11-name-every-difference-from-the-drafts) names
them, and the owner agrees to them only by ratifying the change.

**These answers do not ratify the change.** They allow no code, no machine and no pull request yet. A
ratification names the exact revision and comes after the independent review.
