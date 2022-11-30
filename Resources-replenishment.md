# Coffee machine resources replenishment

## Objectives
If a special worker thinks that it is time to fill out all the supplies for the coffee machine, the input line will be "fill". When the user writes "fill", the program should ask them how much water, milk, and coffee and how many disposable cups they want to add to the coffee machine.

## Sequence Diagram

```mermaid
sequenceDiagram
    actor Technician 
    participant CoffeeMachine
    participant ControlUnit
    link ControlUnit: source code @ https://github.com/rabestro/coffee-machine/blob/main/src/main/kotlin/lv/id/jc/machine/unit/impl/ControlBlock.kt
    
    participant StorageUnit
    link StorageUnit: source code @ https://github.com/rabestro/coffee-machine/blob/main/src/main/kotlin/lv/id/jc/machine/unit/StorageUnit.kt
    
    % ControlUnit-->>CoffeeMachine: Write action
    Technician ->> CoffeeMachine: fill
    CoffeeMachine->>+ControlUnit: process "fill"
    ControlUnit-->>-Technician: How many ml of water?
    Technician ->> CoffeeMachine: 5000
    CoffeeMachine->>+ControlUnit: process 5000
    ControlUnit->>+StorageUnit: fill Water, 5000
    ControlUnit-->>-Technician: How many ml of milk?
    Technician ->> CoffeeMachine: 3000
    CoffeeMachine->>+ControlUnit: process 3000
    ControlUnit->>+StorageUnit: fill Milk, 3000
    ControlUnit-->>-Technician: How many grams of coffee beans?

Technician ->> CoffeeMachine: 1275

    CoffeeMachine->>+ControlUnit: process 1275
    ControlUnit->>+StorageUnit: fill CoffeeBeans, 1275
    ControlUnit-->>-Technician: How many disposable cups?

Technician ->> CoffeeMachine: 30

    CoffeeMachine->>+ControlUnit: process 30
    ControlUnit->>+StorageUnit: fill DisposableCaps, 30
    ControlUnit-->> Technician: Write action
```

### Example
```
Write action (buy, fill, take): 
> fill
Write how many ml of water you want to add: 
> 2000
Write how many ml of milk you want to add: 
> 500
Write how many grams of coffee beans you want to add: 
> 100
Write how many disposable cups you want to add: 
> 10
```
