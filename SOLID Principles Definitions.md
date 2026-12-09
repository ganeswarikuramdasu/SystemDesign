
# SOLID Principles – Definitions

## What are SOLID Principles?

SOLID is an acronym for five fundamental object-oriented design principles introduced to improve software design by promoting maintainability, extensibility, flexibility, reusability, and loose coupling.

These principles help developers design software systems that are easier to understand, test, modify, and extend.

SOLID stands for:

1. Single Responsibility Principle (SRP)
2. Open/Closed Principle (OCP)
3. Liskov Substitution Principle (LSP)
4. Interface Segregation Principle (ISP)
5. Dependency Inversion Principle (DIP)

---

## 1. Single Responsibility Principle (SRP)

**Definition:**

A class should have only one reason to change.

A class should have a single, well-defined responsibility, meaning that all its methods and functionalities should be focused on one cohesive purpose.

**Example:**

In an e-commerce application, an Order class should handle order-related business logic. Database operations, email notifications, and invoice generation should be handled by separate classes.

---

## 2. Open/Closed Principle (OCP)

**Definition:**

Software entities such as classes, modules, and functions should be open for extension but closed for modification.

This means new functionality should be introduced by extending existing behavior rather than repeatedly modifying stable, existing code.

**Example:**

A payment system should support new payment methods such as UPI, Credit Card, and PayPal by introducing new implementations without modifying the existing payment processing logic.

---

## 3. Liskov Substitution Principle (LSP)

**Definition:**

Objects of a superclass should be replaceable with objects of its subclasses without altering the correctness or expected behavior of the program.

This means a subclass must honor the behavioral contract of its superclass and should not introduce unexpected behavior when used in place of the parent class.

**Example:**

If a Bird class defines a behavior that all birds can perform, a Penguin should not inherit an unsupported flying behavior. The inheritance hierarchy should be designed so that every subclass can correctly fulfill its parent's contract.

---

## 4. Interface Segregation Principle (ISP)

**Definition:**

Clients should not be forced to depend on interfaces they do not use.

Instead of creating large, general-purpose interfaces containing multiple unrelated methods, we should create smaller, specific interfaces that represent individual capabilities.

**Example:**

Instead of creating a single Printer interface containing print(), scan(), and fax() methods, we should create separate Printable, Scannable, and Faxable interfaces. A basic printer can then implement only Printable.

---

## 5. Dependency Inversion Principle (DIP)

**Definition:**

1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend on details. Details should depend on abstractions.

This means business logic should depend on interfaces or abstract classes rather than directly depending on concrete implementations.

**Example:**

An OrderService should depend on a NotificationService interface instead of directly depending on EmailService. EmailService, SmsService, and WhatsAppService can implement the same abstraction, allowing notification implementations to be changed without modifying the business logic.

---

## Quick Revision

| Principle | Definition to Remember |
|---|---|
| SRP | A class should have only one reason to change. |
| OCP | Software entities should be open for extension but closed for modification. |
| LSP | Objects of a superclass should be replaceable with objects of its subclasses without altering program correctness. |
| ISP | Clients should not be forced to depend on interfaces they do not use. |
| DIP | High-level modules should not depend on low-level modules; both should depend on abstractions. |
