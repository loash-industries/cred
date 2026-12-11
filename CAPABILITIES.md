# CRED Capabilities

This document describes the capability objects behind CRED and what the publisher
can and cannot do with them. It was split out of the trinary-exchange trust model
when the package moved here.

| Capability | Module | Held by | Purpose |
| --- | --- | --- | --- |
| `TreasuryCap<CRED>` | `token::cred` (wrapped in `ProtectedTreasury`) | Nobody; locked in a shared object | CRED supply control (burn only) |
| `UpgradeCap` (implicit) | Sui framework | The publisher | Upgrade the `token` package |

## The Treasury Cap Is Locked Away

The behavior is defined in [`cred.move`](packages/token/sources/cred.move). The key
design decision is that nobody holds the treasury cap, the publisher included.

At `init`, the module:

1. Creates the CRED currency (6 decimals) and freezes the coin metadata, so the
   name, symbol, and icon can never change.
2. Mints the entire fixed supply, 10,000,000,000,000,000 base units (10 billion
   CRED), to the publisher in a single mint.
3. Locks the `TreasuryCap<CRED>` inside a shared `ProtectedTreasury` object as a
   dynamic object field keyed by the module-private `TreasuryCapKey`.

Because the key type is private to the module, the cap can only be reached through
the module's own two public functions:

| Function | Who can call | Effect |
| --- | --- | --- |
| `burn(&mut ProtectedTreasury, Coin<CRED>)` | Anyone, with CRED they own | Destroys the coins for good, reducing total supply. |
| `total_supply(&ProtectedTreasury)` | Anyone | Read-only supply query. |

There is no public mint path: `coin::mint` is called exactly once, inside the
private `create_coin`. As a result:

- The publisher cannot inflate CRED. It is a fixed-supply, deflationary token by
  construction.
- The publisher's CRED position is whatever remains of the initial mint, an
  ordinary token holding rather than a capability.
- Trinary Exchange's `triex::pool::burn_cred` and `triex::multicoin_pool::burn_cred`
  route pool-held CRED into `burn`, which is how exchange fee revenue is burned.

## The Upgrade Cap Bounds Every Guarantee

Every published Sui package has an `UpgradeCap`, issued to its publisher. Sui's
compatibility rules allow an upgrade to add public functions, so an upgrade to
`token` could add one that borrows the locked `TreasuryCap` and mints. The "no
mint" guarantee is therefore "no mint unless the package is upgraded." Making the
fixed supply trustless means burning the `token` package's `UpgradeCap` or moving
it to an immutable address.

The CRED `CoinMetadata` was frozen at init and is an immutable object, so no
upgrade can change it.
