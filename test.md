```mermaid
stateDiagram
    [*] --> Available
    Available --> Scheduled
    Scheduled --> Confirmed
    Scheduled --> Cancelled
    Confirmed --> Completed
    Confirmed --> Cancelled
    Cancelled --> Available
    Completed --> [*]
```