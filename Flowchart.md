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
    z[ende]
   
    end

```
