# Pflanze für an-alle.net

Der Branch `plant` enthält die **Pflanze**: ein digitales Ökosystem aus 3D-Objekten,
das an einem Ort auf der Plattform an-alle.net wächst, sich kopiert, verschmilzt,
halbiert, verwelkt und nach rund 35 Tagen vergeht. Fotos, Zeichnungen, Kommentare und
Besucher in der Nähe beschleunigen es. Jede Veränderung an einem Objekt ist ein
echter Rechenschritt auf einer GLB-Datei.

Hier liegt alles, was die Pflanze braucht, und nichts sonst:

- die **Simulation**: Regeln, Phasen, Zeitfaktor, deterministisch
- die **Rechenschritte**: Skripte, die Modelle verschmelzen, reduzieren, halbieren,
  stilisieren und Texturen zerdrücken
- die **Sandbox**: ein lokaler Server mit 3D-Viewer, der eine Pflanze mit echten
  Modellen laufen lässt, dazu der Lebenszyklus-Rechner
- die **Dokumentation** für Entwicklung und Server
- die **AR-Testumgebung** auf dem Grundgerüst des AR-Modul-Templates (`lib/`, `src/`,
  `npm run dev:ar`): die Pflanze der laufenden Sandbox am Telefon in AR, auf der
  Technik der Plattform-App, und die Komponente
  **`grain-shimmer`**: die körnige, glitzernde Oberfläche ist ein fester Teil des
  Looks der Pflanze (der Viewer der Sandbox nutzt denselben Shader)

Der Branch zweigt von `main` ab. Alle Features, Beispiele, Guides und Assets des
Templates, die die Pflanze nicht nutzt, sind entfernt. `grain-shimmer` ist das
einzige Template-Feature, das bleibt. Die Entwicklung bis hierher
liegt als Archiv in den Branches `ai-asset-tools` und `plant-sandbox`.

## Für den Admin: hier anfangen

1. **[`sandbox/docs/ADMIN-AUFGABEN.md`](sandbox/docs/ADMIN-AUFGABEN.md)**: was am
   Server zu tun ist, nach Priorität, mit Befehlen.
2. Der wichtigste Punkt zuerst: Laufen die GLB-Skripte auf dem Uberspace? Der
   Server hat glibc 2.17, die nativen Pakete der Bildbibliothek `sharp` brauchen
   2.26. Getestet wird die WebAssembly-Variante von `sharp`. Scheitert sie, gibt es
   einen lokal getesteten Ausweichweg mit einem Platzhalter-Paket. Beides steht
   in den Admin-Aufgaben.
3. Was die AR-App vom Server bekommt (die Abfrage `plantNearby`):
   **[`sandbox/docs/SCHNITTSTELLEN.md`](sandbox/docs/SCHNITTSTELLEN.md)**.
4. Hintergrund und Begründungen: **[`sandbox/docs/TECHNISCHE-VORAUSSETZUNGEN.md`](sandbox/docs/TECHNISCHE-VORAUSSETZUNGEN.md)**
   (Skripte, Werkzeuge, nötige Dienste, Unterschiede zwischen Sandbox und Produkt,
   Pitfalls, Bottlenecks, ungetestete Funktionen).
5. Offene Punkte für die Server-Fassung: [`sandbox/SERVER-OFFENE-PUNKTE.md`](sandbox/SERVER-OFFENE-PUNKTE.md).

## Schnellstart

