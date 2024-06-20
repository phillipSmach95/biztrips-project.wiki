# Datenbank aufbau

```ts

interface Trips  {
      id: int
      title: string,
      description: string,
      startTrip: int[],
      "endTrip": int[],
      "paticipants": int[],
      "meetings": Meeting[],
      }
interface Meeting {
          id: int,
          title: string,
          description: string
        }
    
interface Employee
    {
      id: int,
      name: string,
      emergencyContact: string
    }
  

```
