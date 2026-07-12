# Meilensteine fuer MiniProjectPlan

## Ausgangspunkt
Die `README.md` beschreibt die Produkt-Vision bereits knapp genug. Diese Datei soll deshalb vor allem den MVP eingrenzen und die naechsten Schritte in eine gute Reihenfolge bringen.

## Leitlinien
- Erst Kern-Workflow, dann Komfort.
- Jede Stufe soll allein nutzbar sein.
- Kleine, testbare Schritte statt grossem Wurf.

## Meilenstein 1 - MVP festlegen
**Zu tun:**
- Ziel des Tools in 1-2 Saetzen festhalten.
- Klar abgrenzen, was nicht zum MVP gehoert.
- Kernfluss definieren: Idee -> Vision -> Story -> Board.

**Erreicht wenn:**
- Die MVP-Grenzen sind eindeutig dokumentiert.
- Die Reihenfolge der ersten Umsetzungsschritte ist klar.

## Meilenstein 2 - Technisches Grundgeruest und Persistenz
**Zu tun:**
- Projektstruktur und App-Startpunkt anlegen.
- Schlankes Datenmodell fuer `Project`, `Vision`, `Story` und `BoardColumn` festlegen.
- Lokale Persistenz festlegen und umsetzen, z. B. mit `localStorage` oder `IndexedDB`.

**Erreicht wenn:**
- Die App laeuft lokal ohne manuelle Vorarbeit.
- Daten bleiben nach Neuladen erhalten und sind weiter bearbeitbar.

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
- Stories so anzeigen, dass sie gut sortiert und bewertet werden koennen.

**Erreicht wenn:**
- Erste Stories lassen sich ohne Umwege pflegen.
- Die Story-Liste taugt als belastbare Planungsbasis.

## Meilenstein 5 - Kanban-Board
**Zu tun:**
- Ein Board mit klaren Spalten aufbauen: Backlog, In Progress, Testing, Done.
- Stories zwischen den Spalten verschieben.
- Den aktuellen Arbeitsstand auf einen Blick sichtbar machen.

**Erreicht wenn:**
- Der Status einer Story ist sofort erkennbar.
- Der Weg von offen bis erledigt laeuft direkt in der App.

## Meilenstein 6 - Inkrementelle Planung und Priorisierung
**Zu tun:**
- Stories priorisierbar machen.
- Naechste sinnvolle Schritte hervorheben.
- Optional eine grobe Aufwandschaetzung pro Story erfassen.

**Erreicht wenn:**
- Klar ist, was als Naechstes umgesetzt werden soll.
- Die naechsten Arbeitsschritte sind direkt aus dem Tool ablesbar.

## Meilenstein 7 - TDD-Unterstuetzung und Stabilisierung
**Zu tun:**
- Akzeptanzkriterien pro Story erfassbar machen.
- Einfaches Template fuer Testideen hinterlegen.
- UI- und Ablaufprobleme beheben sowie eine kurze Nutzungsnotiz schreiben.

**Erreicht wenn:**
- Stories lassen sich in testbare Erwartungen uebersetzen.
- Das Tool ist im Alltag stabil und mit wenigen Schritten nutzbar.
