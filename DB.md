# Datenbank aufbau
---

```ts

interface Trips  {
      id: int
      title: string,
      description: string,
      startTrip: int[],
      endTrip: int[],
      paticipants: int[],
      meetings: int[],
      }
interface Meeting {
          id: int,
          title: string,
          description: string,
          tripId: int
        }
    
interface Employee
    {
      id: int,
      name: string,
      emergencyContact: string
    }
  

```
