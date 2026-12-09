# UML Diagrams — System Design Notes

> These diagrams use **Mermaid**, which GitHub renders directly inside Markdown files.
> Open this file on GitHub to see the diagrams. You can also edit the Mermaid code blocks.

---

## 1. Class diagram — basic class structure

A class diagram shows a class, its attributes (data members), and its methods (member functions).

```mermaid
classDiagram
    class Car {
        -String brand
        -String model
        -Engine engine
        +startEngine() void
        +stopEngine() void
        +accelerate() void
        +brake() void
    }

    note for Car "Visibility: + public, - private, # protected, ~ package/default"
```

### Class notation

- **Top section:** Class name
- **Middle section:** Attributes / data members
- **Bottom section:** Methods / member functions
- `+` public
- `-` private
- `#` protected
- `~` package/default

---

## 2. Abstract class

An abstract class cannot be instantiated directly. It can contain abstract methods that child classes implement.

```mermaid
classDiagram
    class Vehicle {
        <<abstract>>
        #String registrationNumber
        +start() void
        +move()* void
    }

    class Car {
        +move() void
    }

    Vehicle <|-- Car
```

---

## 3. Generic class

A generic class uses a type parameter so that it can work with different data types.

```mermaid
classDiagram
    class Box~T~ {
        -T value
        +setValue(value T) void
        +getValue() T
    }
```

---

## 4. Class relationships

### Association

A general relationship between two classes. The objects are connected or know about each other.

```mermaid
classDiagram
    Person -- House : association
```

### Inheritance

An **is-a** relationship. A child class inherits accessible members from its parent class.

```mermaid
classDiagram
    class Animal {
        +eat() void
    }
    class Dog {
        +bark() void
    }
    class Cat {
        +meow() void
    }
    class Human {
        +think() void
    }

    Animal <|-- Dog
    Animal <|-- Cat
    Animal <|-- Human
```

### Aggregation

A weak **has-a** relationship. The contained object can exist independently of the container.

```mermaid
classDiagram
    class Team
    class Player
    Team o-- Player : has players
```

### Composition

A strong **has-a** relationship. The part is treated as belonging to the whole's lifecycle.

```mermaid
classDiagram
    class Car
    class Engine
    Car *-- Engine : contains
```

### Relationship symbols at a glance

| Relationship | Mermaid notation | Meaning |
|---|---|---|
| Association | `A -- B` | General connection |
| Inheritance | `Parent <\|-- Child` | Is-a |
| Aggregation | `Whole o-- Part` | Weak has-a |
| Composition | `Whole *-- Part` | Strong has-a |

---

## 5. Inheritance — parent and child classes

Example structure: class `B` inherits from class `A`.

```mermaid
classDiagram
    class A {
        +method1() void
    }
    class B {
        +method2() void
    }

    A <|-- B
```

- `A` is the parent / base class.
- `B` is the child / derived class.
- `B` inherits accessible members of `A` and can define its own methods.

---

## 6. Composition — example structure

An order contains one or more order items and a payment.

```mermaid
classDiagram
    class Order
    class OrderItem
    class Product
    class Payment

    Order *-- "1..*" OrderItem : contains
    OrderItem --> Product : refers to
    Order *-- "1" Payment : contains
```

---

## 7. Sequence diagram — basic notation

A sequence diagram shows how participants / objects communicate over time. Read it from top to bottom.

```mermaid
sequenceDiagram
    actor User
    participant A
    participant B
    participant C

    User->>A: Synchronous call
    activate A
    A->>B: Call method()
    activate B
    B-->>A: Return value
    deactivate B
    A-)C: Asynchronous message
    A-->>User: Response
    deactivate A
```

### Main components

- **Participant / object:** Appears at the top.
- **Lifeline:** Vertical dashed line below a participant.
- **Activation:** Shows when a participant is executing.
- **Message:** Arrow showing communication.
- **Return message:** Dashed arrow returning a result.
- **Synchronous message:** Caller waits for the operation to complete.
- **Asynchronous message:** Caller does not wait for the operation to complete.

---

## 8. Sequence diagram — object creation and destruction

```mermaid
sequenceDiagram
    participant Client
    participant Service
    participant NewObject

    Client->>Service: request()
    activate Service
    create participant NewObject
    Service->>NewObject: create / initialize
    activate NewObject
    NewObject-->>Service: ready
    deactivate NewObject
    Service-->>Client: response
    deactivate Service

    Client->>NewObject: use()
    destroy NewObject
```

---

## 9. Sequence diagram — combined fragments

Combined fragments represent conditions and repetition.

```mermaid
sequenceDiagram
    actor User
    participant ATM
    participant Bank

    User->>ATM: Enter PIN
    ATM->>Bank: Verify PIN
    Bank-->>ATM: Verification result

    alt PIN is valid
        User->>ATM: Enter amount
        ATM->>Bank: Check balance
        Bank-->>ATM: Balance status
        opt Sufficient balance
            ATM-->>User: Dispense cash
        end
    else PIN is invalid
        ATM-->>User: Show error
    end

    loop While user continues
        User->>ATM: Next operation
        ATM-->>User: Operation result
    end
```

| Fragment | Meaning | Programming equivalent |
|---|---|---|
| `alt` | Alternative branches | `if / else` |
| `opt` | Optional interaction | `if` |
| `loop` | Repeated interaction | `for / while` |

---

## 10. ATM withdrawal — complete sequence diagram

This example follows the ATM transaction flow from the handwritten notes: card and PIN verification, amount entry, account check, and cash dispensing.

```mermaid
sequenceDiagram
    actor User
    participant ATM
    participant Transaction
    participant Account
    participant CashDispenser

    User->>ATM: Insert card
    activate ATM
    ATM-->>User: Ask for PIN
    User->>ATM: Enter PIN

    ATM->>Transaction: verifyPin(PIN)
    activate Transaction
    Transaction->>Account: verifyAccount(PIN)
    activate Account
    Account-->>Transaction: PIN status
    deactivate Account
    Transaction-->>ATM: Verification result
    deactivate Transaction

    alt PIN is valid
        ATM-->>User: Ask for amount
        User->>ATM: Enter amount

        ATM->>Transaction: withdraw(amount, accountNo)
        activate Transaction

        Transaction->>Account: checkAmount(amount)
        activate Account
        Account-->>Transaction: Balance status
        deactivate Account

        alt Sufficient balance
            Transaction->>Account: debit(amount)
            activate Account
            Account-->>Transaction: Debit successful
            deactivate Account

            Transaction->>CashDispenser: dispenseCash(amount)
            activate CashDispenser
            CashDispenser-->>Transaction: Cash dispensed
            deactivate CashDispenser

            Transaction-->>ATM: Transaction successful
            ATM-->>User: Return card and cash
        else Insufficient balance
            Transaction-->>ATM: Transaction failed
            ATM-->>User: Show insufficient balance
        end

        deactivate Transaction
    else PIN is invalid
        ATM-->>User: Show invalid PIN
    end

    deactivate ATM
```

---

## Quick revision

- **Class diagram:** Static structure of classes, attributes, methods, and relationships.
- **Sequence diagram:** Interaction between participants over time.
- **Inheritance:** Is-a relationship.
- **Association:** General relationship.
- **Aggregation:** Weak has-a relationship.
- **Composition:** Strong has-a relationship.
- **`alt`:** Alternative paths.
- **`opt`:** Optional path.
- **`loop`:** Repeated interaction.

> Tip: On GitHub, use the **Preview** tab while editing this Markdown file. GitHub automatically renders supported Mermaid code blocks.
