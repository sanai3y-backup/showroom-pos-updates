# Showroom POS — update feed (test channel)

This repository holds the update feed for the Showroom POS Windows desktop app (test channel).
It contains no source code.

The app reads:

    https://github.com/sanai3y-backup/showroom-pos-updates/releases/latest/download/latest.yml

Each release carries three assets:

- `ShowroomPOS-Setup-<version>.exe` — the installer
- `latest.yml` — the version manifest the app reads
- `ShowroomPOS-Setup-<version>.exe.blockmap` — lets the app download only what changed

The newest published (non-draft) release is the one the app installs.
