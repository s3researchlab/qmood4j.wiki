## Definition

### Design Property

Hierarchies

### Design Property Definition

Hierarchies are used to represent different generalization-specialization concepts in a design. It is a count of the number of non-inherited classes that have children in a design.

### Design Metrics Description

This metric is a count of the number of class hierarchies in the design.

### Interpreted As

It is a count of the number of non-inherited classes that have children in the design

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
qmood.design.messaging = 1.0
```

This design have two classes and three public methods. Then the metric would be 2/2 = 1.0.