```bash
npm install
npm run sandbox                           # neuer Lauf: erst pflanzen, Viewer auf http://localhost:5180
npm run sandbox -- --values pflanzung.json   # denselben Lauf noch einmal (Datei aus der Pflanzszene)
npm run sandbox -- --ohne-pflanzen        # sofort mit den fünf Standardobjekten im Ring
npm run dev:ar                            # AR-Testszene am Telefon, pflanzt in die laufende Sandbox
npm run replay-export -- sandbox-runs/<Ordner>   # aufgezeichneten Lauf für die Wiedergabe-App aufbereiten
npm run dev:replay                        # Wiedergabe-App am Telefon, ohne Sandbox (build:replay → dist-replay/)
                                          # neue Objekte: http://localhost:5180/objekte.html
npm run sandbox -- --seed 12              # bestimmter Seed
npm run sandbox -- --speed echtzeit4      # viermal so schnell wie die echte Zeit
npm run sandbox -- --replay sandbox-runs/<Ordner>   # aufgezeichneten Lauf wieder abspielen
npm run lifecycle-page                    # Lebenszyklus-Rechner bauen (sandbox/lifecycle-page/)
npm run measure                           # Phasen über 10 Seeds messen, ohne Modelle
npm run typecheck                         # Typprüfung für alles
```

Läuft gerade eine Sandbox, braucht eine zweite einen anderen Port (`-- --port 5181`).
Jeder Lauf legt einen Ordner unter `sandbox-runs/` an (von Git ignoriert): Modelle,
Protokoll, Aufzeichnung. Die Startmodelle liegen in `sandbox/models/`, die Testfotos
(gemeinfreie Stadt- und Parkaufnahmen im Hochformat, Quellen in `QUELLEN.md`) in `sandbox/test-photos/`.
Ein neuer Lauf beginnt mit der **Pflanzszene**, im Viewer oder in der AR-Testszene,
je nachdem, wo zuerst gepflanzt wird. Sie wählt einen Seed von 0 bis 99 und
speichert eine Datei, mit der `--values` denselben Lauf noch einmal startet. Ablauf
und Regeln stehen im Leitfaden [`sandbox/docs/PFLANZMODUS.md`](sandbox/docs/PFLANZMODUS.md).

**Aufgeräumt am 07.12.2026:** Auf dem MacBook wurden in `sandbox-runs/` (in diesem
Worktree und im Haupt-Checkout `ar-module-template`) die Modelle der Läufe
(`<Lauf>/glb/`) und die Caches `fuse-cache/` und `copy-cache/` gelöscht, zusammen
rund 10 GB. Protokoll, Zustand und Fotos der Läufe sind noch da, abspielen mit
`--replay` lassen sich diese Läufe aber nicht mehr. Die Caches entstehen beim nächsten
Lauf neu. Details stehen in `sandbox-runs/LIESMICH-AUFGERAEUMT.md`.

Außerdem ausgelagert nach kDrive (`IdeaProjects-Auslagerung/`), nach `rclone check`
lokal gelöscht: `generated-assets/` aus dem Haupt-Checkout (Sloyd-Rohdownloads,
Ausgangsbilder, Entwicklungsstufen; zurückholen mit
`rclone copy kdrive:IdeaProjects-Auslagerung/ar-module-template/generated-assets generated-assets`).
Im geleerten Ordner liegt eine Notiz `LIESMICH-AUSGELAGERT.md`. Weitere Ordner
(`sandbox-replays/`, `sandbox-objects/`, `generated-assets/` dieses Worktrees und die
alten Projektordner in `augmented-bahnhofsviertel/`) folgen nach demselben Muster.
Die AR-Testszene (`npm run dev:ar`) erreicht die Sandbox über den Vite-Server
(`PLANT_SANDBOX=http://host:port`, sonst Port 5180) und zeigt danach die Pflanze
live über `GET /api/plant`, mit den Zeichnungen aus `GET /api/strokes`. Einrichten,
was sie zeigt und Fehlersuche: [`sandbox/docs/AR-TESTUMGEBUNG.md`](sandbox/docs/AR-TESTUMGEBUNG.md).

