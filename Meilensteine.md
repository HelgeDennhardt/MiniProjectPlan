# Meilensteine fuer MiniProjectPlan

## Meilenstein 1 - MVP festlegen
**Zu tun:**
- Ziel des Tools in 1-2 Saetzen festhalten.
- Klar abgrenzen, was nicht zum MVP gehoert.
- Kernfluss definieren: Idee -> Vision -> Story -> Iterationsplanung -> Board.
- Dateibasiertes Projektmodell festlegen (ein Projekt gleichzeitig, Oeffnen/Speichern).

**Erreicht wenn:**
- Die MVP-Grenzen sind eindeutig dokumentiert.
- Der Kernfluss inkl. Iterationsplanung ist eindeutig dokumentiert.
- Die Persistenzstrategie (Projektdatei als primaere Quelle) ist dokumentiert.

## Meilenstein 2 - Technisches Grundgeruest und Persistenz
**Zu tun:**
- Projektstruktur und App-Startpunkt anlegen.
- Schlankes Datenmodell fuer `Project`, `Vision`, `Story`, `Iteration` und `BoardColumn` festlegen.
- Dateibasiertes Oeffnen/Speichern von Projektstaenden umsetzen.
- Optionale lokale Zwischenpersistenz fuer laufende Eingaben festlegen und umsetzen.

**Erreicht wenn:**
- Die App laeuft lokal ohne manuelle Vorarbeit.
- Projektdaten koennen als Datei gespeichert und erneut geoeffnet werden.
- Optional zwischengespeicherte lokale Daten verhalten sich konsistent zum Dateistand.

## Meilenstein 3 - Projekt, Vision und Brainstorming
**Zu tun:**
- Projekt anlegen und benennen.
- Projektvision speichern.
- Brainstorming-Notizen oder Ideen sammeln.

**Erreicht wenn:**
- Ein Projekt mit Vision und Notizen dauerhaft vorhanden ist.
- Der Einstiegspunkt fuer die weitere Planung ist in der App erfassbar.

## Meilenstein 4 - User-Stories verwalten
**Zu tun:**
- Stories anlegen, bearbeiten und loeschen.
- Wichtige Felder festlegen: Titel, Beschreibung, Status, Prioritaet.
- Stories so anzeigen, dass sie gut priorisiert und fuer Iterationen ausgewaehlt werden koennen.

**Erreicht wenn:**
- Erste Stories lassen sich ohne Umwege pflegen.
- Die Story-Liste taugt als belastbare Planungsbasis fuer die Iterationsplanung.

## Meilenstein 5 - Iterationsplanung
**Zu tun:**
- Stories priorisierbar machen.
- Eine Teilmenge fuer die naechste Produkt-Iteration auswaehlbar machen.
- Klar markieren, welche Stories in die aktive Iteration uebernommen sind.

**Erreicht wenn:**
- Klar ist, welche Stories als Naechstes umgesetzt werden.
- Die aktive Iteration ist direkt aus dem Tool ablesbar.

## Meilenstein 6 - Kanban-Board
**Zu tun:**
- Ein Board mit klaren Spalten aufbauen: Todo, Work, Done.
- Nur Stories der aktiven Iteration im Board fuehren.
- Stories zwischen den Spalten verschieben.
- Den aktuellen Arbeitsstand auf einen Blick sichtbar machen.

**Erreicht wenn:**
- Der Status einer Iterations-Story ist sofort erkennbar.
- Der Weg von Todo bis Done laeuft direkt in der App.

## Meilenstein 7 - TDD-Unterstuetzung und Stabilisierung
**Zu tun:**
- Akzeptanzkriterien pro Story erfassbar machen.
- Einfaches Template fuer Testideen hinterlegen.
- UI- und Ablaufprobleme beheben sowie eine kurze Nutzungsnotiz schreiben.

**Erreicht wenn:**
- Stories lassen sich in testbare Erwartungen uebersetzen.
- Das Tool ist im Alltag stabil und mit wenigen Schritten nutzbar.
