
# SOLID Principles in Java

## 1. What are SOLID Principles?

SOLID is a set of five fundamental object-oriented design principles that help developers write clean, maintainable, flexible, reusable, and scalable software.

These principles were introduced to improve software design and reduce problems caused by tightly coupled and poorly structured code.

SOLID stands for:

1. **S — Single Responsibility Principle (SRP)**
2. **O — Open/Closed Principle (OCP)**
3. **L — Liskov Substitution Principle (LSP)**
4. **I — Interface Segregation Principle (ISP)**
5. **D — Dependency Inversion Principle (DIP)**

### Why do we need SOLID principles?

Without SOLID principles, software can develop several problems:

- Difficult to maintain and understand.
- Changes in one class can affect many other classes.
- Difficult to add new features.
- Code becomes tightly coupled.
- Difficult to write unit tests.
- Duplicate code increases.
- Small changes may break existing functionality.
- Classes and interfaces become unnecessarily large.

### Benefits of SOLID Principles

- Maintainability: Code becomes easier to modify and maintain.
- Extensibility: New functionality can be added with fewer changes to existing code.
- Reusability: Components can be reused in different parts of an application.
- Testability: Individual classes can be tested independently.
- Loose Coupling: Classes depend less on concrete implementations.
- High Cohesion: Each class focuses on a well-defined responsibility.

---

# 2. Single Responsibility Principle (SRP)

## Definition

A class should have only one responsibility and one reason to change.

In simple words, a class should perform one well-defined job instead of handling multiple unrelated responsibilities.

### Simple Real-World Example

Consider a restaurant.

- Chef prepares food.
- Cashier handles payments.
- Delivery person delivers food.

If one person handles cooking, billing, and delivery, changing one responsibility may affect the others.

Similarly, in software, we should separate unrelated responsibilities into different classes.

## Detailed Explanation

Suppose we are developing an e-commerce application.

An Order class might handle:

1. Creating an order.
2. Calculating the total amount.
3. Saving order details into a database.
4. Sending confirmation emails.
5. Generating invoices.

This design violates SRP because the class has multiple responsibilities.

If the database implementation changes, we modify the Order class.

If the email provider changes, we modify the Order class again.

If invoice generation changes, we modify the same class.

This makes the class difficult to maintain.

### Problematic Code (Violating SRP)

```java
class Order {

    public void calculateTotal() {
        System.out.println("Calculating order total");
    }

    public void saveToDatabase() {
        System.out.println("Saving order to database");
    }

    public void sendEmail() {
        System.out.println("Sending confirmation email");
    }

    public void generateInvoice() {
        System.out.println("Generating invoice");
    }
}
```

### Problems in This Code

- The class handles multiple responsibilities.
- Changes in different features affect the same class.
- Difficult to maintain and test independently.
- The class becomes unnecessarily large.
- It violates the Single Responsibility Principle.

### Improved Code (Following SRP)

```java
class Order {

    public void calculateTotal() {
        System.out.println("Calculating order total");
    }
}

class OrderRepository {

    public void save(Order order) {
        System.out.println("Saving order to database");
    }
}

class EmailService {

    public void sendEmail() {
        System.out.println("Sending confirmation email");
    }
}

class InvoiceGenerator {

    public void generateInvoice() {
        System.out.println("Generating invoice");
    }
}
```

### Explanation

Now each class has one well-defined responsibility.

- Order: Handles order-related business data and behavior.
- OrderRepository: Handles database persistence.
- EmailService: Handles email communication.
- InvoiceGenerator: Handles invoice generation.

If email functionality changes, we only modify EmailService.

If database functionality changes, we only modify OrderRepository.

Therefore, each class has a focused responsibility.

### Important Interview Point

SRP does not mean a class should contain only one method.

A class can contain multiple methods as long as they belong to the same responsibility.

---

# 3. Open/Closed Principle (OCP)

## Definition

Software entities such as classes, modules, and functions should be open for extension but closed for modification.

In simple words, we should be able to add new functionality without unnecessarily modifying existing, tested code.

### Simple Real-World Example

Consider a payment application that supports:

- Credit Card.
- UPI.
- PayPal.

Later, we want to introduce Net Banking.

A good design should allow us to add Net Banking without modifying the existing payment processing logic.

This is the idea behind OCP.

## Detailed Explanation

Suppose we create a PaymentService class that handles different payment methods using if-else conditions.

