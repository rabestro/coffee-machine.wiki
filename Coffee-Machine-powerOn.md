# Description

Immediately after creation, the coffee machine and the control unit are non-working. When turned on, the control unit should switch to the primary menu mode with a prompt on display.

## Sequence diagram

```mermaid
sequenceDiagram
    actor Technician
    participant CoffeeMachine
    participant ControlUnit
    % participant StorageUnit

    Technician       ->> CoffeeMachine : powerOn
    CoffeeMachine   ->>+ ControlUnit: powerOn

    ControlUnit   ->> ControlUnit   : switchTo MainMenu
    ControlUnit    -->>- Technician    : "Write action:"   
```

## Note

Your coffee machine should have the same initial resources as in the example (400 ml of water, 540 ml of milk, 120 g of coffee beans, 9 disposable cups, $550 in cash).

## Example

The greater-than symbol followed by a space (> ) represents the user input. Note that it's not part of the input.

```text
Write action (buy, fill, take, remaining, exit):
> remaining

The coffee machine has:
400 ml of water
540 ml of milk
120 g of coffee beans
9 disposable cups
$550 of money
```