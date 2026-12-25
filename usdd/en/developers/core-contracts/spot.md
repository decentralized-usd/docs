# Spot

### **Purpose**

Spot (the `Spotter` contract) supplies the safety-adjusted collateral prices that [Vat](vat.md) uses to check Vault safety.

### Key Responsibilities

* Stores the price feed and liquidation ratio for each collateral type.
* Calculates and writes the safety-adjusted price to Vat.

### Key Methods

* `poke(ilk)`\
  Reads the price feed for `ilk` and adjusts the price using `par` and `mat`. If the feed reports an invalid price, `poke` uses zero. It writes the result to Vat by calling [`Vat.file(ilk, "spot", spot)`](vat.md).
* `file(what, data)` / `file(ilk, what, data)`\
  Authorized callers configure Spot with the following parameters.
  * `file("par", data)` sets the global reference value of one USDD.
  * `file(ilk, "mat", data)` sets the liquidation ratio for one collateral type.
  * `file(ilk, "pip", feedAddress)` sets the price feed address for that collateral type.

Spot stores `par` and `mat` in ray units (`10^27` scaling). For example, a 150% liquidation ratio corresponds to a `mat` of `1.5 × 10^27`. Changing `mat` leaves Vat’s stored price unchanged until `Spot.poke(ilk)` updates it.
