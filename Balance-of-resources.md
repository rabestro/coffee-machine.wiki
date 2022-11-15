## Sequence diagram

```mermaid
sequenceDiagram
    actor Technician
    participant CoffeeMachine
    participant ControlUnit
    participant StorageUnit

   % ControlUnit    -->>   Technician        : Write action
    Technician      ->>   CoffeeMachine     : remaining
    CoffeeMachine  ->>   ControlUnit       : process remaining
    activate ControlUnit
    loop Resources
        ControlUnit ->>+ StorageUnit:  volume resource
        StorageUnit -->>- ControlUnit:  Int
    end
    ControlUnit    -->>   Technician        : “The coffee machine has…”
    deactivate ControlUnit
    
```