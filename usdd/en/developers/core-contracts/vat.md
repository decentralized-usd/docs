# Vat

### **Purpose**

The core accounting contract of the protocol, VAT tracks system-wide balances, including user Vaults, collateral types, and debt. It ensures that all collateral and debt are properly accounted for and enforces system solvency.

### Key Responsibilities

* Tracks collateral and debt balances for all users and collateral types.
* Ensures Vault operations (e.g., minting and repaying USDD) adhere to protocol parameters.
* Integrates with other contracts to trigger auctions or manage liquidations.

### Key Methods

* `slip(ilk, usr, wad)`\
  Adjusts the balance of a specific collateral type (`ilk`) for a user (`usr`).
  * Example Use: Adding or removing collateral from a user's Vault.
* `frob(ilk, u, v, w, dink, dart)`\
  Adjusts collateral (`dink`) and debt (`dart`) for a Vault.
  * Example Use: Minting new USDD or repaying debt.
* `grab(ilk, u, v, w, dink, dart)`\
  Executes adjustments on collateral and debt during liquidation.
* `fold(ilk, u, rate)`\
  Adds the signed change `rate` to the debt multiplier for `ilk`. This adjusts the debt of all Vaults of that type, total system debt, and the internal USDD balance of `u`. [`Jug.drip`](jug.md) calls `Vat.fold` with the Vow as `u` to accrue stability fees.
* `file(what, data)` / `file(ilk, what, data)`\
  On the [TRON, Ethereum, and BNB Chain mainnets](../deployment-addresses.md), authorized callers can set only the following case-sensitive parameters.
  * `file("Line", data)` sets the global debt ceiling in `rad`.
  * `file(ilk, "line", data)` sets the debt ceiling for one collateral type in `rad`.
  * `file(ilk, "dust", data)` sets the minimum nonzero debt per Vault of that type in `rad`.
  * `file(ilk, "spot", data)` sets the safety-adjusted collateral price in `ray`.

`Vat.file` rejects `base`, `duty`, and `mat`. [`Jug.file`](jug.md) sets the stability fee parameters `base` and `duty`. [`Spot.file`](spot.md) sets the liquidation ratio `mat`, which `Spot.poke` uses to calculate the `spot` value it writes to Vat.
