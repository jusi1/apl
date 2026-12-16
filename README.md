# APL Tools

Planungswerkzeuge für Veranstaltungstechnik von AP LIVE.

- **Startseite** (`index.html`): Auswahl der Tools
- **Wire it up!** (`wire-it-up/`): Verschaltungspläne Bild · Ton · Licht · Netzwerk
- **Display the World!** (`display-the-world/`): Projektion, LED-Wände, Displays und Kameras

## Auf GitHub Pages veröffentlichen

1. Auf github.com anmelden und oben rechts **+ → New repository** wählen.
2. Name eintragen, z. B. `apl-tools`. Sichtbarkeit **Public** (GitHub Pages ist im kostenlosen Konto nur für öffentliche Repositories verfügbar). Auf **Create repository** klicken.
3. Im neuen Repository auf **uploading an existing file** klicken.
4. Den **Inhalt** des entpackten Ordners `apl-tools` in das Fenster ziehen: `index.html`, `README.md`, `.nojekyll` sowie die Ordner `wire-it-up` und `display-the-world`. Nicht den Ordner `apl-tools` selbst, sondern was darin liegt.
   - Hinweis Mac: `.nojekyll` ist im Finder versteckt. Mit **Cmd + Shift + .** einblenden.
5. Unten auf **Commit changes** klicken.
6. **Settings → Pages** öffnen. Bei *Source* **Deploy from a branch** wählen, Branch **main**, Ordner **/ (root)**, dann **Save**.
7. Nach ein bis zwei Minuten erscheint oben die Adresse, z. B.
   `https://DEIN-NAME.github.io/apl-tools/`

Die Tools sind dann erreichbar unter:

- `https://DEIN-NAME.github.io/apl-tools/` (Startseite)
- `https://DEIN-NAME.github.io/apl-tools/wire-it-up/`
- `https://DEIN-NAME.github.io/apl-tools/display-the-world/`

## Aktualisieren

Geänderte Dateien im Repository über **Add file → Upload files** erneut hochladen (gleicher Pfad) und committen. Pages aktualisiert sich nach kurzer Zeit von selbst.

## Unterschiede zur Version in Claude

- **Speichern, PDF, CSV, Export**: laufen als normaler Browser-Download in den Download-Ordner.
- **Team-Datenbank** (Wire it up!: Team-Projekte und gemeinsame Geräte-DB): gibt es auf GitHub nicht. Projekte und eigene Geräte bleiben im jeweiligen Browser gespeichert. Zum Weitergeben im Projekte-Dialog **JSON exportieren** bzw. **JSON importieren** nutzen.
- Die Bibliotheken (three.js, jsPDF, JSZip) und die Schrift Manrope werden aus dem Internet geladen. Die Tools brauchen also eine Internetverbindung.

## Ordnerstruktur

```
apl-tools/
├── index.html                 Startseite
├── .nojekyll                  verhindert die Jekyll-Verarbeitung durch GitHub
├── README.md
├── wire-it-up/
│   └── index.html
└── display-the-world/
    ├── index.html
    └── av/                    3D-Personen für das Kamera-Tool
```

## Lizenz der 3D-Personen

Die Personenmodelle in `display-the-world/av/` sind eingescannte Figuren eines Drittanbieters. Vor einer öffentlichen Veröffentlichung prüfen, ob deren Lizenz das Weitergeben der Modelldateien erlaubt. Falls nicht, das Repository auf **Private** stellen und GitHub Pages über ein kostenpflichtiges Konto nutzen, oder den Ordner `av/` weglassen: Das Kamera-Tool zeigt dann einfache Ersatzfiguren.
