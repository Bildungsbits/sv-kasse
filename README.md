# SV-Kasse

Kassensystem für die Schülervertretung (SV): Verkauf in den Pausen, Storno, Bestandsführung, Kassenabschluss mit PDF-Bericht und Betrieb auch bei Internetausfall.

Die App läuft auf Cloudflare (Worker mit Hono, D1-Datenbank) und hat ein Frontend in Preact.

## Funktionen

**Kasse (Verkaufsteam)**
- Anmeldung mit einem Kassencode pro Schicht
- Artikel antippen, Betrag wählen, optional SV-Spende, Verkauf buchen
- Storno mit Grund (Bestand wird zurückgebucht)
- Kassenabschluss: Bargeld zählen, Differenz zum Soll, PDF-Kassenbericht
- Offline-Betrieb: Service Worker und Warteschlange, Verkäufe werden nachgesendet

**Admin**
- Verkaufsprojekte, Schichten, Artikel, Preise und Bestand
- Auswertungen nach Tag, Artikel und Zeitraum mit PDF- und CSV-Export

## Entwicklung

```bash
npm install
npm run db:migrate:local
npm run build
npm run dev:api
```

Die App läuft dann unter `http://localhost:8787`. Für lokale Tests braucht es eine `.dev.vars` mit `ADMIN_PASSWORD` und `SESSION_SECRET` (nicht im Repository).

Weitere Skripte: `npm run dev:web` (Vite mit Live-Reload), `npm test`, `npm run typecheck`.

## Deployment und Bedienung

Einrichtung auf Cloudflare, Alltagsablauf und Hinweise zum Offline-Betrieb stehen in [ANLEITUNG.md](ANLEITUNG.md). Eine einseitige Anleitung für das Verkaufsteam liegt unter `docs/`.

## Datenschutz

Es werden keine Namen von Schülerinnen und Schülern gespeichert, nur Artikel und Beträge.

## Impressum

Betrieben von Lars Pongrac, privat und nicht-kommerziell. Siehe Impressum in der App.
