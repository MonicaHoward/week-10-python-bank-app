# Python Exercise: Abstraction with Multiple Account Types

In this extended exercise, you will build a **Banking System** that supports **multiple account types** using abstraction.

You will create:
- A general `CheckingAccount`
- A specialized `SavingsAccount`

---

## Problem Description

You will use an **abstract class** to define required banking operations, then implement:
- A **standard checking account**
- A **savings account with interest**

This demonstrates:
- **Abstraction** → enforcing required methods  
- **Inheritance** → sharing structure  
- **Polymorphism** → different behavior across account types  

---

## Instructions

### Step 1: Abstract Class

Define an abstract class `AccountInterface` with:
- `deposit(self, amount)`
- `withdraw(self, amount)`
- `check_balance(self)`

---

### Step 2: CheckingAccount Class

Create a class `CheckingAccount` that:
- Inherits from `AccountInterface`
- Implements all required methods
- Uses private attributes:
  - `__owner`
  - `__balance`

---

### Step 3: SavingsAccount Class

Create a class `SavingsAccount` that:
- Inherits from `CheckingAccount`
- Adds:
  - `interest_rate`
- Includes a new method:
  - `apply_interest(self)` → adds interest to the balance

---

### Step 4: Example Usage

- Create a `CheckingAccount` for `"Alice"` with 100
- Create a `SavingsAccount` for `"Bob"` with 1000 and 5% interest
- Perform:
  - Deposits
  - Withdrawals
  - Apply interest (for savings)
- Print balances after each step

---

## Code Template (Starter Code)

```python
from abc import ABC, abstractmethod

class AccountInterface(ABC):
    @abstractmethod
    def deposit(self, amount):
        pass

    @abstractmethod
    def withdraw(self, amount):
        pass

    @abstractmethod
    def check_balance(self):
        pass


class CheckingAccount(AccountInterface):
    def __init__(self, owner, initial_balance=0):
        pass

    def deposit(self, amount):
        pass

    def withdraw(self, amount):
        pass

    def check_balance(self):
        pass


class SavingsAccount(CheckingAccount):
    def __init__(self, owner, initial_balance=0, interest_rate=0.05):
        pass

    def apply_interest(self):
        pass


# Example usage:
account = CheckingAccount("Alice", 100)
savings = SavingsAccount("Bob", 1000, 0.05)

account.deposit(50)
account.withdraw(30)

savings.deposit(200)
savings.apply_interest()

print("Alice balance:", account.check_balance())
print("Bob balance:", savings.check_balance())