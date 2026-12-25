# Entities and operations

| Entity | Attributes | Relationships |
|---|---|---|
| Depositor | id, name, type, registered | owns many boxes |
| Box | id, status, inspected | one owner, one species, at most one chamber |
| Chamber | id, capacity, temperature, mode | holds many boxes |
| Species | id, name, viability threshold | has many boxes |

| Operation | Meaning |
|---|---|
| Deposit | register a new box in a chamber |
| Withdraw | owner takes a box out |
| Redeposit | return an inspected box |
| MoveBox | move a box between chambers |
| DeclareEmergency | authority opens the emergency override |
