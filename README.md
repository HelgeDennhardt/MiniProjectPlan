MiniProjectPlan
==================

# Produkt-Vision
Eine minimalistische, im Browser laufende Software zur effizienten Planung eigener Entwicklungsprojekte. Sie vereint Brainstorming, Projektvision, User Stories, inkrementelle Planung, Kanban-Board und Unterstützung für Test-Driven-Development. Das Tool soll fokussiert sein auf Einfachheit und schnelle Iteration.

# Leitlinien
- Erst Kern-Workflow, dann Komfort.
- Jede Stufe soll allein nutzbar sein.
- Kleine, testbare Schritte statt grossem Wurf.

# Im MVP enthalten

1. Projektmanagement
   - Es kann immer nur ein Projekt gleichzeitig geoeffnet sein.
   - Ein neues Projekt kann angelegt werden.
   - Ein bestehendes Projekt kann per Dateioeffnen eingelesen werden.
   - Ein geoeffnetes Projekt kann per Speichern wieder als Datei geschrieben werden.
   - Der Wechsel in ein anderes Projekt erfolgt durch Oeffnen einer anderen Projektdatei.

2. Projekt-Vision
   - Es gibt genau ein Vision-Textfeld pro Projekt.
   - Die Vision kann erstellt und bearbeitet werden.

3. Brainstorming
   - Ideen und Notizen koennen gesammelt, bearbeitet und entfernt werden.

4. User Stories
   - Stories koennen angelegt, bearbeitet und geloescht werden.
   - Basisfelder: Titel, Beschreibung, Status.

5. Iterations-Planung
   - Die vorhandenen Stories koennen priorisiert werden.
   - Eine Teilmenge der Stories kann fuer die naechste Produkt-Iteration ausgewaehlt werden.
   - Nur die ausgewaehlte Teilmenge geht in das Kanban-Board.

6. Kanban-Board
   - Spalten: Todo, Work, Done.
   - Stories der aktiven Iteration koennen zwischen den Spalten verschoben werden.
   - Der aktuelle Bearbeitungsstand ist direkt sichtbar.

7. Persistenz
   - Primaere Persistenz ist dateibasiert (Projektdatei oeffnen/speichern).
   - Zwischenpersistenz waehrend der Nutzung darf lokal erfolgen, wenn sie den Dateifluss nicht ersetzt.

# Nicht im MVP

- Multi-Projekt-Workspace mit mehreren gleichzeitig geoeffneten Projekten.
- Benutzer-Authentifizierung, Cloud-Sync und Team-Collaboration.
- Aufwandschaetzung (Story Points).
- Akzeptanzkriterien und TDD-Templates.
- Reporting/Analytics (z. B. Burndown-Charts).
- Anhange, Datei-Uploads und externe Integrationen.
- Versionierung, Branching oder Projekt-Historie.

# Kernfluss

```text
1. Projekt neu anlegen oder Projektdatei oeffnen
2. Vision erfassen oder aktualisieren
3. Brainstorming-Notizen erfassen
4. User Stories aus Vision/Notizen ableiten
5. Stories priorisieren und Iteration zusammenstellen
6. Iterations-Stories im Kanban-Board bearbeiten (Todo -> Work -> Done)
7. Projektstand als Datei speichern
```

# Vorschlag zur Persistenzentscheidung innerhalb des MVP

Primaer sollte die Anwendung den Projektstand ueber eine Projektdatei verwalten (Oeffnen/Speichern als verbindlicher Datenstand). Fuer laufende Eingaben zwischen zwei Speicheraktionen ist eine temporaere lokale Zwischenpersistenz sinnvoll, damit keine Arbeit verloren geht, falls der Tab unerwartet geschlossen wird. Diese Zwischenpersistenz sollte beim Oeffnen einer Projektdatei konsistent mit dem Dateistand behandelt werden und darf den Dateistand nicht stillschweigend ersetzen.