Whenever a new payment method is introduced, we must modify the existing class.

As the number of payment methods increases, the class becomes difficult to maintain.

### Problematic Code (Violating OCP)

```java
class PaymentService {

    public void pay(String paymentType) {

        if (paymentType.equals("UPI")) {
            System.out.println("Processing UPI payment");
        }

        else if (paymentType.equals("CARD")) {
            System.out.println("Processing Card payment");
        }

        else if (paymentType.equals("PAYPAL")) {
            System.out.println("Processing PayPal payment");
        }
    }
}
```

### Problems in This Code

- Every new payment method requires modifying PaymentService.
- The number of conditions keeps increasing.
- Existing code may break when new conditions are introduced.
- Testing becomes difficult.
- The class becomes tightly coupled to specific payment methods.

### Improved Code (Following OCP)

**Step 1: Create an abstraction**

```java
interface Payment {

    void pay();
}
```

**Step 2: Create different implementations**

```java
class UpiPayment implements Payment {

    public void pay() {
        System.out.println("Processing UPI payment");
    }
}

class CardPayment implements Payment {

    public void pay() {
        System.out.println("Processing Card payment");
    }
}

class PayPalPayment implements Payment {

    public void pay() {
        System.out.println("Processing PayPal payment");
    }
}
```

**Step 3: Create PaymentService**

```java
class PaymentService {

    public void processPayment(Payment payment) {

        payment.pay();
    }
}
```

**Step 4: Execute the application**

```java
public class Main {

    public static void main(String[] args) {

        PaymentService service = new PaymentService();

        Payment payment = new UpiPayment();

        service.processPayment(payment);
    }
}
```

### Adding a New Payment Method

Suppose we now want to support Net Banking.

We simply create another implementation:

```java
class NetBankingPayment implements Payment {

    public void pay() {
        System.out.println("Processing Net Banking payment");
    }
}
```

We do not need to modify PaymentService.

### Explanation

PaymentService depends on the Payment abstraction rather than individual payment implementations.

Every new payment method follows the same contract by implementing the Payment interface.

Therefore, we can extend the functionality without modifying the existing payment processing class.

### Important Interview Point

OCP does not mean that existing code can never be modified.

It means we should design software so that common future extensions can be implemented with minimal changes to stable, existing code.

---

# 4. Liskov Substitution Principle (LSP)

## Definition

Objects of a parent type should be replaceable with objects of its child types without changing the correctness or expected behavior of the program.

In simple words, a child class should be able to substitute its parent class without breaking the application.

### Simple Real-World Example

Consider a general Bird class.

All birds can eat, but not all birds can fly.

If we create a Bird class with an unconditional fly() method, a Penguin class inheriting Bird may not be able to correctly support that behavior.

A child class should not inherit behavior that violates the expected contract of its parent.

## Detailed Explanation

Suppose we have a Bird parent class containing:

- eat()
- fly()

We create two child classes:

- Sparrow
- Penguin

A Sparrow can eat and fly.

A Penguin can eat but cannot fly.

If Penguin inherits the fly() method and throws an exception, it violates LSP because the child class cannot correctly fulfill the behavior expected from its parent.

### Problematic Code (Violating LSP)

```java
class Bird {

    public void eat() {
        System.out.println("Bird is eating");
    }

    public void fly() {
        System.out.println("Bird is flying");
    }
}

class Sparrow extends Bird {

    public void fly() {
        System.out.println("Sparrow is flying");
    }
}

class Penguin extends Bird {

    public void fly() {
        throw new UnsupportedOperationException(
            "Penguins cannot fly"
        );
    }
}
```

### Problems in This Code

- Penguin inherits a behavior it cannot support.
- The child class violates the expected behavior of the parent.
- Code that works with Bird may fail when given a Penguin.
- The inheritance hierarchy is incorrectly designed.

### Improved Code (Following LSP)

We should separate general bird behavior from flying behavior.

**Step 1: Create a general Bird class**

```java
class Bird {

    public void eat() {
        System.out.println("Bird is eating");
    }
}
```

**Step 2: Create a FlyingBird interface**

```java
interface FlyingBird {

    void fly();
}
```

**Step 3: Implement the required behavior**

```java
class Sparrow extends Bird implements FlyingBird {

    public void fly() {
        System.out.println("Sparrow is flying");
    }
}

class Penguin extends Bird {

    public void swim() {
        System.out.println("Penguin is swimming");
    }
}
```

