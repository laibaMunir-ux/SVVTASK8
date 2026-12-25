# PSVS-REQ-v2.0

| ID | Source | Requirement | Class |
|---|---|---|---|
| R1 | S1 | The system shall accept a box only from a registered depositor. | Operation |
| R2 | S2, S3 | Chambers 1 to 3 shall each hold at most 50,000 boxes. | State invariant |
| R3 | S3 | Chamber 4 shall hold at most 20,000 boxes. | State invariant |
| R4 | S4 | Each box shall have exactly one owner. | State invariant |
| R5 | S4 | The system shall let only the owner withdraw a box outside emergency release. | Operation |
| R6 | S5 | During a declared emergency, the authority shall be able to release any stored box. | Operation |
| R7 | S6, S7 | A chamber in normal mode shall be at -18°C or colder. | State invariant |
| R8 | S8 | A chamber in maintenance mode shall be at 0°C or colder. | State invariant |
| R9 | S9 | The system shall flag a sample below 85% germination within 24 hours of its test result. | Non-functional |
| R10 | S10 | The system shall reject a withdrawal that exceeds 20% of the depositor's boxes of that species in a calendar year. | Operation |
| R11 | S11 | The system shall accept a redeposit only for a box that passed re-inspection. | Operation |
| R12 | S12 | The system shall record actor, action, box and time for every state-changing action. | Non-functional |
| R13 | S12 | The system shall keep each audit record for 10 years. | Non-functional |

S6 was non-functional as written; merged with S7 it becomes a state invariant.

## Quantifying the non-functional requirements
- S6: temperature reading per chamber every minute; pass if no reading breaks the mode limit.
- S9: time from test result to flag; pass if every case is 24 hours or less.
- S12: percentage of actions with a complete record (target 100%) and retention in years (10).

Assumptions are numbered in abstractions/clarifications.md. ASSUMPTION-1: there are exactly four chambers.
