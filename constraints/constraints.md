# Constraints and exceptions
| Constraint | Placed in |
|---|---|
| S3 capacity | VaultState invariant, Deposit and Redeposit preconditions |
| S10 quota, calendar year | WithdrawOK, QuotaExceeded, used |
| S5 override | DeclareEmergency, EmergencyRelease |
| S11 redeposit | Inspect, Redeposit |

## Exclusivity and priority
The guards are nested, giving the priority UnknownBox, NotOwner, BoxNotStored, ChamberInMaintenance, QuotaExceeded. Each case assumes all earlier checks passed, so no two apply at once, and WithdrawOK covers the remainder. Withdraw is therefore total.

A non-owner calling Withdraw during an emergency gets notOwner. Release to another party goes only through EmergencyRelease.

## Coverage matrix
| Condition | Unknown | NotOwner | NotStored | Maint. | Quota | OK |
|---|---|---|---|---|---|---|
| Box known | N | Y | Y | Y | Y | Y |
| Caller is owner | - | N | Y | Y | Y | Y |
| Box stored | - | - | N | Y | Y | Y |
| Chamber normal | - | - | - | N | Y | Y |
| Within quota | - | - | - | - | N | Y |