**Neue Objekte** entstehen auf http://localhost:5180/objekte.html (im Viewer oben
rechts „Neue Objekte“, auch beim Pflanzen; öffnet einen neuen Tab): Bild oder
Beschreibung und einen Namen eingeben, die Sandbox schickt beides an Sloyd
(`sloydFaces`, `sloydTexture`), reduziert das Ergebnis auf die Arbeitsfassung
(`originMaxTriangles`) und nimmt es in die Pflanzliste auf. Danach rechnet sie alle
Keimling-Varianten vor, nur wenn der Lauf gerade nichts rechnet. Läufe nehmen
ihre Keimlinge dann aus dem Cache (`sandbox-runs/copy-cache`), statt sie neu zu
rechnen. Alles liegt in
`sandbox-objects/` (von Git ignoriert). Die Sloyd-Zugangsdaten stehen in `.env.local`
(siehe `cross-feature-reference-docs/AI-ASSET-GENERATION-GUIDE.md`), oder man bekommt einen
**Zugangscode**: Dann gehen die Aufträge über den Sloyd-Vermittler (`proxy/`), der
den Schlüssel hält und die Objekte pro Code zählt. Wie Team und Workshop-Teilnehmer
die Sandbox auf dem eigenen Rechner einrichten, steht in
[`sandbox/docs/WORKSHOP.md`](sandbox/docs/WORKSHOP.md).

Im Viewer blendet **Vorschau** (Taste P, Esc beendet) Oberfläche, Markierungen und
Hilfslinien aus: dunkelgrauer Boden, der Eingesunkenes verdeckt, mit Horizont im Dunst.

## Was wo liegt

```
sandbox/
  sim/              Simulation: Regeln, Phasen, Zeitfaktor (reines TypeScript, ohne Abhängigkeiten)
  params.ts         alle Parameter mit Standardwerten
  scenarios/        Startobjekte, Szenario (Fotos, Zeichnungen, Kommentare, Besuche nach Zeitplan)
  runner/           führt die Jobs der Simulation mit den Skripten aus
  planting/         Pflanzszene (Regeln, Szene, Oberfläche) für Viewer und AR-Testszene
  objects/          neue Objekte: Sloyd, Arbeitsfassung, Katalog, Keimling-Varianten (Seite: viewer/objekte.html),
                    Zugang über Zugangscode oder eigenen Schlüssel (access.ts)
  render/           Darstellung für Viewer und AR-App: Fotoprojektion, Kommentarschrift, Zeichnungen als Röhren
  test-photos/      gemeinfreie Testfotos (Quellen in QUELLEN.md)
  server.ts         Sandbox-Server: Tempo, Protokoll, Aufzeichnung, Viewer
  viewer/           3D-Viewer im Browser (three.js)
  lifecycle-page/   Lebenszyklus-Rechner (dieselbe Simulation mit Zahlen statt Modellen)
  models/           die acht Startmodelle (aus Sloyd)
  docs/             Dokumentation der Pflanze
proxy/              Sloyd-Vermittler (Cloudflare Worker) mit Admin-Seite für die Zugangscodes
scripts/            Rechenschritte und Werkzeuge: glb-fuse, glb-reduce, glb-split, stylize-glb,
                    glb-texture-crush, jimp-image, sloyd-generate, glb-compression, compress-assets
src/, lib/          Grundgerüst des AR-Modul-Templates für den AR-Test: src/ArModule.vue ist die
                    AR-Testszene (pflanzen, dann die Pflanze live aus src/plant-live.ts),
                    src/ReplayModule.vue die Wiedergabe eines aufgezeichneten Laufs ohne Server,
                    src/a-frame-components/grain-shimmer.ts: der Körnungs-Look der Pflanze
guides/, examples/  Guide und Beispiel zu grain-shimmer
cross-feature-reference-docs/
                    Referenzen: Asset-Erzeugung und GLB-Werkzeuge, Komprimierung, Template-Grundgerüst
```

## Dokumentation

