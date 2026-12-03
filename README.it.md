[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Estrattore

![Estrattore: incolla, estrai, copia ogni campo](docs/screenshot-estrattore-it.png)

![Demo Estrattore: incolla, estrai, copia, cerca — passo passo](docs/demo-estrattore-it.gif)

Web app, il tuo **estrattore locale di campi**: incolla qualsiasi testo — email, fattura, contratto, pagina web — ed estrai email, telefoni, IBAN, date, importi, P.IVA, URL e CAP, raggruppati per tipo, tocca per copiare, con grafici per tipo ed export CSV. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 🔍 8 tipi di campo: email, telefono, IBAN, data, importo (€ 1.234,56 / 1,234.56), P.IVA, URL, CAP — senza doppi conteggi
- 📋 Tocca un campo per copiarlo; la scheda Campi raccoglie tutto da ogni estrazione
- 📊 Grafico a barre per tipo, ricerca per valore/tipo, export CSV + TXT
- ⚠️ Avviso dati sensibili prima del salvataggio
- 📤 Zero dipendenze, installabile, 100% offline, 🌐 5 lingue UI

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Estrattore.git
cd BoduareLabs-NEW-Estrattore
```

1. Apri `index.html` (oppure `python3 server.py`).
2. + Testo: incolla un testo, premi Estrai campi, controlla, Salva.
3. Campi raccoglie tutto; Cerca trova i valori; CSV esporta.

## Privacy

Tutto resta sul tuo dispositivo (localStorage).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