### Explanation

Now:

- Sparrow inherits the general Bird behavior and implements FlyingBird.
- Penguin inherits the general Bird behavior without being forced to fly.
- Both classes can be used wherever a Bird is expected.
- Only birds that support flying implement FlyingBird.

The design respects the expected behavior of each abstraction.

### Important Interview Point

LSP is not simply about avoiding exceptions.

It is about preserving the behavioral contract of the parent type.

A child class should not:

- Strengthen the preconditions of a parent method.
- Weaken the postconditions of a parent method.
- Break expected behavior.
- Introduce unexpected restrictions.

---

# 5. Interface Segregation Principle (ISP)

## Definition

Clients should not be forced to depend on interfaces that contain methods they do not use.

In simple words, instead of creating one large interface containing many unrelated methods, create smaller and more specific interfaces.

### Simple Real-World Example

Consider a printer system.

A basic printer supports:

- Printing.

An advanced printer supports:

- Printing.
- Scanning.
- Faxing.

If we create one interface containing all three operations, a basic printer must implement methods it does not support.

Instead, we should create separate interfaces for each capability.

## Detailed Explanation

Suppose we create a Printer interface containing:

- print()
- scan()
- fax()

A BasicPrinter only supports printing.

However, because it implements Printer, it must also implement scan() and fax().

We may end up throwing UnsupportedOperationException from methods that the device cannot support.

This creates unnecessary dependencies and violates ISP.

### Problematic Code (Violating ISP)

```java
interface Printer {

    void print();

    void scan();

    void fax();
}

class BasicPrinter implements Printer {

    public void print() {
        System.out.println("Printing document");
    }

    public void scan() {
        throw new UnsupportedOperationException();
    }

    public void fax() {
        throw new UnsupportedOperationException();
    }
}
```

### Problems in This Code

- BasicPrinter is forced to implement unnecessary methods.
- The interface contains multiple unrelated capabilities.
- Unsupported methods need artificial implementations.
- Changes to unrelated operations may affect implementing classes.
- The design becomes difficult to maintain.

### Improved Code (Following ISP)

**Step 1: Create smaller interfaces**

```java
interface Printable {

    void print();
}

interface Scannable {

    void scan();
}

interface Faxable {

    void fax();
}
```

**Step 2: Implement only the required interfaces**

```java
class BasicPrinter implements Printable {

    public void print() {
        System.out.println("Printing document");
    }
}
```

```java
class AdvancedPrinter implements Printable, Scannable, Faxable {

    public void print() {
        System.out.println("Printing document");
    }

    public void scan() {
        System.out.println("Scanning document");
    }

    public void fax() {
        System.out.println("Sending fax");
    }
}
```

### Explanation

Now each interface represents one specific capability.

- Printable: Printing functionality.
- Scannable: Scanning functionality.
- Faxable: Fax functionality.

BasicPrinter implements only Printable.

AdvancedPrinter implements all three interfaces.

Therefore, no class is forced to implement methods it does not need.

### Important Interview Point

ISP does not mean every interface must contain exactly one method.

It means interfaces should be designed around the needs of their clients and should not force unnecessary dependencies.

---

# 6. Dependency Inversion Principle (DIP)

## Definition

High-level modules should not depend on low-level modules. Both should depend on abstractions.

Abstractions should not depend on details. Details should depend on abstractions.

In simple words, business logic should depend on interfaces or abstractions instead of directly depending on specific implementations.

### Simple Real-World Example

Consider a car.

A car needs an engine to operate.

The car should not be tightly designed around only one specific engine implementation.

Instead, the car should work with an engine abstraction, allowing different engine implementations to be used.

Similarly, an OrderService should depend on a NotificationService abstraction instead of directly depending on EmailService.

## Detailed Explanation

Before understanding DIP, we need to understand three concepts.

### 1. What is a Dependency?

A dependency exists when one class uses or relies on another class.

Example:

```java
class EmailService {

    public void sendEmail() {
        System.out.println("Email sent");
    }
}

class OrderService {

    private EmailService emailService =
        new EmailService();

    public void placeOrder() {

        System.out.println("Order placed");

        emailService.sendEmail();
    }
}
```

Here, OrderService depends directly on EmailService.

OrderService cannot easily use SMS or WhatsApp notifications without modifying its implementation.

This is called tight coupling.

### 2. What is Tight Coupling?

