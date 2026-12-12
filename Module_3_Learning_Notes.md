# Module 03 – Object-Oriented Python | Learning Notes

## 1. Class and Object
A class is a blueprint used to create objects. An object is an instance of a class.
Example: `class Student:` defines a class; `student1 = Student()` creates an object.

## 2. Constructor
The `__init__()` method is called when an object is created. It initializes object attributes.
Example: `def __init__(self, name): self.name = name`

## 3. Methods
Methods are functions defined inside a class. They describe the actions an object can perform.

## 4. Encapsulation
Encapsulation groups data and related methods together. In Python, `_attribute` conventionally indicates internal use; properties can provide controlled access.

## 5. Inheritance
Inheritance lets a child class reuse and extend a parent class. Example: `class SavingsAccount(BankAccount):`

## 6. Polymorphism
Polymorphism means a common method or interface can have different behaviour for different object types.

## 7. Abstraction
Abstraction exposes essential operations and hides implementation details. Python's `abc` module provides `ABC` and `@abstractmethod`.

## 8. Banking System – Design
- BankAccount: stores account holder, balance and transactions.
- deposit(amount): adds a positive amount.
- withdraw(amount): withdraws only if the amount is positive and sufficient balance exists.
- show_transactions(): displays transaction history.
- SavingsBankAccount: inherits BankAccount and identifies the account type.

## Class Diagram (Mermaid)
```mermaid
classDiagram
    BankAccount <|-- SavingsBankAccount
    class BankAccount {
      +account_holder
      -_balance
      -_transactions
      +deposit(amount)
      +withdraw(amount)
      +show_transactions()
      +show_details()
    }
    class SavingsBankAccount {
      +account_type()
    }
```

## Conclusion
The project demonstrates classes, objects, constructors, methods, encapsulation, inheritance, polymorphism and abstraction through a simple educational banking simulation.

**Safety note:** This is a classroom demonstration only. It is not connected to a real bank and must not be used for real financial transactions or real customer data.
