## Definition

### Design Property

Messaging

### Design Property Definition

A count of the number of public methods that are available as services to other classes. This is a measure of the services that a class provides.

### Design Metrics Description

This metric is a count of the number of public methods in a class.

### Interpreted As

It is the total number of user-defined classes (not interfaces) in the design, including `abstract`, `static`, and `final` ones. 

## Case Studies

### Design A

```java
public class ClassA {
    // Fields and Methods ignored
}
```

```properties
qmood.design.design_size = 1.0
```

This design only has one class.