Tight coupling means one class is strongly dependent on a specific implementation of another class.

Problems caused by tight coupling:

- Difficult to change implementations.
- Difficult to test independently.
- Difficult to reuse classes.
- Changes in one class may affect another.
- Difficult to extend functionality.

### 3. What is an Abstraction?

An abstraction hides implementation details and exposes only the essential behavior.

In Java, interfaces and abstract classes are commonly used to create abstractions.

For example:

```java
interface NotificationService {

    void sendNotification();
}
```

The interface defines what should happen, not how it happens.

Different classes can provide different implementations.

## Problematic Code (Violating DIP)

```java
class EmailService {

    public void sendEmail() {
        System.out.println("Email notification sent");
    }
}

class OrderService {

    private EmailService emailService =
        new EmailService();

    public void placeOrder() {

        System.out.println("Order placed");

        emailService.sendEmail();
    }
}
```

### What is the problem?

Suppose the business now wants to support:

- Email notifications.
- SMS notifications.
- WhatsApp notifications.

Our OrderService directly depends on EmailService.

To change the notification mechanism, we must modify OrderService.

This creates tight coupling between business logic and a specific implementation.

## Improved Code (Following DIP)

### Step 1: Create an abstraction

```java
interface NotificationService {

    void sendNotification();
}
```

This interface defines the notification behavior.

### Step 2: Create different implementations

```java
class EmailService implements NotificationService {

    public void sendNotification() {
        System.out.println("Email notification sent");
    }
}
```

```java
class SmsService implements NotificationService {

    public void sendNotification() {
        System.out.println("SMS notification sent");
    }
}
```

```java
class WhatsAppService implements NotificationService {

    public void sendNotification() {
        System.out.println("WhatsApp notification sent");
    }
}
```

### Step 3: Make OrderService depend on the abstraction

```java
class OrderService {

    private final NotificationService notificationService;

    public OrderService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void placeOrder() {

        System.out.println("Order placed successfully");

        notificationService.sendNotification();
    }
}
```

Notice that OrderService does not know whether it is using EmailService, SmsService, or WhatsAppService.

It only knows about the NotificationService interface.

### Step 4: Provide the required implementation

```java
public class Main {

    public static void main(String[] args) {

        NotificationService notification =
            new EmailService();

        OrderService orderService =
            new OrderService(notification);

        orderService.placeOrder();
    }
}
```

### Step 5: Change the implementation

If we want SMS notifications instead of email, we only change the object supplied to OrderService.

```java
NotificationService notification =
    new SmsService();

OrderService orderService =
    new OrderService(notification);

orderService.placeOrder();
```

We do not need to modify the OrderService class.

### Understanding the Dependency Structure

```text
                  NotificationService
                         ^
                         |
             -------------------------
             |           |           |
         EmailService  SmsService  WhatsAppService
                         
                         ^
                         |
                    OrderService
```

More precisely:

- OrderService depends on NotificationService.
- EmailService implements NotificationService.
- SmsService implements NotificationService.
- WhatsAppService implements NotificationService.

The high-level business logic and low-level implementations depend on the same abstraction.

## Dependency Inversion vs Dependency Injection vs IoC

These three terms are related, but they are not the same.

### Dependency Inversion Principle (DIP)

DIP is a design principle.

It tells us that high-level modules should depend on abstractions instead of concrete implementations.

### Dependency Injection (DI)

DI is a technique used to provide an object's dependencies from outside instead of creating them directly inside the class.

In our example:

```java
OrderService orderService =
    new OrderService(new EmailService());
```

We inject EmailService into OrderService through its constructor.

### Inversion of Control (IoC)

IoC is a broader principle in which control over object creation and dependency management is transferred from application code to an external mechanism or framework.

Spring IoC Container is an example.

### Comparison

| Concept | Meaning |
|---|---|
| DIP | Design principle |
| DI | Technique for providing dependencies |
| IoC | Broader transfer of control |
| Spring IoC Container | Manages Spring objects and their dependencies |

## Types of Dependency Injection in Java

### 1. Constructor Injection

Dependencies are provided through a constructor.

```java
class OrderService {

    private final NotificationService notificationService;

    public OrderService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }
}
```

Advantages:

- Dependencies are explicit.
- Supports immutable fields.
- Easy to unit test.
- Makes required dependencies clear.

Constructor injection is generally preferred for required dependencies.

### 2. Setter Injection

