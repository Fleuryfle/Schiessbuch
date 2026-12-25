# Schießbuch Luftgewehr 10m – GitHub

## Was die Mitglieder machen (max. 2 Schritte, ohne GitHub-Account!)
1. URL aufrufen (QR-Code scannen oder tippen)
2. Button "App installieren" (Chrome/Edge) bzw. Teilen → "Zum Home-Bildschirm" (iPhone) tippen

Die Daten jedes Mitglieds liegen **lokal auf dessen Gerät** (IndexedDB). Nichts verlässt das Handy.

## Aktualisieren (du)
Neue `index-duell.html` bauen (Patches), dann `node make-github.mjs` und die neue `index.html` ins Repo hochladen.
Dank Netzwerk-erst-Cache bekommt **jedes Gerät die neue Version beim nächsten Öffnen automatisch**.

## Inhalt
- `index.html` – die App (umbenannt, damit die Pages-URL direkt funktioniert)
- `manifest.json` + Icons – App-Name, Icon, Vollbild
- `sw.js` – Offline-Cache mit Auto-Update für die App-Shell
- `.nojekyll` – verhindert Jekyll-Verarbeitung durch GitHub Pages
## Vorsicht
„Browserdaten löschen" in Chrome (Cookies & Site Daten) → löscht IndexedDB + localStorage der Seite

Deinstallation der installierten App auf Android → verwirft in der Regel auch die App-Daten

Inkognito-Modus → alles ist nur flüchtig, beim Schließen weg

Eine andere URL (z. B. lokals Speichern und öffnen, anderer Domain-Name) → andere Origin = komplett separate Daten
