.
+-- sub-directory
|   +-- Layout.md    (title: Layout)
|   +-- Flowchart.md    (title: Flowchart)
|   +-- State-Diagram.md    (title: State Diagram)
|   +-- CRUD.md         (title: CRUD)
|   +-- sub-directory
|   |   +-- Postman-CRUD-Tests.md (title: Create)
+-- Home.md        (title: Home)

# Auftrag

Ausgehend von der Ausgangslage der biztrips Applikation und den Daten mit dem JSON server auf Port 3001
soll die Applikation umgesetzt werden:
1. Mindestens 3 use-cases wie z.B. :
- Mitarbeiter bearbeitet seine BT
    - Bearbeitet seine BT, Daten, Flüge Status
    - Trennung der View von der Logik React (Service Functions)
    - Backend: JSON Server
- Die Applikation muss in dem Sinne aufgebaut werden:
- Es hat BusinessTrips – Meetings – Flights, Employees, etc.
- Ihr könnt die use-cases selbst bestimmen

## Use Cases

1. ein Benutzer soll einen Bussness-Tripp erfassen, bearbeiten und löschen können
    1. die informationen werden über ein formular erstellt und bearbeitet
    1. beim löschen des tripps werden auch die dazugehörigen meetings mit gelöscht
        1. löschen im formular möglich
        1. löschen in der übersicht
1. auf einem Bussness-tripp sollen die anstehenden meetings erfasst werden können
    1. in einem trip können meetings über ein formular erstellt, bearbeitet und gelöscht werden.
        1. weiterleitung zum formular ist im bissness Trip
        1. ein meeting kann auch erstellt werden und dann einem bestehendem Trip zugewiesen werden.

1. der benutzer soll alle ausstehenden und vergangenen Bussness-Trips einsehen können
    1. tabelle mit vergangenen Bussness-Trips zur einsicht
    1. Tabelle mit beforstehenden Bussness-Trips und wenn nötig auch bearbeiten

