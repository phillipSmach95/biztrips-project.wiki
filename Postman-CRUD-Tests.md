 
# Create
### Erstellen eines Meetings mit Id angegeben.
!["meeting_id"](post-new-meeting-with-id.png)
### Erstellen eines Meetings ohne angegebene Id.
!["meeting_no_id"](post-new-meeting-no-id.png)
### Erstellen eines Meetings mit fehlenden Daten.
!["post-omitting-data"](post-omitting-data.png)
# Read
### Ausgeben des Mitarbeiters mit Id 1.
![get-employee-id-1](get-employee-id-1.png)
### Alle Mitarbeiter Ausgeben
![get-employees](get-employees.png)
### Alle Meetings Ausgeben.
![get-meetings](get-meetings.png)
### Alle Trips Ausgeben.
![get-trips](get-trips.png)
# Update
## Put
Beim Put request wird das gesamte Object mit der angegebenen Id ersetzt. Somit werden die Alten daten gelöscht.

### Mitarbeiter mit Id 1 mit neuem Object ersetzt.
![alt text](put-employee-id-1.png)
### Mitarbeiter mit Id 1 mit neuem Object ersetzt.
![alt text](put-trip-id-1.png)
## Patch
Beim Patch werden beim object mit der angegebenen Id nur die mitgegebenen Daten ersetzt.

### Beim trip mit Id 1 nur den titel Aktualisieren.
![alt text](patch-trip-id-1.png)
# Delete
### Das meeting mit der Id 6 löschen.
![alt text](delete-meeting-id-6.png)