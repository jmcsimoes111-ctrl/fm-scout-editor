# Changelog / Histórico de Versões — FM Scout & Editor (macOS)

Only the latest macOS `.dmg` is kept on [**GitHub Releases**](https://github.com/jmcsimoes111-ctrl/fm-scout-editor/releases/latest) so users always get the newest, safest build. Full version history is tracked below.

---

## v1.8.0 (2026-12-20)
- **Live Future Transfers (Create, Edit & Cancel in RAM):** schedule brand-new arranged future transfers (*Permanent* or *Free / Pre-Contract*) directly into live FM26/FM27 memory across all 4 engine structures — instantly showing the green **`Trn`** badge on the player profile, appearing in both clubs' Future Transfers lists, preserving the player's contract terms at the new club, and executing cleanly on join date with full in-game news!
- **Transfer Window Presets & Full Club Search (4,500+ Clubs):** instant club autocomplete across every loaded club in the save plus 1-click date presets aligned with your live in-game date (**Tomorrow (+1d)**, **Winter — Jan 1**, **End of Season — Jun 30**, **Summer — Jul 1**).
- **Make Wonderkid (`Tornar Wonderkid`):** 1-click authentic Wonderkid builder with **Natural** (PA + elite personality + low injury proneness) and **Immediate** (PA + CA + position-aware attribute scaling for RCA consistency + live Home/Current/World reputations) modes, routed safely through the Safe Queue (`⌘S`).
- **Exact Player UID, Virtual & Future-Transfer Alignment Fix:** fixed an off-by-one secondary vtable offset in `ACTUAL_PLAYER` so all 42,000+ players display their exact official FM UID, exact greyed-out (`isVirtual`) flag, and exact arranged future transfer mapping.

## v1.7.1 (2026-12-17)
- **Built-in Manual GitHub Updater (`Check for Updates…`):** 100% opt-in updater accessible from the **Help** menu bar and sidebar (right above Donate) — checks GitHub Releases, validates official GitHub download URLs and bundle signature, downloads `.dmg` with progress, and auto-updates & relaunches in 1 click.
- **Greyed-Out (Virtual) Player Detection & Filter:** detects FM virtual filler players (`row_id < 0 / db_uid == 0`) with 100% accuracy, hides them by default in Scouting Hub (toggleable via **Hide Greyed Out**), marks them with a `GREYED OUT` (`CINZENTO` / `GRISÉ` / `GRIS`) badge, and excludes them from club squad analysis averages.
- **Prominent Save Edits Banner & Action Bar:** unmistakable green **Save to FM (`⌘S`)** banner whenever edits are pending (plus highlighted toolbar & Safe Queue save buttons) and upgraded **Support via Revolut** sidebar card.
- **Stripped Release Binaries:** release binaries are now stripped (`strip -S`) before code signing so zero local developer build paths appear in symbol tables.

## v1.7.0 (2026-12-17)
- **Currency & Wage Period Switcher:** switch live from the toolbar between **EUR (€)**, **GBP (£)**, **USD ($)**, and **BRL (R$)**, and display/edit wages in **Weekly**, **Monthly**, or **Yearly** format with automatic bidirectional conversion to FM's internal RAM format.
- **Full Double-Click Editing:** double-click any **Player** (Search or Club Squad), **Club** (sidebar → Finances), or **Backroom Staff member** (Club Staff analysis → Staff Editor) to open its live editor directly.

## v1.6.0 (2026-12-16)
- **Patch-Agnostic C++ RTTI Auto-Calibration (`DynamicRTTIResolver`):** automatically locates FM26/FM27 memory structs across minor game patches with fail-closed verification.
- **Automatic Startup FM Version Picker (`⇧⌘O`):** detects installed FM versions across `/Applications`, Steam libraries (including external drives), and Epic Games (`~/Games`), letting you pick which FM to launch.
- **Dead-PID & Stale-Socket Auto-Cleanup:** automatically cleans orphaned bridge sockets when the game closes or restarts.
- **Steam & Epic (Heroic) Guides:** added 1-click copyable Steam Launch Options and Heroic Games Launcher setup in **macOS Help** to connect with SIP enabled.

## v1.5.0 (2026-12-16)
- **Multi-Version FM26 / FM27 / FM28+ Rebrand & Engine:** removed hardcoded "26" naming, added verified **FM27 (`27.2.1`)** support alongside **FM26 (`26.3.2`)**, and prepared versioned offset profiles for future FM releases.

## v1.4.0 (2026-12-16)
- **Full 4-Language Support (PT / EN / FR / ES):** complete authentic Football Manager localization across all 60 player attributes, 24 staff attributes, 14 positions, 18 tactical roles, 23 staff roles, squad/staff analysis, and guides — with automatic macOS language detection (English fallback) and instant toolbar switching (`🌐`).
- **Privacy Policy (`PRIVACY.md`):** published 4-language offline & zero-telemetry privacy policy.

## v1.3.0 (2026-12-16)
- **Live Save Load Optimization:** massively accelerated live RAM reading (~1.1s for 42,000+ players, 24,000+ staff, and 4,500+ clubs via batched multi-read IPC).
- **Live Injuries, Fatigue & Future Transfers:** read & edit active injuries (heal / duration), fatigue/rest filters, and arranged future transfers (fee / date / cancel).

## v1.2.0 (2026-12-16)
- **Squad & Backroom Staff Analysis:** benchmark club squad and coaching staff strengths and weaknesses against league rivals.
- **Staff Specialist Finder:** search 24,000+ staff ranked by star rating (`★`) across 23 roles.
- **UX Overhaul:** streamlined sidebar navigation, one-click Clear All Filters, and accent-insensitive multi-word search.

## v1.1.0 (2026-12-16)
- **Initial macOS Apple Silicon Public Release:** native SwiftUI Scouting Hub, real-time player & club editor working with **macOS SIP enabled** (via `libFMBridge.dylib`), safe diff queue, Undo/Redo, and `.fm` save backup/restore guide.
