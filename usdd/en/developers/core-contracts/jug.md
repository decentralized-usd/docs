# Jug

### **Purpose**

Calculates and accrues stability fees on minted USDD. These fees ensure protocol sustainability and discourage excessive borrowing.

### Key Responsibilities

* Accumulates stability fees for each collateral type.
* Adjusts debt levels to reflect accrued interest.

### Key Methods

* `drip(ilk)`\
  Accrues stability fees since the last accrual timestamp (`rho`) for the collateral type. It passes the change in the debt multiplier to [`Vat.fold`](vat.md), which updates the multiplier, system debt, and the Vow’s internal USDD balance. Jug then updates `rho`.
* `file(what, data)` / `file(ilk, what, data)`\
  Authorized callers configure Jug with the following parameters.
  * `file("base", data)` sets the global per-second stability fee contribution.
  * `file(ilk, "duty", data)` sets the per-second contribution for one collateral type. Its `rho` must equal the current block timestamp when `duty` changes.
  * `file("vow", vowAddress)` sets the Vow address that `drip` passes to `Vat.fold`.

Jug stores `base` and `duty` in ray units (`10^27` scaling). The effective per-second compounding factor is `(base + duty) / 10^27`. Do not pass an annualized percentage as `duty`.
