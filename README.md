# Schießbuch Luftgewehr 10m – GitHub-Pages-Setup

## Einmalig veröffentlichen (nur für dich, ~10 Minuten)
1. github.com → neues **öffentliches** Repo anlegen (z. B. `schiessbuch`)
2. Oben "Uploading an existing file" → **alle Dateien aus diesem Ordner** per Drag & Drop ins Repo, Commit
3. Repo → Settings → **Pages** → Source: "Deploy from a branch" → Branch: `main` / `(root)` → Save
4. Nach ~1–2 Minuten: `https://DEINNAME.github.io/schiessbuch/` – das ist eure App-URL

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