Dependencies are provided through setter methods.

```java
class OrderService {

    private NotificationService notificationService;

    public void setNotificationService(
        NotificationService notificationService
    ) {
        this.notificationService = notificationService;
    }
}
```

Useful when a dependency is optional or needs to be changed after object creation.

### 3. Field Injection

Dependencies are injected directly into fields, commonly using framework annotations.

```java
class OrderService {

    @Autowired
    private NotificationService notificationService;
}
```

This is supported by Spring, but constructor injection is generally preferred because it makes dependencies explicit and simplifies testing.

## DIP in Spring Boot

Spring Boot uses Dependency Injection through the Spring IoC Container.

Example:

**Step 1: Create an interface**

```java
public interface PaymentService {

    void pay();
}
```

**Step 2: Create implementations**

```java
@Service
public class UpiPaymentService implements PaymentService {

    @Override
    public void pay() {
        System.out.println("Payment through UPI");
    }
}
```

```java
@Service
public class CardPaymentService implements PaymentService {

    @Override
    public void pay() {
        System.out.println("Payment through Card");
    }
}
```

**Step 3: Inject the dependency**

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    public void placeOrder() {

        System.out.println("Order placed");

        paymentService.pay();
    }
}
```

Spring automatically creates and injects the required bean.

**Important:** Since both UpiPaymentService and CardPaymentService implement PaymentService, Spring needs help deciding which one to inject. We can use @Primary or @Qualifier.

Example using @Qualifier:

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("upiPaymentService")
        PaymentService paymentService
    ) {
        this.paymentService = paymentService;
    }
}
```

### Important Interview Point

DIP is about the direction of source-code dependencies.

It does not simply mean using interfaces everywhere.

We should introduce abstractions where they help separate important business logic from implementation details.

---

# 7. Difference Between LSP and ISP

These two principles can appear similar because both can involve interfaces and unsupported methods. However, they solve different problems.

| LSP | ISP |
|---|---|
| Liskov Substitution Principle | Interface Segregation Principle |
| Focuses on behavioral correctness. | Focuses on interface design. |
| A child type must correctly replace its parent type. | Clients should not depend on methods they do not use. |
| Prevents invalid inheritance and behavioral violations. | Prevents unnecessarily large interfaces. |
| Example: Penguin should not inherit an unsupported flying behavior. | Example: BasicPrinter should not be forced to scan or fax. |

### Easy Way to Remember

**LSP:** I inherited behavior, but I cannot correctly support it.

**ISP:** I implemented an interface, but I do not need some of its methods.

---

# 8. Quick Revision of All SOLID Principles

| Principle | Main Idea | Example |
|---|---|---|
| SRP | One class, one responsibility. | Separate Order, Repository, EmailService. |
| OCP | Open for extension, closed for modification. | Add payment implementations without changing PaymentService. |
| LSP | Child objects should replace parent objects correctly. | Penguin should not inherit an unsupported fly() method. |
| ISP | Use small, specific interfaces. | Separate Printable, Scannable, Faxable. |
| DIP | Depend on abstractions, not concrete implementations. | OrderService depends on NotificationService. |

### One-Line Memory Trick

- SRP: One responsibility.
- OCP: Extend without unnecessary modification.
- LSP: Replace parent with child safely.
- ISP: Small and focused interfaces.
- DIP: Depend on abstractions.

---

# 9. SOLID Principles Interview Questions and Answers

## Basic-Level Questions

### Q1. What are SOLID principles?

**Answer:**

SOLID is a collection of five object-oriented design principles that help developers build maintainable, extensible, reusable, and loosely coupled software.

It stands for Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion.

### Q2. Why do we need SOLID principles?

**Answer:**

We use SOLID principles to reduce tight coupling, improve maintainability, make code easier to test, and allow new features to be introduced without unnecessarily changing existing code.

### Q3. What is SRP?

**Answer:**

The Single Responsibility Principle states that a class should have only one responsibility and one reason to change.

For example, an Order class should not handle database operations, email notifications, and invoice generation. These responsibilities should be separated into different classes.

### Q4. What is OCP?

**Answer:**

The Open/Closed Principle states that software entities should be open for extension but closed for modification.

For example, a payment system should allow new payment methods to be added through new implementations without modifying the existing payment processing logic.

### Q5. What is LSP?

**Answer:**

The Liskov Substitution Principle states that objects of a parent class should be replaceable with objects of its child classes without changing the correctness of the program.

