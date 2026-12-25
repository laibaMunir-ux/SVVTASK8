# Clarifications

| Defect | Req | Clarification question | Resolved statement |
|---|---|---|---|
| D-01 | S2 | What is the limit? | Capacity is as stated in S3; remove S2. |
| D-02 | S2, S3 | Is S2 needed? | Delete S2. |
| D-03 | S3 | What happens to a deposit into a full chamber? | ASSUMPTION-3: it is rejected. |
| D-04 | S4, S5 | Does emergency release override ownership? | ASSUMPTION-4: yes, only by the authority during a declared emergency; ownership is unchanged. |
| D-05 | S5 | Who declares an emergency and how? | ASSUMPTION-5: the vault authority declares it. |
| D-06 | S6 | What temperature is safe? | At most -18°C outside maintenance. |
| D-07 | S6, S7 | Is S6 separate from S7? | Merge S6 into S7. |
| D-08 | S7, S8 | Is maintenance an exception? | ASSUMPTION-6: -18°C applies in normal mode; 0°C is the maximum in maintenance. |
| D-09 | S8 | How long, and are boxes moved? | ASSUMPTION-7: boxes stay; deposits and owner withdrawals are blocked. |
| D-10 | S9 | What germination rate is low? | ASSUMPTION-8: below 85 percent germination. |
| D-11 | S9 | Within what time? | ASSUMPTION-9: within 24 hours of the test result. |
| D-12 | S10 | Calendar or rolling year? 20% of which count? | ASSUMPTION-2: calendar year; base is boxes held plus boxes already withdrawn that year. |
| D-13 | S10 | Should there be a minimum of one box? | ASSUMPTION-10: round down until the vault authority confirms. |
| D-14 | S5, S10 | Does the quota apply in an emergency? | ASSUMPTION-11: no. |
| D-15 | S11 | What if inspection fails? | ASSUMPTION-12: only a passed box becomes eligible. |
| D-16 | S12 | Which fields, kept how long? | ASSUMPTION-13: record who, action, box and time; keep 10 years. |
| D-17 | S12 | Who needs the audit trail? | ASSUMPTION-14: the vault authority and depositors. |
| D-18 | S1, S4 | How does a depositor register or transfer boxes? | ASSUMPTION-15: registration is external; no transfers. |
