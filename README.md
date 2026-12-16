# FM Scout & Editor (macOS)

Free native **macOS 14+ (Apple Silicon — M1/M2/M3/M4)** scouting, squad & staff analysis, and safe real-time editor for **Football Manager** — fully calibrated for **FM26 (`26.3.2`)** and **FM27 (`27.2.1`)**, with versioned multi-game architecture ready for **FM28 & future versions**.

✅ **100% Free** • ✅ **Works with macOS SIP Enabled** (no `sudo`, no disabling protections) • ✅ **100% Offline & Zero Telemetry** ([Privacy Policy / Política de Privacidade](./PRIVACY.md)) • 🌍 **Português • English • Français • Español**

---

## Download / Transferir

- **Latest Release (macOS Apple Silicon):** [**Download FM Scout & Editor v1.5.0 (.dmg — 4.4 MB)**](https://github.com/jmcsimoes111-ctrl/fm-scout-editor/releases/latest)
- **Privacy Policy (PT / EN / FR / ES):** [PRIVACY.md](./PRIVACY.md)

### Integrity Verification (`SHA-256`)
```text
f5d3a559697de63bf6a0b9725955306d8350bbca77db0a6e965c852823dda90d  FM-Scout-Editor-1.5.0-arm64.dmg
```

---

## Supported Games / Jogos Suportados

| Game / Jogo | Status |
| :--- | :--- |
| **Football Manager 26 (`26.3.2.2329565`)** | ✅ Fully calibrated — full live RAM read & write |
| **Football Manager 27 (`27.2.1.2536568`)** | ✅ Fully calibrated — full live RAM read & write (Steam & Demo verified) |
| **Football Manager 28+** | 🔜 Multi-version offset profile engine ready (auto-detects install; write-guarded until calibrated per patch) |

---

## Languages / Idiomas

- **Full 4-language UI & authentic Football Manager terminology:** **Português**, **English**, **Français**, and **Español** (all 60 player attributes, 24 staff attributes, 14 positions, 18 tactical roles, 23 staff roles, squad/staff analysis, and guides).
- **Automatic macOS detection:** automatically launches in your Mac's system language — and defaults to **English** for any other system language.
- **Instant in-app switching:** switch languages anytime from the toolbar globe menu (`🌐`) or the macOS menu bar (**Language / Idioma**).

---

## Key Features / Funcionalidades Principais

- **Scouting Hub & Player Editor:** instant accent-insensitive multi-word search across 42,000+ live players, quick presets (*Wonderkids*, *U19 Gems*, *Bargains*, *Contract Expiring*, *Free Agents*, *Elite Mentality*), hidden attributes, fatigue/rest (`jadedness`), live active injuries (read + instant heal & duration edit), live arranged future transfers (read + fee/date edit & cancel), contracts, 14-position editor (`1–20`), radar chart, side-by-side comparison (up to 3 players), and CSV shortlist export.
- **Clubs, Squad & Backroom Staff Analysis:** benchmark your squad and coaching staff strengths and weaknesses against league rivals, inspect positional depth, 18-role staff coverage, and edit club finances, all 5 facilities, reputation, and stadium capacity live.
- **Staff Search & Role Specialist Finder:** search 23,000+ live staff ranked by star rating (`★`) across 23 staff roles and edit all 24 staff attributes + CA/PA directly.
- **Safe Queue, Undo/Redo & `.fm` Backups:** review `old → new` diffs before applying (`⌘S`), undo/redo (`⌘Z` / `⇧⌘Z`) with automatic rollback, and create/restore `.fm` save backups directly from the built-in macOS guide (`⌘?`).

---

## How to Install & Use on macOS / Como Instalar no macOS

1. Open **`FM-Scout-Editor-1.5.0-arm64.dmg`** and drag **FM Scout & Editor.app** into **Applications**.
2. **First launch (Gatekeeper):** because this free community release is not signed with a paid Apple *Developer ID* certificate, macOS may show a Gatekeeper prompt on first launch:
   - Open **System Settings → Privacy & Security** and click **Open Anyway** (*Definições do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*), **or**
   - Run in Terminal:
     ```bash
     xattr -dr com.apple.quarantine "/Applications/FM Scout & Editor.app"
     ```
3. **Connect live to Football Manager (with SIP enabled):**
   - Quit Football Manager if it is already running.
   - Launch Football Manager using the **Launch FM / Abrir FM** button inside the app.
   - Load your save in-game and press **`⌘L`** (**Load Save / Carregar Save**).

---

## Support the Project / Apoiar o Projeto (Revolut)

This app is **100% free** with no locked features. If it saved you time and you would like to support maintenance and future versions (FM27, FM28 & new patches), voluntary donations are welcome via Revolut:

- **Revolut:** [https://revolut.me/jooduc31](https://revolut.me/jooduc31) (`@jooduc31`)

---

## Privacy & Legal

- **Privacy Policy:** 100% offline, zero telemetry — read [PRIVACY.md](./PRIVACY.md) (Português / English / Français / Español).
- **License:** MIT — see [LICENSE](./LICENSE).
- *Disclaimer: Independent fan-made utility not affiliated with, sponsored by, or endorsed by Sports Interactive or SEGA. Football Manager is a registered trademark of its respective owners.*
