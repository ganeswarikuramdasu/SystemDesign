
# SOLID Principles – Detailed Interview Definitions with Examples

## 1. Single Responsibility Principle (SRP)

**Definition:**

The Single Responsibility Principle states that a class should have only one reason to change. It means that a class should have one well-defined responsibility, and all its methods and functionalities should be closely related to that responsibility. A class should not handle multiple unrelated tasks because changes in one responsibility may affect other functionalities and make the code difficult to maintain, test, and modify. By separating different responsibilities into different classes, we achieve high cohesion and make the application easier to maintain and extend.

**Real-World Example – E-commerce Order Management:**

Consider an e-commerce application where an Order class handles order creation, price calculation, database operations, email notifications, and invoice generation. This design violates SRP because the class has multiple reasons to change. For example, if the database technology changes, we need to modify the Order class. If the email service changes, we need to modify the same class again. To follow SRP, we can separate these responsibilities into Order, OrderRepository, EmailService, and InvoiceGenerator classes. Each class now handles one specific responsibility, so changes in one functionality do not unnecessarily affect the others.

**Key Point:** One class should have one cohesive responsibility and one reason to change. It does not mean a class should contain only one method.

---

## 2. Open/Closed Principle (OCP)

**Definition:**

The Open/Closed Principle states that software entities such as classes, modules, and methods should be open for extension but closed for modification. This means that we should be able to introduce new functionality into an application without repeatedly modifying the existing, stable, and tested code. The main purpose of this principle is to reduce the risk of breaking existing functionality whenever new requirements are introduced. We can achieve this using abstractions such as interfaces and abstract classes, along with polymorphism and composition, so that new implementations can be added without changing the existing business logic.

**Real-World Example – Payment Processing System:**

Consider an e-commerce application that initially supports UPI and credit card payments. If we implement payment processing using multiple if-else conditions inside a single PaymentService class, adding a new payment method such as PayPal or Net Banking requires modifying the existing class. As the number of payment methods increases, the class becomes difficult to maintain and test. To follow OCP, we can create a Payment interface containing a pay() method and provide separate implementations such as UpiPayment, CardPayment, and PayPalPayment. The PaymentService can depend on the Payment abstraction and invoke its pay() method. Whenever a new payment method is introduced, we simply create another implementation without changing the existing payment processing logic.

**Key Point:** Add new functionality through extension rather than unnecessarily modifying existing, stable code.

---

## 3. Liskov Substitution Principle (LSP)

**Definition:**

The Liskov Substitution Principle states that objects of a superclass should be replaceable with objects of its subclasses without altering the correctness or expected behavior of the program. In other words, a subclass must properly fulfill the behavioral contract established by its superclass. It should not introduce unexpected restrictions, throw unsupported-operation exceptions for inherited behavior, or change the expected behavior of inherited methods. This principle helps us design correct inheritance hierarchies and ensures that polymorphism works reliably. A subclass should strengthen neither the preconditions nor weaken the postconditions of the parent class's methods.

**Real-World Example – Bird Inheritance:**

Consider a Bird superclass that contains eat() and fly() methods. We create Sparrow and Penguin subclasses. A Sparrow can correctly perform both eating and flying behaviors, but a Penguin cannot fly. If Penguin inherits the fly() method and throws an UnsupportedOperationException whenever it is called, it violates LSP because a Penguin object cannot correctly replace a Bird object wherever flying behavior is expected. To solve this, we should redesign the hierarchy by keeping common behavior such as eating in the Bird class and introducing a separate FlyingBird interface containing the fly() method. Sparrow can extend Bird and implement FlyingBird, whereas Penguin can extend Bird without implementing FlyingBird. This ensures that each subtype correctly supports the behavior promised by its abstraction.

**Key Point:** Inheritance should preserve behavioral correctness, not merely reuse code. A child class must be safely substitutable for its parent.

---

## 4. Interface Segregation Principle (ISP)