| Dokument | Inhalt |
| --- | --- |
| [`sandbox/docs/ADMIN-AUFGABEN.md`](sandbox/docs/ADMIN-AUFGABEN.md) | Aufgaben am Server nach Priorität |
| [`sandbox/docs/TECHNISCHE-VORAUSSETZUNGEN.md`](sandbox/docs/TECHNISCHE-VORAUSSETZUNGEN.md) | technische Referenz für Server und Plattform |
| [`sandbox/docs/SCHNITTSTELLEN.md`](sandbox/docs/SCHNITTSTELLEN.md) | was die AR-App vom Server bekommt, was der Rechendienst bekommt, mit Erklärung |
| [`sandbox/docs/PHASEN.md`](sandbox/docs/PHASEN.md) | die Phasen der Pflanze und was in ihnen passiert |
| [`sandbox/docs/ZEITMASSSTAB-UND-BOOSTS.md`](sandbox/docs/ZEITMASSSTAB-UND-BOOSTS.md) | Zeitfaktor und Time Boosts |
| [`sandbox/docs/PFLANZMODUS.md`](sandbox/docs/PFLANZMODUS.md) | Leitfaden zum Pflanzmodus: Ablauf, Regeln, Bedienung, Ausprobieren, Code |
| [`sandbox/docs/AR-TESTUMGEBUNG.md`](sandbox/docs/AR-TESTUMGEBUNG.md) | die Pflanze am Telefon in AR gegen die Sandbox: Einrichten, was sie zeigt, Nähe zur Plattform, Fallstricke, Fehlersuche |
| [`sandbox/docs/WORKSHOP.md`](sandbox/docs/WORKSHOP.md) | Anleitung für Team und Workshop: einrichten, Objekte erstellen, pflanzen; Zugangscodes und Sloyd-Vermittler |
| [`cross-feature-reference-docs/AI-ASSET-GENERATION-GUIDE.md`](cross-feature-reference-docs/AI-ASSET-GENERATION-GUIDE.md) | Sloyd und die GLB-Werkzeuge im Detail (englisch) |
| [`cross-feature-reference-docs/ASSET-COMPRESSION-GUIDE.md`](cross-feature-reference-docs/ASSET-COMPRESSION-GUIDE.md) | Komprimierung für die Auslieferung, nie doppelt komprimieren (englisch) |
| [`guides/GRAIN-SHIMMER-FEATURE-GUIDE.md`](guides/GRAIN-SHIMMER-FEATURE-GUIDE.md) | die Körnung der Pflanze: Attribute, Werte, Fallstricke (englisch) |
| [`cross-feature-reference-docs/AR-MODULE-TEMPLATE.md`](cross-feature-reference-docs/AR-MODULE-TEMPLATE.md) | Build, Vorschau und Host-Vertrag des Template-Grundgerüsts (englisch) |

Die Dokumente in `sandbox/docs/` gibt es auch online zum Kommentieren, die Links
stehen jeweils oben im Dokument.

## Wie es weitergeht

Drei Spuren laufen parallel:

1. **Feintuning** der Parameter in der Sandbox und im Lebenszyklus-Rechner, wie bisher.
2. **AR-Test auf Telefonen, lokal:** läuft. `npm run dev:ar` zeigt die Pflanze der
   laufenden Sandbox am Telefon in AR, mit `grain-shimmer`, Fotos, Kommentaren,
   Zeichnungen, Schatten und den Lichtern der Plattform
   ([AR-Testumgebung](sandbox/docs/AR-TESTUMGEBUNG.md)). `src/plant-live.ts` und
   `src/plant-view.ts` sind so gebaut, dass sie später in die Plattform-App wandern
   können (8frame 1.3.0, three r137, kein Vue). Ein aufgezeichneter Lauf lässt sich
   ohne Sandbox am Telefon abspielen und spulen (`npm run dev:replay`). Offen sind ein Test an einem echten Ort und freie Fotos und Kommentare.
3. **Server und Plattform, der Admin:** die Schritte aus
   [`ADMIN-AUFGABEN.md`](sandbox/docs/ADMIN-AUFGABEN.md).

Damit Spur 2 und 3 zusammenpassen, steht in [`SCHNITTSTELLEN.md`](sandbox/docs/SCHNITTSTELLEN.md)
fest, welche Daten die AR-App über eine Pflanze bekommt. Die Sandbox liefert diese Form
unter `/api/plant`, der Server später unter `plantNearby`.
