## Sequence diagram

```mermaid
sequenceDiagram
    actor Technician
    participant CoffeeMachine
    participant ControlUnit
    participant StorageUnit

    Technician      ->>+ CoffeeMachine : powerOn
    CoffeeMachine   ->>+ ControlUnit   : switchTo MainMenu
    ControlUnit    -->>- Technician    : "Write action:"   
```