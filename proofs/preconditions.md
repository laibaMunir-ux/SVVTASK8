# Preconditions
The existence of the after state reduces to these conditions (given Inv).

- pre Deposit: d? in registered, b? not in dom owner, mode(c?) = normal, load(c?) < capacity(c?).
- pre WithdrawOK: b? in dom owner, owner(b?) = d?, status(b?) = stored, mode(location(b?)) = normal, 5(used+1) <= held+used.
- pre Withdraw (total): true.
- pre StartMaintenance: mode(c?) = normal.

## Witnesses
- Deposit: InitVaultState with registered = {d}, b1 new, c1.
- WithdrawOK: d owns 5 stored boxes of s in c1, used = 0, c1 normal. (Invariant holds: load 5, temp -18.)
- StartMaintenance: InitVaultState with c? = c1.

InitVaultState has registered empty; a registration operation is needed to reach the Deposit witness (ASSUMPTION-15).

## Coverage and gaps
Withdraw covers every state and input. Deposit is not total: unregistered depositor, existing box, chamber in maintenance, full chamber. StartMaintenance is not total: chamber already in maintenance.

## Removing the capacity check
Take c4 holding exactly 20,000 boxes in normal mode, a registered d and a new box b. Without the check Deposit is enabled and load'(c4) = 20,001 > 20,000, breaking the invariant. With the check, 20,000 < 20,000 is false, so it is refused. The check stays in psvs.tex.

## InitVaultState argument
All box mappings are empty, so domain and ownership rules hold and every load is 0. Every chamber is normal at -18°C, capacity equals maxCap, and inspected is empty.
