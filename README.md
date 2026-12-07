# transceiver

A Calypso as the radio of the BTS (start.sh --bts).

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: osmocom-bb transceiver, burst_ind, libosmo-dsp, osmo-trx.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/transceiver`), `make deb`, the PPA.

## Files (10)

| file | from osmo-operator |
|---|---|
| `configs/osmo-trx.cfg` | same path |
| `operateur/run_modules/58-sidecar-faketrx.sh` | same path |
| `operateur/run_modules/59-sidecar-bts.sh` | same path |
| `operateur/run_modules/67-sidecar-trxcon.sh` | same path |
| `operateur/run_modules/69-modem-trxcon.sh` | same path |
| `patches/osmo-trx-ipc-ts-frame-align.patch` | same path |
| `patches/osmo-trx-rach-per-ra-table.patch` | same path |
| `patches/osmocom-bb-burst_ind-ccch-scan-arfcn.patch` | same path |
| `patches/osmocom-bb-transceiver-qemu-bench.patch` | same path |
| `start_ran.sh` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
