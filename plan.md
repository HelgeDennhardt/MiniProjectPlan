# Plan: Meilenstein 2 - Technisches Grundgeruest und Persistenz

## Ziel

Die App startet lokal im Browser ohne manuelle Vorarbeit. Projektdaten koennen als JSON-Datei
gespeichert und erneut geoeffnet werden. Eine lokale Zwischenpersistenz schuetzt laufende Arbeit
bei unerwartetem Schliessen von Browser oder Tab.

---

## Technische Entscheidungen

- UI-Framework: Svelte
- Sprache: TypeScript
- Build-Tool: Vite

---

## Weitere Entscheidungen

- Die App laeuft vollstaendig im Browser; es gibt keinen serverseitigen Prozess.
- Primaere Persistenz ist dateibasiert ueber die Browser-File-API.
  - Oeffnen: Projektdatei einlesen.
  - Speichern: Projekt als `.mpp.json` herunterladen.
- Zwischenpersistenz erfolgt ueber `localStorage`.
  - Beim Starten der Anwendung wird der letzte Projektstand des zuletzt bearbeiteten Projekts
    aus `localStorage` geladen und dargestellt.
  - Beim Oeffnen eines anderen Projekts wird gefragt, ob das aktuell geladene Projekt
    vorher gespeichert werden soll.
  - `localStorage` dient ausschliesslich als Schutz vor Datenverlust beim Schliessen
    von Browser oder Tab und ersetzt den dateibasierten Speicherfluss nicht.
- Dateiformat ist JSON.

---

## Datenmodell

```
Project
  id: string
  name: string
  vision: Vision
  notes: Note[]
  stories: Story[]
  iterations: Iteration[]

Vision
  text: string

Note
  id: string
  text: string

Story
  id: string
  title: string
  description: string
  status: "todo" | "work" | "done"
  priority: number
  iteration: string | null   // Iteration.id oder null

Iteration
  id: string
  name: string

BoardColumn
  id: "todo" | "work" | "done"
  label: string
```

---

## Geplante Projektstruktur

```
MiniProjectPlan/
  src/
    model/
      types.ts            <- Interfaces fuer Project, Vision, Note, Story, Iteration
    store/
      projectStore.ts     <- Svelte-Store fuer den In-Memory-Zustand
    persistence/
      filePersistence.ts  <- Oeffnen (FileReader) und Speichern (Blob-Download)
      localPersistence.ts <- localStorage lesen/schreiben
    lib/
      idFactory.ts        <- Hilfsfunktion zur ID-Erzeugung
    App.svelte            <- Einstiegspunkt der UI
    main.ts               <- Vite-Einstiegspunkt, App mounten
  index.html
  package.json
  tsconfig.json
  vite.config.ts
```

---

## Umsetzungsschritte

1. Vite-Svelte-TypeScript-Grundgeruest erstellen und Startpunkt lauffaehig machen.
2. Datenmodell in `src/model/types.ts` definieren.
3. Zentralen Projekt-Store in `src/store/projectStore.ts` anlegen.
4. Dateipersistenz in `src/persistence/filePersistence.ts` implementieren.
5. `localStorage`-Zwischenpersistenz in `src/persistence/localPersistence.ts` umsetzen.
6. Startlogik verdrahten:
   - Beim App-Start letzten lokalen Projektstand laden.
   - Beim Oeffnen eines anderen Projekts optionales Speichern des aktuellen Stands abfragen.
7. Minimal-UI fuer Laden/Speichern und Sichtbarkeit des geladenen Projektstands bereitstellen.
8. Akzeptanzpruefung fuer Meilenstein 2 manuell durchspielen.

---

## Akzeptanzpruefung (Checkliste)

- App startet lokal ohne manuelle Vorarbeit.
- Ein Projekt kann als Datei gespeichert werden.
- Eine gespeicherte Projektdatei kann erneut geoeffnet werden.
- Beim Neustart der App wird der letzte lokale Projektstand angezeigt.
- Beim Oeffnen eines anderen Projekts wird Speichern des aktuellen Projekts angeboten.
- `localStorage`-Stand und Dateistand bleiben nachvollziehbar und widerspruchsfrei.

