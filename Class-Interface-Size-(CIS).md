## Definition

### Design Property

Messaging

### Design Property Definition

A count of the number of public methods that are available as services to other classes. This is a measure of the services that a class provides.

### Design Metrics Description

This metric is a count of the number of public methods in a class.

### Interpreted As

It is a count of the number of public methods on each class in the design (not interfaces), including `final` and `static`, and then divided by the total of classes in the design. `abstract` method is not counted because its implementation is not in the abstract class itself, but in the sub-class. So, in summary, an abstract method is not a service provided, only its implementation.

## Case Studies

### Design A

```java
public class ClassA {
    // Fields and Methods ignored
}
```

```properties
qmood.design.messaging = 0.0
```

This design has no methods.

### Design B

```java
public class ClassA {
    
    public void methodA(){
        // body ignored
    }
    
    protected void methodB(){
        // body ignored
    }

    private void methodB(){
        // body ignored
    }

}
```

```properties
qmood.design.messaging = 1.0
```

This design only has a public method

### Design C

```java
public interface InterfaceA {
    
    public void methodA();
}
public class ClassA implements InterfaceA{
    
    public void methodA(){
        // body ignored
    }
}
public abstract class ClassB {
    
    public void methodA(){
        // body ignored
    }

    public abstract void methodB();
}
```

```properties
qmood.design.messaging = 1.5
```

This design have two classes and three public methods. Then the metric would be 2/2 = 1.0.

