# sases-desktop

SASES desktop launcher.

This repository is licensed GPLv3 because it uses PyQt6 (GPLv3/commercial dual
license). The public core is `sases-core`, licensed AGPL-3.0-only, and does not
include this launcher. Closed-source commercial desktop distribution requires
separate SASES and PyQt6 commercial licenses.

## Install

```bash
pip install -r requirements.txt
python -m launcher.launcher
```

## Runtime dependency

This repository contains the launcher only. It expects a separate SASES Core
checkout/deployment containing the backend entry point (`scripts/run_forever.py`)
and the configured SASES service. Core code is not bundled here; install or
check out `SI-sases/sases-core` separately and point the launcher at that core
working directory.

## Notes

- Do not commit signing keys, update keys, `.env`, or user data.
- Credits code is public, but production ledger data, balances, signing keys,
  HZ topology, backups, and admin credentials are never public.
- Credit v2 remains disabled until real peers/quorum, key management, and
  security audit are complete.
