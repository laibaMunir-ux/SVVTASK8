# Reflection: what formalisation exposed (draft)
Informal inspection found the obvious problems: vague words and the S4/S5 and S7/S8 conflicts. Writing the Z model forced further decisions.

- The quota needed a base count and a memory of earlier withdrawals. "20% of its boxes" supplied neither, which led to the used component.
- Integer arithmetic showed that small holdings can never be withdrawn from.
- Every operation had to say what happens to location. A withdrawn box keeps an owner but has no chamber, which refines the invariant "every box has one chamber".
- Totality showed that several refusals had no defined response and needed a priority order.
- Frame conditions showed gaps with no requirement at all: ending maintenance, ending an emergency and resetting the yearly counter.

Some issues remain outside the model, including viability and auditing. A type-check confirms that the specification is well typed, not that it is correct.
