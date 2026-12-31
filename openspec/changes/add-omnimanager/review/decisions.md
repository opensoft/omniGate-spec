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

## The programs on a machine

On December 31, 2026 Brett Heap compared Python, .NET and Rust and then chose this split. It
replaces the earlier text, in which all three programs were .NET 10 and omniSupervisor was called
the slot tool.

| Question | Choice |
| --- | --- |
| Which programs run on a machine? | A small helper for Windows, omniManager and omniSupervisor |
| What is the helper called? | omniKeeper. The owner chose the name while ratifying the change |
| In which language? | The helper in .NET 10, the other two in Rust. The service stays in Python |
| Where does omniManager run? | In Windows, outside Linux |
| Where does omniSupervisor run? | Directly in Linux as a system service, and not in a container |
| What does omniSupervisor do? | It starts, limits, watches, stops and cleans up each job. It decides nothing about permits |
| What about jobs that need Windows? | Later. The same program, built for Windows, in a virtual machine with Windows |

## What this record does not do

These answers did not ratify the change. The [ratification](ratification.md) came after them.
