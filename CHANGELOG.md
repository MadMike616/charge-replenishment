# Changelog

## 1.0.2 - 2026-12-08

- Update to Plugin ABI 5 while preserving automatic charge replenishment and installation-state handling.

## 1.0.0 — 2026-11-27

- Adds `rep-charges`, an item property whose value controls skill-charge replenishment using the self-repair rate convention.
- Restores each charged skill independently on equipped and backpack items, preserving maximum charges.
- Pauses replenishment with the game and preserves restored charges through normal item saving.
- Installs the required stat, property, and all 13 language translations automatically on first launch; includes backups, retryable setup, and a console status command.
