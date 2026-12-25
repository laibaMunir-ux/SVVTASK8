# Worked trace
Start S0: d is registered and already has boxes b1, b2, b3 of species s in c1. used(d,s) = 0.

| Step | Operation | Stored boxes (chamber) | used(d,s) | c2 mode |
|---|---|---|---|---|
| 0 | S0 | b1,b2,b3 (c1) | 0 | normal |
| 1 | Deposit b4 into c1 | b1,b2,b3,b4 (c1) | 0 | normal |
| 2 | Deposit b5 into c1 | b1 to b5 (c1) | 0 | normal |
| 3 | StartMaintenance c2 | b1 to b5 (c1) | 0 | maintenance |
| 4 | Withdraw b4 | b1,b2,b3,b5 (c1); b4 withdrawn | 1 | maintenance |

Step 4 is allowed because 5 x (0 + 1) = 5 <= 5 held + 0 used.
A second withdrawal would give 5 x 2 = 10 > 4 + 1 = 5, so QuotaExceeded.
