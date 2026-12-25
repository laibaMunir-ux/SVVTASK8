# Verification summary
- System: Polar Seed Vault; vault is custodian, depositors own boxes.
- Inspection: 18 defects in S1-S12, 6 of them across requirements.
- Key resolutions: emergency release is a separate authority operation; temperature limit depends on mode; quota uses calendar year.
- Model: VaultState with invariants; Deposit, WithdrawOK, Inspect, Redeposit, StartMaintenance, QueryChamberLoad, DeclareEmergency, EmergencyRelease.
- Total Withdraw with five error cases in priority order.
- Evidence: fuzz type-check passed; hand proof sketches for Deposit, WithdrawOK, StartMaintenance.
- Limits: proofs are informal; S9 and S12 are not modelled.