For example, a Penguin should not inherit an unconditional flying behavior from a Bird class if it cannot correctly support that behavior.

### Q6. What is ISP?

**Answer:**

The Interface Segregation Principle states that clients should not be forced to depend on methods they do not use.

For example, instead of creating one Printer interface with print, scan, and fax methods, we should create separate interfaces for each capability.

### Q7. What is DIP?

**Answer:**

The Dependency Inversion Principle states that high-level modules should not depend on low-level modules. Both should depend on abstractions.

For example, OrderService should depend on a NotificationService interface rather than directly depending on EmailService.

---

## Intermediate-Level Questions

### Q8. What is the difference between SRP and ISP?

**Answer:**

SRP focuses on separating responsibilities at the class level, whereas ISP focuses on separating responsibilities at the interface level.

SRP prevents a class from handling multiple unrelated responsibilities.

ISP prevents clients from depending on unnecessary interface methods.

### Q9. What is the difference between OCP and DIP?

**Answer:**

OCP focuses on allowing software to be extended without unnecessarily modifying existing code.

DIP focuses on reducing dependency on concrete implementations by introducing abstractions.

DIP can help us achieve OCP by making implementations interchangeable.

### Q10. What is the difference between LSP and ISP?

**Answer:**

LSP focuses on behavioral substitutability between parent and child types.

ISP focuses on designing small and focused interfaces so that classes are not forced to implement unnecessary methods.

### Q11. Does SRP mean a class should have only one method?

**Answer:**

No. SRP does not restrict the number of methods in a class.

A class can contain multiple methods as long as they contribute to one well-defined responsibility.

### Q12. Does OCP mean we should never modify existing code?

**Answer:**

No. OCP does not prohibit all modifications.

It encourages us to design stable parts of the application so that common new requirements can be handled through extensions rather than repeatedly modifying existing code.

### Q13. Can a Java class implement multiple interfaces?

**Answer:**

Yes. Java supports implementing multiple interfaces.

This is useful for ISP because a class can implement only the capabilities it actually supports.

### Q14. What happens if a child class violates LSP?

**Answer:**

The application may behave unexpectedly when a child object is used in place of its parent type.

This can introduce runtime errors, unexpected exceptions, and incorrect program behavior.

### Q15. Is using interfaces enough to follow DIP?

**Answer:**

No. Simply creating interfaces does not guarantee DIP.

The important requirement is that high-level and low-level modules depend on abstractions instead of high-level business logic directly depending on concrete implementations.

---

## Advanced-Level Questions

### Q16. Explain the difference between DIP, DI, and IoC.

**Answer:**

DIP is a design principle that recommends depending on abstractions.

DI is a technique for providing dependencies from outside a class.

IoC is a broader concept in which control over object creation and management is transferred to an external mechanism or framework.

Spring uses IoC and DI to manage application objects and their dependencies.

### Q17. What are the different types of Dependency Injection?

**Answer:**

The three common types are:

1. Constructor Injection.
2. Setter Injection.
3. Field Injection.

Constructor injection is generally preferred for required dependencies because it makes dependencies explicit and supports immutable objects.

### Q18. Why is constructor injection preferred in Spring Boot?

**Answer:**

Constructor injection makes required dependencies explicit, supports final fields, simplifies unit testing, and prevents an object from being created without its required dependencies.

### Q19. How does Spring Boot implement Dependency Injection?

**Answer:**

Spring Boot uses the Spring IoC Container to create and manage beans.

When a class declares a dependency, Spring resolves the required bean and injects it, commonly through constructor injection.

Annotations such as @Component, @Service, @Repository, and @Autowired help Spring identify and manage components and dependencies.

### Q20. What is tight coupling?

**Answer:**

Tight coupling occurs when one class directly depends on a specific implementation of another class.

It makes the application difficult to modify, test, and extend.

We can reduce tight coupling by depending on abstractions and using dependency injection.

### Q21. What is loose coupling?

**Answer:**

Loose coupling means classes have minimal dependency on the internal implementation details of other classes.

It improves flexibility, testability, and maintainability.

### Q22. What is high cohesion?

**Answer:**

High cohesion means the responsibilities and methods within a class are closely related to its main purpose.

A class with high cohesion has a clear and focused responsibility.

### Q23. What is the relationship between coupling and cohesion?

**Answer:**

Good software design generally aims for low coupling and high cohesion.

