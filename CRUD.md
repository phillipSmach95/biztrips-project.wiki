# CRUD
---
## Trip

```mermaid

stateDiagram-v2 


    [*] --> Formular
    Formular --> Create
    Formular --> Read
    Formular --> Update
    Formular --> Delete
    Formular : Formular Valid
    s2 --> Read
    d --> Read

    state Create {

    [*] --> s2
    s2 --> s4: neue id = grösste id + 1
    s4 --> s5
    s5 --> [*]

    s2 : existierende ids abrufen
    s4 : neue id setzen
    s5 : werte in db speichern
    }
    state Read {

    [*] --> Tripid
    Tripid --> output
    output --> [*]

    Tripid : mit Id ermitteln
    output : daten ausgeben 
    }
    state Update {
        [*] --> u
        u --> s
        s --> [*] 

        u : anhand Id Updaten
        s : Daten Updaten 
    }
    state Delete {
        [*] --> d
        d --> f
        f --> de
        de --> [*] 
        d : Meetings mit Trippid (FK) ermitteln
        f : Meetings Löschen
        de : tripp löschen 
    }
```