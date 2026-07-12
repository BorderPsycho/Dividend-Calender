# Flip Tracker & Portfolio

Zwei eigenständige Single-File-Apps (kein Build, kein Server — einfach die HTML-Datei öffnen oder hosten):

## 💶 `kassabuch.html` — Flip Tracker (v15, Kassabuch-Edition)

Kassabuch + Projekt-Tracker für An- und Verkauf („Flips"): Kaufen → Herrichten → Verkaufen.

**Kern-Features**
- Kassabuch mit Kategorien, Monatsgruppen, Filter, Suche, CSV-Export und **Kassenstand-Verlauf**
- Projekte mit Pipeline (👀 Watchlist → 🛠️ In Arbeit → 🏷️ Inseriert → ✅ Fertig), ROI, Break-even, Zielerlös
- Checklisten, Fotos (komprimiert), Konvolut-Splitten, Inserat-Text-Generator, Gebühren-Rechner (eBay/PayPal/…)
- Statistik: Cashflow-Balken, Gewinnkurve, Kategorien (Ein- & Ausgaben), Top-Flips, Level & Trophäen, ✨ Flip Wrapped
- 🔒 **PIN-Sperre** (4-stellig, SHA-256-gehasht, pro Gerät)
- 🖨️ **Bericht als PDF/Druck**: Monatsübersicht, Kategorien, Flip-Bilanz, alle Buchungen
- Backup/Restore (JSON), optionaler Cloud-Sync über eigenes Supabase-Projekt, PWA-fähig (Home-Bildschirm)

**Daten** liegen lokal im `localStorage` (`flipTracker.v2`). Regelmäßig Backup-JSON sichern.

## 📈 `index.html` — Portfolio / Dividenden-Tracker (v18)

Dividenden-Kalender & Portfolio-Tracker im gleichen Design (eigene App, eigene Daten).

---

### Entwicklung

Pure Logik-Funktionen sind Node-testbar exportiert (`module.exports` am Ende des Scripts):

```bash
# Script extrahieren und z. B. in Node laden
node -e "const A = require('./app.js'); console.log(A.parseNumEU('1.234,56'))"
```
