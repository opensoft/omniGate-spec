# Feature 001: ring rules in omniGate-code

Status: ratified with the change below

Implements the change [publish-ring-rules](../../openspec/changes/archive/2026-12-30-publish-ring-rules/proposal.md),
which covers steps 2.2 and 2.3 of the
[parent plan](https://github.com/opensoft/openXfactory/pull/1414).

## What a user gets

- **Another component** can use the ring rules through `omnigate.ring_rules` alone.
- **A developer** can test the ring rules without any other Foundry repository.
- **A reviewer** can see where each copied file came from and that it is unchanged.

## Done when

1. All ring rule files are identical to those in openXfoundry-code at `231c688906e394b4ab96cb36442d4166335eb6f4`.
2. The installed package gives zero differences between both readers for 40 families, 90 variants and 144 steps.
3. The old and the new copy give the same results, also for altered inputs.
4. The tests pass without a network connection.
5. Editing a copied file, or importing another Foundry component, makes a test fail.

## Not included

The numbered release, the minimum list of tests, the broken version and the move of the
parents are later steps. The omniGate service is a separate feature.
