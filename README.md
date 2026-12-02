# Voidarchy

Reconstruction of the current Omarchy workstation on Void Linux + runit, driven by the real machine configuration rather than a generic rice.

## Current phase

**Phase 0 — inventory.** No installer, system configuration, or migration has been applied. This repository currently records the source machine and identifies what must be ported, adapted, or replaced.

## Inventory

- [Current machine inventory](inventory/OMARCHY_INVENTORY.md)
- [Porting matrix](inventory/PORTING_MATRIX.md)
- [Raw package and service snapshots](inventory/snapshots/)

## Principles

1. Treat the current Omarchy installation as the source of truth.
2. Keep the existing installation untouched while building and validating Voidarchy.
3. Separate user configuration from Omarchy defaults and systemd-specific integration.
4. Preserve useful functionality; replace init/service integration deliberately for runit.
5. Never commit credentials, private keys, tokens, Wi-Fi secrets, browser profiles, or complete personal configuration directories.
6. Prefer reproducible manifests and reviewed configuration over blind copies.

## Repository layout

```text
inventory/
  OMARCHY_INVENTORY.md
  PORTING_MATRIX.md
  snapshots/
desktop/
networking/
hardware/
services/
packages/
scripts/
docs/
```

The initial snapshots are from the Omarchy host on 2026-12-02. Re-run and review them before treating them as a current state.
