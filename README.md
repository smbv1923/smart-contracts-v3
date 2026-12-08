## Ostium's Smart Contracts V3

The V3 protocol contracts and the tooling that deploys and upgrades them.

## Documentation

- [CONTEXT.md](CONTEXT.md): the glossary. Every term the contracts, tests and scripts use: deployments, roles, margin, pricing, positions, accruals, LP equity, sessions, halts and commission.

The contracts themselves are documented in NatSpec, mostly on the interfaces in `src/interfaces`.

## Contracts

| Contract | What it does |
| --- | --- |
| `AccountManager` | The ledger: holds the collateral and every account's balance. |
| `MarketRegistry` | Each market's configuration and state: margin ratios, caps, accrual indices and the book. |
| `PositionManager` | The position records, settled against the registry's accrual indices. |
| `Margin` | The margin read: equity, requirements and the four-state classification. View-only. |
| `TradeExecutor` | The trade door: keepers execute trader-signed trade, funding and realize intents. |
| `AccountExecutor` | The account door: keepers execute signed account intents, and withdrawal payers pay out withdrawals. |
| `LiquidationExecutor` | The liquidation door: liquidations, backstops, force closes and dust closes. |
| `LPEquity` | The LP equity door: keepers push marks, and the LP withdraws against its equity. |

All eight are upgradeable and sit behind transparent proxies.

## Usage

### Setup

The repo pins its toolchain in `flake.nix`: Foundry 1.9.0, the version CI uses, with Node 24 and jq for the deploy scripts. With nix installed:

```shell
$ nix develop
```

Without nix, install the same Foundry version. Dependencies are git submodules:

```shell
$ git submodule update --init --recursive
```

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

The tests in `test/deploy` run the deploy scripts and the upgrade-safety validator, so they need the deploy profile, the validator and the USDC mock build. The deploy profile compiles via IR like the deployed bytecode, so dropping the `--match-path` runs the whole suite on that pipeline:

```shell
$ npm ci
$ forge build --root vendor/usdc
$ FOUNDRY_PROFILE=deploy forge clean
$ FOUNDRY_PROFILE=deploy forge test --match-path 'test/deploy/*'
```

### Format

```shell
$ forge fmt
```

### ABIs

`abi/` holds the ABI of each contract, and CI fails when it is stale. Regenerate it after any change to an external interface:

```shell
$ ./script/export-abi.sh
```

### Deploy

`main` is what runs on the `sepolia` deployment that partners use, `stage` what runs on the internal `sepolia-staging`. Code reaches `main` only by promoting `stage`. After a merge, deploy the branch head from your machine (keys in `.env.<deployment>`). See [script/README.md](script/README.md) for the details, migrations and fresh deployments.

```shell
$ npm ci
$ git checkout main && git pull
$ script/reconcile.sh sepolia --broadcast
```
