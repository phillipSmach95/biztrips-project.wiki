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