**Definition:**

The Interface Segregation Principle states that clients should not be forced to depend on interfaces they do not use. It means that instead of designing large interfaces containing multiple unrelated methods, we should divide them into smaller, cohesive, and specific interfaces based on the actual requirements of their implementing classes. When an interface contains unnecessary methods, implementing classes are forced to provide implementations for functionalities they may not support, resulting in unnecessary dependencies and sometimes unsupported-operation exceptions. By following ISP, we improve flexibility, reduce unnecessary coupling, and allow classes to implement only the capabilities they actually require.

**Real-World Example – Printer System:**

Consider a printer application where we have a Printer interface containing print(), scan(), and fax() methods. We create a BasicPrinter that supports only printing. However, because it implements the Printer interface, it is forced to implement scanning and faxing methods even though it does not support those operations. This violates ISP. To solve this, we can divide the large Printer interface into smaller interfaces such as Printable, Scannable, and Faxable. The BasicPrinter can implement only Printable, whereas an AdvancedPrinter can implement all three interfaces. This ensures that each class depends only on the functionality it actually needs.

**Key Point:** Design small, focused interfaces so that implementing classes are not forced to implement unnecessary methods.

---

## 5. Dependency Inversion Principle (DIP)

**Definition:**

The Dependency Inversion Principle states that high-level modules should not depend on low-level modules; both should depend on abstractions. It also states that abstractions should not depend on details; details should depend on abstractions. A high-level module represents important business logic, whereas a low-level module represents implementation details such as database access, email services, payment providers, or external APIs. If high-level business logic directly creates and depends on concrete low-level implementations, the application becomes tightly coupled, making it difficult to change implementations, perform unit testing, and extend functionality. To follow DIP, we introduce abstractions using interfaces or abstract classes, make concrete implementations depend on those abstractions, and inject the required implementation into the high-level module. This allows the business logic to remain independent of specific implementation details.

**Real-World Example – Order Notification System:**

Consider an e-commerce application where an OrderService is responsible for placing orders and sending notifications. Initially, OrderService directly creates an EmailService object and calls its sendEmail() method. This creates tight coupling because the business logic depends directly on a specific notification implementation. If the application later needs SMS or WhatsApp notifications, we must modify OrderService. To follow DIP, we can introduce a NotificationService interface containing a sendNotification() method. EmailService, SmsService, and WhatsAppService can implement this interface. Instead of creating a concrete notification object inside OrderService, we inject a NotificationService dependency through its constructor. Now OrderService depends only on the abstraction, and we can switch between different notification implementations without changing the business logic. In Spring Boot, the Spring IoC container can manage these implementations and inject the required dependency using Dependency Injection.

**Key Point:** High-level business logic should depend on abstractions rather than concrete implementation details.

---

# SOLID Principles – Interview Quick Revision

| Principle | Main Concept | Main Problem It Solves |
|---|---|---|
| SRP | One responsibility per class | Classes handling multiple unrelated responsibilities |
| OCP | Open for extension, closed for modification | Repeatedly modifying existing code for new features |
| LSP | Behavioral substitutability | Incorrect inheritance and broken polymorphism |
| ISP | Small and focused interfaces | Forcing classes to implement methods they do not need |
| DIP | Depend on abstractions | Tight coupling between business logic and implementations |

# How to Answer SOLID in an Interview

If the interviewer asks, "Can you explain SOLID principles?", start with:

" SOLID is a set of five fundamental object-oriented design principles that help us build maintainable, extensible, flexible, and loosely coupled software. It consists of Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion principles. These principles help us organize responsibilities properly, reduce unnecessary dependencies, and make applications easier to test and extend. Let me explain each principle with a practical example."

Then explain the five principles one by one using the examples above.

**Interview tip:** Understand the reasoning behind each example rather than memorizing every sentence. An interviewer may change the example or ask you to identify a violation in Java code, so you should be able to explain the same principle in a different situation.
