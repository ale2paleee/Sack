# Mein Sack

Eine kleine App für dich: Schnell festhalten, was du gut gemacht hast und worauf du stolz sein kannst, auch wenn es sich (noch) nicht auszahlt.

Die App ist ein gemaltes Wintermärchen: ein rosa Palast mit goldenen Fenstern, schwebende Kronleuchter, Bäume voller Lichter, eine rosa Eisfläche mit Eisläufern, und es schneit. Vorne auf dem Eis steht dein Samtsack.

- Tippe auf den Sack: Er öffnet sich, und unten erscheint ein Feld zum Schreiben.
- „Hinein“ (oder Enter): Das Feld schließt sich von selbst, ein Goldfunke fliegt in den Sack, und der Sack wird ein Stück größer. Der Anhänger zeigt, wie viel drin ist.
- Bei 40 Einträgen ist der Sack voll, er wird klein daneben gestellt, und ein neuer beginnt.
- Im Feld gibt es den kleinen Knopf „Verlauf“. Dort siehst du alle Einträge nach Tagen, kannst suchen, ändern, löschen und sichern.
- Einträge werden nur lokal in deinem Browser gespeichert (kein Server, kein Konto).
- Funktioniert offline und lässt sich auf den Homescreen legen.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `sack` (öffentlich; bei privaten Repos braucht Pages ein bezahltes Konto).
2. „uploading an existing file“ anklicken und **alle Dateien aus diesem Ordner** hineinziehen (`index.html`, `sw.js`, `manifest.webmanifest`, die Icons). Commit.
3. Im Repository: **Settings → Pages → Build and deployment → Source: „Deploy from a branch“**, Branch `main`, Ordner `/ (root)`, Save.
4. Nach ca. einer Minute läuft die App unter `https://DEIN-NAME.github.io/sack/`.

## Aufs Handy legen

- **iPhone (Safari):** Seite öffnen → Teilen → „Zum Home-Bildschirm“.
- **Android (Chrome):** Seite öffnen → Menü (⋮) → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.


## Wichtig zu den Daten

Die Einträge liegen im Speicher des Browsers auf genau diesem Gerät. Handy und Laptop haben also getrennte Säcke. Wenn du Browserdaten löschst, sind die Einträge weg, darum ab und zu „Als Datei sichern“ nutzen.

## Später etwas ändern

Datei im Repository bearbeiten und committen. Damit Handys die neue Version sicher laden, in `sw.js` die Versionsnummer erhöhen (`mein-sack-v4` → `mein-sack-v5`).
