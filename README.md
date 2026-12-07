# transceiver

A Calypso as the radio of the BTS (start.sh --bts).

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: osmocom-bb transceiver, burst_ind, libosmo-dsp, osmo-trx.

## Install

The package `osmo-banc-transceiver` puts this tree, as it is, into **`/opt/GSM/transceiver`** (the name of the module, as every
module of the bench: `/opt/GSM/operator`, `/opt/GSM/pbx`, ...).

```sh
sudo apt install -y dpkg-dev debhelper
make deb                       # dist/osmo-banc-transceiver_*.deb
sudo apt install ./dist/osmo-banc-transceiver_*.deb
```

From the [build](https://github.com/bbaranoff/build) module, for all the modules at once: `modules-install deb` (ready-made
packages) or `modules-install source` (clones each module and builds its package here, as the PPA would).

## State

**First step of the split: the files, as they are, and their package.** Copied unchanged from osmo-operator at
commit `ac030f6` (2026-12-04), at the same paths under the module. **Nothing is rewired yet**: the scripts still
expect the osmo-operator tree (`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`); the package only declares
`bash` as dependencies. osmo-operator itself is untouched and remains the reference until the
module runs from `/opt/GSM/transceiver` and is in `osmo-operator-full`.

To do: paths and dependencies on the other modules, real `Depends`, commands in `/usr/bin`, the PPA.

## Files (12)

| file | in osmo-operator |
|---|---|
| `LICENSE` | same path |
| `README.md` | same path |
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
