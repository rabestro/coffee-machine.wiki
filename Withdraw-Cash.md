## Sequence Diagram

```mermaid
sequenceDiagram
    actor Collector
    participant CoffeeMachine
    participant ControlUnit
    participant StorageUnit

    Collector       ->>   CoffeeMachine : take
    CoffeeMachine   ->>+  ControlUnit   : process take
    ControlUnit     ->>+  StorageUnit   : volume Cash
    StorageUnit     -->>- ControlUnit   : $900
    ControlUnit     ->>+  StorageUnit   : withdrawCash
    ControlUnit     ->>-  Collector     : I gave you $900  
```