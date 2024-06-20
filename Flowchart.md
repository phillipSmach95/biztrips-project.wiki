# Gennerell

```mermaid

flowchart LR
    subgraph ide1 [trip]
    direction TB
    A[neuen trip erfassen] -->|formular ausfüllen| B(Trip erstellen) 
    B --> 
    C[Meeting <br> hinzufügen] 
    -->|nein| E --> H
    C -->|ja| meeting
    end
    subgraph meeting
    direction LR
    Y[Meeting erfassen]  --> |formular ausfüllen| E --> J -->|ja| Y
    J -->|nein| H
    end
    J{weiteres <br> Hinzufügen}
    E(Speichen)
    H(end)

```
# CRUD

## Trip

```mermaid

flowchart LR
    subgraph ide1 [trip]
    direction TB
    a[Trip besteht] --> |ja| b{trip bearbeiten}
    b --> |bearbeiten| e[formular bearbeiten]
    e --> h[die daten in DB überschreiben]
    b --> |löschen| f[auf löschen button Clicken]
    f --> g[gesamter Trip in db <br> inklusive rev. meetings löschen]
    a -->|nein| c
    c[neuen trip erfassen] -->|formular ausfüllen| d(Trip auf DB erfassen) 
    d --> z[ende]
    g --> z
    h --> z
    end

```
## Trip

```mermaid

flowchart TB 
    subgraph ide1 [trip]
    direction TB
    a[Trip besteht] --> |ja| b{trip bearbeiten}
    b --> |bearbeiten| e[formular bearbeiten]
    e --> h[die daten in DB überschreiben]
    b --> |löschen| f[auf löschen button Clicken]
    f --> g[gesamter Trip in db <br> inklusive rev. meetings löschen]
    a -->|nein| c
    c[neuen trip erfassen] -->|formular ausfüllen| d(Trip auf DB erfassen)
    d --> l{meeting hinzufügen/bearbeiten}
   
    h --> l

    subgraph ide2 [meeting]
    direction TB
    l --> t[besteht] --> |ja| u[meeting wählen]
    u --> o
    t --> |nein| new[neues meeting erfassen] --> o[formular bearbeiten]
    o --> m[auf DB erfassen]
    o --> n[auf DB Updaten]
    o --> p[auf DB löschen]
    end
    l -->|nein| z[ende]
    m --> z
    n --> z
    p --> z
    end

   
```

