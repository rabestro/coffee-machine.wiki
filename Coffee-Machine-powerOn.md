## Sequence diagram

```mermaid
sequenceDiagram
    actor Technician
    participant Machine as CoffeeMachine

    Technician      ->>+ CoffeeMachine : powerOn
    CoffeeMachine   ->>+ ControlUnit   : switchTo MainMenu
    ControlUnit    -->>- Technician    : "Write action:"   
```