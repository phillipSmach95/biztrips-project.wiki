# Entity Relations

Die Bezihungen der Entitäten müssten eingehalten werden wird aber Zeitlich knapp umzusetzten mit echter DB z.B. mysql oder Postgress einfacher umzusetzen.

## Beispiel

```mermaid

erDiagram
    Meeting }o--|| Trip:has

```
- Update neues Meeting hinzugefügt dann muss dies auch dem Trip hinzugefügt werden.
- Delete ein Trip wird gelöscht dann müssen auch die Meetings für diesen Trip gelöscht werden.