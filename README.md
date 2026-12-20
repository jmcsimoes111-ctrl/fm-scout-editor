# FM Scout & Editor (macOS)

Free native **macOS 14+ (Apple Silicon — M1/M2/M3/M4)** scouting, squad & staff analysis, and safe real-time editor for **Football Manager** — fully calibrated for **FM26 (`26.3.2`)** and **FM27 (`27.2.1`)**, with versioned multi-game architecture ready for **FM28 & future versions**.

✅ **100% Free** • ✅ **Works with macOS SIP Enabled** (no `sudo`, no disabling protections) • ✅ **100% Offline & Zero Telemetry** ([Privacy Policy / Política de Privacidade](./PRIVACY.md)) • 🌍 **Português • English • Français • Español**

---

## Download / Transferir

- **Latest Release (macOS Apple Silicon):** [**Download FM Scout & Editor v1.8.0 (.dmg — 4.7 MB)**](https://github.com/jmcsimoes111-ctrl/fm-scout-editor/releases/latest)
- **Changelog / Histórico de Versões:** [CHANGELOG.md](./CHANGELOG.md)
- **Privacy Policy (PT / EN / FR / ES):** [PRIVACY.md](./PRIVACY.md)

### Integrity Verification (`SHA-256`)
```text
18e96799fa69bde32250ccef062e0a909105b575d986beb659a8670366c8d054  FM-Scout-Editor-1.8.0-arm64.dmg
```

---

## Screenshots / Capturas de Ecrã

> **Live save loaded directly from RAM in ~1.1s** (42,445 players • 24,191 staff • 4,549 clubs) — native macOS SwiftUI interface.

### Scouting Hub & Player Search
![Scouting Hub — Live Player Search](./screenshots/01-scouting-hub.jpg)

### Clubs, Squads, Injuries & Analysis
![Clubs & Squads — Live Analysis & Editing](./screenshots/02-clubs-squads.jpg)

### Staff Search & Best Role Specialists
![Staff & Best Options by Role](./screenshots/03-staff-finder.jpg)

### Automatic FM Detection & 1-Click Launcher (SIP Enabled)
![Automatic Football Manager Detection](./screenshots/04-startup-launcher.jpg)

---

## Supported Games & Requirements / Jogos Suportados e Requisitos

| Game / Jogo | Status |
| :--- | :--- |
| **Football Manager 26 (`26.3.2` & patches)** | ✅ Fully calibrated + automatic RTTI auto-calibration for minor patches |
| **Football Manager 27 (`27.2.1` & patches)** | ✅ Fully calibrated + automatic RTTI auto-calibration (Steam & Demo verified; Epic via Heroic) |
| **Football Manager 28+** | 🔜 Multi-version offset profile engine ready (auto-detects install; write-guarded until calibrated per patch) |

- **System Requirements:** macOS **14.0 (Sonoma) or newer** on **Apple Silicon (`M1 / M2 / M3 / M4`)** *(not compatible with older Intel Macs)*.
- **Windows x64:** *Coming soon / Em breve.*

---

## Languages / Idiomas

- **Full 4-language UI & authentic Football Manager terminology:** **Português**, **English**, **Français**, and **Español** (all 60 player attributes, 24 staff attributes, 14 positions, 18 tactical roles, 23 staff roles, squad/staff analysis, and guides).
- **Automatic macOS detection:** automatically launches in your Mac's system language — and defaults to **English** for any other system language.
- **Instant in-app switching:** switch languages anytime from the toolbar globe menu (`🌐`) or the macOS menu bar (**Language / Idioma**).

---

## Key Features / Funcionalidades Principais

- **Scouting Hub & Player Editor:** instant accent-insensitive multi-word search across 42,000+ live players, quick presets (*Wonderkids*, *U19 Gems*, *Bargains*, *Contract Expiring*, *Free Agents*, *Elite Mentality*), **Make Wonderkid** (Natural & Immediate modes with position-aware attributes & live reputations), double-click editing across players, clubs and backroom staff, live currency (`€ / £ / $ / R$`) and wage period (`Weekly / Monthly / Yearly`) switcher matching your in-game preferences, hidden attributes, fatigue/rest (`jadedness`), live active injuries (read + instant heal & duration edit), **Live Future Transfers** (create, edit destination club/fee/date/type & cancel directly in RAM with 4,500+ club autocomplete and transfer-window date presets), contracts, 14-position editor (`1–20`), radar chart, side-by-side comparison (up to 3 players), and CSV shortlist export.
- **Clubs, Squad & Backroom Staff Analysis:** benchmark your squad and coaching staff strengths and weaknesses against league rivals, inspect positional depth, 18-role staff coverage, and edit club finances, all 5 facilities, reputation, and stadium capacity live.
- **Staff Search & Role Specialist Finder:** search 23,000+ live staff ranked by star rating (`★`) across 23 staff roles and edit all 24 staff attributes + CA/PA directly.
- **Automatic Startup Launcher & Patch-Agnostic RTTI:** automatically detects installed FM versions across `/Applications`, Steam libraries (including external drives), and Epic Games (`~/Games`), shows a startup version-picker popup when launching, and auto-calibrates FM26/FM27 minor patches via C++ RTTI with fail-closed struct verification.
- **Safe Queue, Undo/Redo, Built-in Updater & `.fm` Backups:** review `old → new` diffs before applying via the prominent **Save to FM (`⌘S`)** banner, undo/redo (`⌘Z` / `⇧⌘Z`) with automatic rollback, check for new GitHub releases manually from **Help → Check for Updates…** (100% opt-in), and create/restore `.fm` save backups directly from the built-in macOS guide (`⌘?`).

---

## How to Install & Use on macOS / Como Instalar no macOS

1. Open **`FM-Scout-Editor-1.8.0-arm64.dmg`** and drag **FM Scout & Editor.app** into **Applications**.
2. **First launch (Gatekeeper):** because this free community release is not signed with a paid Apple *Developer ID* certificate, macOS may show a Gatekeeper prompt on first launch:
   - Open **System Settings → Privacy & Security** and click **Open Anyway** (*Definições do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*), **or**
   - Run in Terminal:
     ```bash
     xattr -dr com.apple.quarantine "/Applications/FM Scout & Editor.app"
     ```
3. **Connect live to Football Manager (with SIP enabled):**
   - Quit Football Manager if it is already running.
   - Launch Football Manager directly from the startup popup or **Launch FM / Abrir FM** (Steam & standalone macOS work with 1 click; Steam users can also copy the optional Steam Launch Options from **macOS Help**; Epic Games macOS users can connect with SIP enabled via **Heroic Games Launcher** using the 1-click path in **macOS Help**).
   - Load your save in-game and press **`⌘L`** (**Load Save / Carregar Save**).

---

## FAQ & Troubleshooting / Perguntas Frequentes

- **macOS says *"FM Scout & Editor is damaged"* or *"unverified developer"*:**
  Because this is a free community build without a paid Apple Developer ID notarization, macOS flags downloaded `.dmg` apps with quarantine. Open **Terminal** and run:
  ```bash
  xattr -dr com.apple.quarantine "/Applications/FM Scout & Editor.app"
  ```
  *(You can also verify the `.dmg` file integrity using the `SHA-256` hash above.)*
- **Do I always need to launch Football Manager from the app?**
  Launching FM from the app (or adding the 1-line **Steam Launch Options** shown in **macOS Help**) is what allows live RAM reading/editing **with macOS SIP enabled** and without `sudo`. With Steam Launch Options configured, you can open FM directly from Steam as usual and press **`⌘L`** anytime.
- **Does it work with Epic Games Store on macOS?**
  Yes — to keep macOS SIP enabled on Epic Games, launch FM via **Heroic Games Launcher** using the 1-click bridge path included inside **macOS Help**.
- **Found a bug or have a feature request?**
  Open a report on [**GitHub Issues**](https://github.com/jmcsimoes111-ctrl/fm-scout-editor/issues) and include your macOS version, FM version/storefront (Steam, Epic, standalone), and what happened.

---

## Support the Project / Apoiar o Projeto (Revolut)

This app is **100% free** with no locked features. If it saved you time and you would like to support maintenance and future versions (FM27, FM28 & new patches), voluntary donations are welcome via Revolut:

- **Revolut:** [https://revolut.me/jooduc31](https://revolut.me/jooduc31) (`@jooduc31`)

---

## Privacy & Legal

- **Privacy Policy:** 100% offline, zero telemetry — read [PRIVACY.md](./PRIVACY.md) (Português / English / Français / Español).
- **License:** MIT — see [LICENSE](./LICENSE).
- *Disclaimer: Independent fan-made utility not affiliated with, sponsored by, or endorsed by Sports Interactive or SEGA. Football Manager is a registered trademark of its respective owners.*
