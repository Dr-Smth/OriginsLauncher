# Changelog

## 0.2.0-beta.8.1 — Setup fix

- Fix a first-run HTTP 404 after Sikarugir removed template 1.0.24. Fresh
  downloads use 1.0.31 and try 1.0.30 if the first file is missing. Setup
  verifies the size and SHA-256 of each archive before use.
- Keep existing runtimes and reuse verified downloads from interrupted setups.
- Identify which download failed and show how to recover.
  See [Setup stops with HTTP 404](docs/TROUBLESHOOTING.md#setup-stops-with-http-404).

## 0.2.0-beta.8 — 31 October 2026

- Add automatic DA:O-only reverb compatibility, independently of the existing
  audio timing safeguards. The replacement keeps dry audio but omits the costly
  wet SFX reverb effect; ambience can sound less reverberant.
- Retain automatic recovery from temporary timing pauses. The reverb change
  stays active during those pauses; permanent loss of trustworthy tracking still
  safely disables timing assistance.
- Accept valid signed macOS user IDs in process inventory. This fixes a
  reproduced cause of “could not read a complete process inventory” on launch,
  retaining strict ownership and malformed-record checks.

- Fix a native launcher completion wait that could report a timeout after its
  helper had already exited. Keep bounded, local lifecycle diagnostics.
- Add a remembered **Developer console** switch beside 4 GB memory support.
- Pass the console launch flag to Steam for the standard edition; back up and
  minimally update Ultimate Edition's official launcher XML.
- Preserve unrelated arguments, manual settings and game files; require the game
  and its official launcher to be closed before applying an explicit setting.
- Document the default console key and the game's potentially invisible console
  text. See [Developer console](docs/DEVELOPER_CONSOLE.md).

The tester reported normal audio in the previously affected area, and the
production reverb component was confirmed active alongside the unchanged timing
fix. Coverage remains limited to one Mac; no claim is made that all audio issues
are resolved, and M1 Air validation remains pending.

## 0.2.0-beta.7 — 29 October 2026

- Add built-in audio compatibility on Play for exact verified game, FMOD and Wine
  runtime versions. The fix targets crackling and repeated/overlapping dialogue,
  with recoverable pauses when audio production falls behind.
- Preserve unsupported installations and third-party audio mods. Managed changes
  are scoped to Dragon Age, receipt-backed and reversible; interrupted changes
  can be reconciled without replacing game executables, saves or shared audio
  settings.
- Add optional Dragon Age-only **4 GB memory support**, independently of the
  automatic audio fix.
- Document local audio status metadata, conflict handling and validation limits.
- Simplify the main window by removing the 4 GB explanatory subtitle and routine
  successful game-launch message, while retaining errors and setup guidance.

The production audio component and 4 GB support have been tested together on the
M5 Pro MacBook. The user confirmed gameplay and a successful save reload after
restarting, with controls and sound working. The main session's final component
status remained active after about 11 minutes of process uptime, with four
pauses and four resumptions and no permanent cutoff.

A brief audio issue still occurred and cleared itself; its exact timing and
cause are unknown. M1 Air validation remains pending. These results do not claim
that all audio problems are resolved.
