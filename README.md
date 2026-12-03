**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Estrattore

![Estrattore: paste, extract, copy any field](docs/screenshot-estrattore-en.png)

![Estrattore demo: paste, extract, copy, search, step by step](docs/demo-estrattore-en.gif)

Web app, your **local field extractor**: paste any text — email, invoice, contract, web page — and pull out emails, phones, IBANs, dates, amounts, VAT numbers, URLs and postal codes, grouped by type, tap-to-copy, with per-type charts and CSV export. All data stays on your device. Runs on **Mac, PC, iOS and Android**. ★ BoduareLabs ©.

## Features

- 🔍 8 field types: email, phone, IBAN, date, amount (€ 1.234,56 / 1,234.56), VAT no., URL, postal code — no double counting
- 📋 Tap any field to copy it; Fields tab collects everything across extractions
- 📊 Per-type bar chart, full-text search by value/type, CSV + TXT export
- ⚠️ Sensitive-data warning before saving
- 📤 Zero dependencies, installable, 100% offline, 🌐 5 UI languages

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Estrattore.git
cd BoduareLabs-NEW-Estrattore
```

1. Open `index.html` (or `python3 server.py`).
2. + Text: paste any text, press Extract fields, check, Save.
3. Fields collects everything; Search finds values; CSV exports.

## Privacy

Everything stays on your device (localStorage). Internal docs are in Italian.

## Monterey on Mac Pro 2013 (Trashcan): TIPS and WORKAROUNDS

Written for this Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-core Xeon, 64 GB RAM, dual AMD FirePro D500 — running macOS Monterey (12.x)**, the last official macOS for this machine. Catalina is still supported: below are extra notes for Monterey.

- **Browser**: on Monterey use up-to-date Chrome or Firefox (Safari 16 is fine for basics; mic and dictation work best on Chrome). Everything runs locally: open `index.html` or run `python3 server.py 808X`, then http://localhost:808X.
- **Microphone**: grant it to the browser in System Settings → Privacy & Security; dictation uses the browser's built-in voice.
- **Installable and offline**: on iPhone/Android Share → Add to Home; on Mac/PC it works as an offline page. No account, no cloud.
- **WORKAROUND ports**: if the port is busy change it (`python3 server.py 8085`) or quit the other app — the Trashcan Pack uses 8081–8098.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
