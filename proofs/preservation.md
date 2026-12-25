# Preservation proof sketches
Assume Inv before each operation.

## Deposit
- Domains: owner, species and status all gain b?, which was new, so they stay functions with equal domains.
- Owners: d? is registered, so ran owner' stays within registered.
- Location: b? is stored and gains a location, so dom location' matches the non-withdrawn boxes.
- Capacity: load(c?) < capacity before, so load(c?)+1 <= capacity. Other chambers are unchanged.
- temp, mode, capacity are unchanged. inspected is unchanged and b? is not in it.
Therefore Inv'.

## WithdrawOK
- owner and species are unchanged; status is overridden only for b?.
- b? becomes withdrawn and leaves location, so the domain invariant holds.
- Loads only decrease. temp, mode, capacity are unchanged.
- inspected held only withdrawn boxes; b? was stored, so it is not in it.
Therefore Inv'. Error cases are Xi schemas, so they preserve Inv trivially.

## StartMaintenance
Only mode(c?) changes. Before, temp(c?) <= -18 <= 0, so the maintenance limit holds. The normal-mode rule no longer applies to c?. Everything else is unchanged. Therefore Inv'.
