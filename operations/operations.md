# Operations
Formal schemas are in models/psvs.tex.

| Operation | Inputs | Outputs | Precondition | Postcondition | Frame |
|---|---|---|---|---|---|
| Deposit | d?, b?, s?, c? | none | registered, new box, normal mode, not full | owner', species', status', location' gain b? | registration, temp, mode, used unchanged |
| WithdrawOK | d?, b? | report! | owner, stored, normal mode, within quota | status' withdrawn, location' drops b?, used' +1 | owner unchanged |
| Redeposit | d?, b?, c? | none | inspected, owner, normal mode, not full | status' stored, location' gains b? | owner, used unchanged |
| StartMaintenance | c? | none | mode normal | mode' maintenance | boxes and temperatures unchanged |
| QueryChamberLoad | c? | load! | none | load! = boxes in c? | whole state unchanged |
