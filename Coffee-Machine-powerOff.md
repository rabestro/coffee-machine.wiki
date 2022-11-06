## Objective

Write a program that will work endlessly to make coffee for all interested persons until the shutdown signal is given.

## Sequence diagram

```mermaid
sequenceDiagram
    actor Technician
    participant CoffeeMachine
    participant ControlUnit
    participant StorageUnit

    ControlUnit    -->>   Technician        : Write action:
    Technician      ->>   CoffeeMachine     : exit
    CoffeeMachine  ->>+   ControlUnit       : process exit
    ControlUnit    ->>-   ControlUnit       : switchTo ControlState.Shutdown

```