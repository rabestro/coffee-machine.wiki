If a user wants to buy some coffee, the input is `"buy"`. 

If the user writes "buy" then they must choose one of three types of coffee that the coffee machine can make: espresso, latte, or cappuccino.
* For one espresso, the coffee machine needs 250 ml of water and 16 g of coffee beans. It costs $4.
* For a latte, the coffee machine needs 350 ml of water, 75 ml of milk, and 20 g of coffee beans. It costs $7.
* And for a cappuccino, the coffee machine needs 200 ml of water, 100 ml of milk, and 12 g of coffee beans. It costs $6.

Do not forget that you can be out of resources for making coffee. If the coffee machine doesn't have enough resources to make coffee, the program should output a message that says it can't make a cup of coffee and state what is missing.

If the user types `"buy"` to buy a cup of coffee and then changes his mind, they should be able to type `"back"` to return to the main cycle.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Customer
    participant CM as CoffeeMachine
    participant CU as ControlUnit
    participant SU as StorageUnit

    User ->> CM     : buy
    CM  ->>+ CU     : process buy
    CU -->>- User   : What do you want to buy?
    User ->> CM     : 3 - cappuccino
    CM  ->>+ CU     : process 3
    CU  ->>+ SU     : allocateResources Cappuccino
    opt not enough resources
        SU -->> CU : NotEnoughResourcesException
    end
    alt enough resources
        CU -->> User: making you coffee!
    else some resources are missing
        CU -->> User: Sorry, not enough resources
    end
    deactivate CU
```

## Example

The coffee machine should have the same initial resources as in the example (400 ml of water, 540 ml of milk, 120 g of coffee beans, 9 disposable cups, and $550 in cash).

The greater-than symbol followed by a space (> ) represents the user input. Note that it's not part of the input.

```
Write action (buy, fill, take, remaining, exit): 
> remaining

The coffee machine has:
400 ml of water
540 ml of milk
120 g of coffee beans
9 disposable cups
$550 of money

Write action (buy, fill, take, remaining, exit): 
> buy

What do you want to buy? 1 - espresso, 2 - latte, 3 - cappuccino, back - to main menu: 
> 2
I have enough resources, making you a coffee!

Write action (buy, fill, take, remaining, exit): 
> remaining

The coffee machine has:
50 ml of water
465 ml of milk
100 g of coffee beans
8 disposable cups
$557 of money

Write action (buy, fill, take, remaining, exit): 
> buy

What do you want to buy? 1 - espresso, 2 - latte, 3 - cappuccino, back - to main menu: 
> 2
Sorry, not enough water!
```