Low coupling reduces unnecessary dependencies between classes.

High cohesion ensures that each class focuses on closely related responsibilities.

### Q24. Can SOLID principles be violated in real-world applications?

**Answer:**

Yes. SOLID principles are design guidelines, not strict language rules.

Sometimes practical constraints require trade-offs. However, following these principles where appropriate makes software easier to maintain and extend.

### Q25. Can a project follow one SOLID principle but violate another?

**Answer:**

Yes. Each principle addresses a different aspect of software design.

For example, a class may have one responsibility and follow SRP but still depend directly on a concrete implementation, violating DIP.

---

# 10. Practical SOLID Interview Questions

Interviewers may give you a code snippet or real-world scenario and ask you to identify the violated principle.

| Scenario | Violated Principle |
|---|---|
| One class handles database operations, emails, and invoices. | SRP |
| Adding a new payment method requires modifying a large if-else block. | OCP |
| A child class cannot correctly support a method inherited from its parent. | LSP |
| A class must implement methods it does not use. | ISP |
| A business service directly creates and depends on a concrete notification class. | DIP |

### Scenario-Based Questions

1. An Order class handles order creation, database persistence, email sending, and invoice generation. Which SOLID principle is violated and how would you fix it?

2. A payment application uses multiple if-else conditions for UPI, cards, and PayPal. How would you redesign it to support new payment methods?

3. A Penguin class inherits from a Bird class that contains a fly() method. What is wrong with this design?

4. A BasicPrinter is forced to implement print(), scan(), and fax() even though it only supports printing. Which principle is violated?

5. An OrderService directly creates an EmailService object. How would you redesign this using DIP?

6. What happens when an application has high coupling and low cohesion?

7. How would you apply SOLID principles while designing an e-commerce application?

8. How do SOLID principles improve unit testing?

9. How can DIP and OCP work together in a payment system?

10. Can you identify a place where you have applied SOLID principles in one of your projects?

---

# 11. SOLID Principles Mastery Checklist

Use this checklist to verify your understanding.

## Conceptual Understanding

- [ ] I can explain what SOLID means.
- [ ] I can explain why SOLID principles are needed.
- [ ] I can define all five principles without memorizing blindly.
- [ ] I can explain the benefits of SOLID.
- [ ] I understand tight coupling and loose coupling.
- [ ] I understand high cohesion and low cohesion.

## SRP

- [ ] I can identify multiple responsibilities in a class.
- [ ] I can refactor a class to follow SRP.
- [ ] I understand why one class should have one reason to change.

## OCP

- [ ] I understand open for extension and closed for modification.
- [ ] I can identify problems with large if-else or switch-based implementations.
- [ ] I can use interfaces and polymorphism to extend functionality.

## LSP

- [ ] I understand behavioral substitutability.
- [ ] I can identify incorrect inheritance hierarchies.
- [ ] I understand why child classes must preserve parent contracts.

## ISP

- [ ] I can identify unnecessarily large interfaces.
- [ ] I can split large interfaces into smaller interfaces.
- [ ] I understand why classes should not implement unsupported methods.

## DIP

- [ ] I understand dependencies and abstractions.
- [ ] I can identify tight coupling.
- [ ] I can implement DIP using Java interfaces.
- [ ] I understand constructor, setter, and field injection.
- [ ] I understand DIP vs DI vs IoC.
- [ ] I understand how Spring Boot performs dependency injection.

## Interview Preparation

- [ ] I can answer basic SOLID interview questions.
- [ ] I can explain all five principles with Java examples.
- [ ] I can distinguish LSP from ISP.
- [ ] I can distinguish DIP from DI and IoC.
- [ ] I can identify SOLID violations in code.
- [ ] I can explain how SOLID applies to real-world applications.
- [ ] I can explain where I have applied SOLID in my projects.

---

# Final Revision

SOLID principles help us design software that is easier to maintain, extend, test, and understand.

Remember:

1. **SRP:** A class should have one responsibility.
2. **OCP:** Extend functionality without unnecessarily modifying existing code.
3. **LSP:** Child objects should correctly replace parent objects.
4. **ISP:** Do not force clients to depend on methods they do not need.
5. **DIP:** Depend on abstractions rather than concrete implementations.

**Interview Tip:** Do not just memorize definitions. Be prepared to identify a violation in Java code, explain why it is a problem, and refactor the code to follow the correct principle.
