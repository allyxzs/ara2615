# Contributing to ARA 2615

Thank you for improving this local-first, trilingual (EN/PT/ES) Mountaineer · Forests agent.

## Principles
- **Local-first:** the core page must keep working from `index.html` without an account, server, tracking, or network dependency; user notes stay on the device.
- **Trilingual parity:** every user-facing string, README change, guide section, and scenario must be updated in English, Português (pt-BR), and Español in the same change.
- **Safety first:** mountain and forest guidance must state limits, turnaround rules, and the need for official maps, park rules, and fresh forecasts.

## Before you submit
1. Open `index.html` locally and switch through EN, PT, and ES, checking for missing or overflowing text.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and descriptive, and update `CHANGELOG.md` for user-visible changes.
4. Do not add analytics, remote fonts, or third-party scripts without discussing the local-first impact first.

## Translations
Translate meaning, not word order. Keep trail-safety terms precise (turnaround time, canopy, ridge, stream crossing) and verify that numbers, units, and warnings match across all three languages.
