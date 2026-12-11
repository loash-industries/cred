# cred

CRED is the neutral currency for EVE Frontier. This repository holds the Sui Move
package that defines it.

## Packages

| Package | Path | Description |
| --- | --- | --- |
| `token` | [`packages/token/`](packages/token/) | The `CRED` coin (`token::cred`): a fixed-supply, burn-only currency with 6 decimals. It is not a governance token and confers no voting or staking rights. |

The package moved here from
[`trinary-exchange`](https://github.com/loash-industries/trinary-exchange), which
uses CRED to price pool-creation fees and to burn fee revenue. Its git history came
with it.

## Using CRED From Another Package

Depend on the package by git, pinned to a commit:

```toml
[dependencies]
token = { git = "https://github.com/loash-industries/cred.git", subdir = "packages/token", rev = "<commit>" }
```

The published addresses for each environment live in
[`packages/token/Published.toml`](packages/token/Published.toml), so a dependent
package links against the existing on-chain CRED and never republishes it.

## Deployments

| Environment | Package |
| --- | --- |
| `testnet_stillness`, `testnet_wip` | `0xfbcbd9155669e157ce3999e073930b4c4b67255c3cf88d0d80c76342a31e6710` |
| `testnet_utopia` | `0xe4cb182f957824bee442b63be2299e899c27fbf10c7efcaabe36618e9d00120f` |

All deployments are on Sui testnet.

## Build

```bash
cd packages/token
sui move build -e testnet_stillness
```

## Trust Model

See [`CAPABILITIES.md`](CAPABILITIES.md) for who holds the treasury cap and what
the publisher can and cannot do.

## License

Apache-2.0, see [LICENSE](LICENSE).
