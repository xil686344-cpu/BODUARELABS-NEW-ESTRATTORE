[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | 🇩🇪 **Deutsch**

# ★ Estrattore

![Estrattore: einfügen, finden, jedes Feld kopieren](docs/screenshot-estrattore-de.png)

![Estrattore-Demo: einfügen, finden, kopieren, suchen — Schritt für Schritt](docs/demo-estrattore-de.gif)

Web-App, dein **lokaler Feld-Extraktor**: beliebigen Text einfügen — E-Mail, Rechnung, Vertrag, Webseite — und E-Mails, Telefone, IBAN, Daten, Beträge, USt-Nrn., URLs und PLZ finden, gruppiert pro Typ, tippen zum Kopieren, mit Typ-Diagrammen und CSV-Export. Alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 🔍 8 Typen: E-Mail, Telefon, IBAN, Datum, Betrag (€ 1.234,56 / 1,234.56), USt-Nr., URL, PLZ — ohne Doppelzählung
- 📋 Feld antippen zum Kopieren; Reiter Felder sammelt alles aus jeder Suche
- 📊 Balkendiagramm pro Typ, Suche nach Wert/Typ, CSV- + TXT-Export
- ⚠️ Warnung vor sensiblen Daten vor dem Speichern
- 📤 Null Abhängigkeiten, installierbar, 100 % offline, 🌐 5 UI-Sprachen

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Estrattore.git
cd BoduareLabs-NEW-Estrattore
```

1. Öffne `index.html` (oder `python3 server.py`).
2. + Text: Text einfügen, Felder finden drücken, prüfen, Speichern.
3. Felder sammelt alles; Suche findet Werte; CSV exportiert.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Interne Doku auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
