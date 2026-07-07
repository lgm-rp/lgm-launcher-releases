# LGM Launcher — Releases

This repository hosts **release artifacts only** for the LGM Launcher:
the Windows installer (`LGM-Setup.exe`) and the auto-updater manifest
(`latest.json`).

- There is no source code here. The launcher is developed in a private repository.
- Artifacts are built and cryptographically signed by CI; the launcher verifies
  update signatures before installing, so third-party uploads cannot be installed.

**Download the latest installer from the [Releases page](../../releases/latest).**