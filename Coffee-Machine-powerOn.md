## Sequence diagram

```mermaid
sequenceDiagram
    actor Technician
    participant Machine as CoffeeMachine
    participant CPU as ControlUnit
    participant Storage as StorageUnit

    Technician      ->>+ CoffeeMachine : powerOn
    CoffeeMachine   ->>+ ControlUnit   : switchTo MainMenu
    ControlUnit    -->>- Technician    : "Write action:"   
```