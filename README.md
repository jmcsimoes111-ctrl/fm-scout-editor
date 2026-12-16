# FM26 Scout & Editor (macOS)

Free native **macOS 14+ (Apple Silicon — M1/M2/M3/M4)** scouting, squad & staff analysis, and safe real-time editor for **Football Manager 26** (`26.3.2.2329565`).

✅ **100% Free** • ✅ **Works with macOS SIP Enabled** (no `sudo`, no disabling protections) • ✅ **100% Offline & Zero Telemetry** ([Privacy Policy / Política de Privacidade](./PRIVACY.md)) • 🌍 **Português • English • Français • Español**

---

## Download / Transferir

- **Latest Release (macOS Apple Silicon):** [**Download FM26 Scout & Editor v1.3.0 (.dmg — 4.4 MB)**](https://github.com/jmcsimoes111-ctrl/fm26-scout-editor/releases/latest)
- **Privacy Policy (PT / EN / FR / ES):** [PRIVACY.md](./PRIVACY.md)

### Integrity Verification (`SHA-256`)
```text
2e449b0f4de12802757377ce504d3c09aeda5a3d6c36ebb24e25bffbfdfe59df  FM26-Scout-Editor-1.3.0-arm64.dmg
```

---

## Languages / Idiomas (`v1.2.0`)

- **Full 4-language UI & authentic Football Manager terminology:** **Português**, **English**, **Français**, and **Español** (all 60 player attributes, 24 staff attributes, 14 positions, 18 tactical roles, 23 staff roles, squad/staff analysis, and guides).
- **Automatic macOS detection:** automatically launches in your Mac's system language — and defaults to **English** for any other system language.
- **Instant in-app switching:** switch languages anytime from the toolbar globe menu (`🌐`) or the macOS menu bar (**Language / Idioma**).

---

## Key Features / Funcionalidades Principais

- **Scouting Hub & Player Editor:** instant accent-insensitive multi-word search across 42,000+ live players, quick presets (*Wonderkids*, *U19 Gems*, *Bargains*, *Contract Expiring*, *Free Agents*, *Elite Mentality*), hidden attributes, fatigue/rest (`jadedness`), radar chart, side-by-side comparison (up to 3 players), and CSV shortlist export.
- **Clubs, Squad & Backroom Staff Analysis:** benchmark your squad and coaching staff strengths and weaknesses against league rivals, inspect positional depth, 18-role staff coverage, and edit club finances live.
- **Staff Search & Role Specialist Finder:** search 23,000+ live staff ranked by star rating (`★`) across 23 FM26 staff roles and edit all 24 staff attributes directly.
- **Safe Queue, Undo/Redo & `.fm` Backups:** review `old → new` diffs before applying (`⌘S`), undo/redo (`⌘Z` / `⇧⌘Z`) with automatic rollback, and create/restore `.fm` save backups directly from the built-in macOS guide (`⌘?`).

---

## How to Install & Use on macOS / Como Instalar no macOS

1. Open **`FM26-Scout-Editor-1.3.0-arm64.dmg`** and drag **FM26 Scout & Editor.app** into **Applications**.
2. **First launch (Gatekeeper):** because this free community release is not signed with a paid Apple *Developer ID* certificate, macOS may show a Gatekeeper prompt on first launch:
   - Open **System Settings → Privacy & Security** and click **Open Anyway** (*Definições do Sistema → Privacidade e Segurança → Abrir Mesmo Assim*), **or**
   - Run in Terminal:
     ```bash
     xattr -dr com.apple.quarantine "/Applications/FM26 Scout & Editor.app"
     ```
3. **Connect live to FM26 (with SIP enabled):**
   - Quit FM26 if it is already running.
   - Launch FM26 using the **Launch FM / Abrir FM** button inside the app.
   - Load your save in-game and press **`⌘L`** (**Load Save / Carregar Save**).

> **Transparency / Transparência:** Live FM26 (`26.3.2`) RAM support covers CA/PA, condition, fatigue (`jadedness`), match sharpness, morale, all 60 player attributes, **all 14 positional ratings (1–20)**, **player contracts (weekly wage & expiry year)**, **live active injuries (read + instant heal & remaining days edit)**, **live arranged future transfers (read + fee/date edit & cancel)**, all 24 staff attributes + CA/PA, club finances, **all 5 club facilities (Training, Corporate, Youth, Coaching, Recruitment), club reputation, and stadium capacity**. Only creating brand-new synthetic injuries or scheduling brand-new future transfers from scratch remains workspace-only.

---

## Support the Project / Apoiar o Projeto (Revolut)

This app is **100% free** with no locked features. If it saved you time in FM26 and you would like to support maintenance and future updates (new patches & FM27), voluntary donations are welcome via Revolut:

- **Revolut:** [https://revolut.me/jooduc31](https://revolut.me/jooduc31) (`@jooduc31`)

---

## Privacy & Legal

- **Privacy Policy:** 100% offline, zero telemetry — read [PRIVACY.md](./PRIVACY.md) (Português / English / Français / Español).
- **License:** MIT — see [LICENSE](./LICENSE).
- *Disclaimer: Independent fan-made utility not affiliated with, sponsored by, or endorsed by Sports Interactive or SEGA. Football Manager is a registered trademark of its respective owners.*
