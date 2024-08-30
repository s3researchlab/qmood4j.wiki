## Definition

### Design Property

Encapsulation

### Design Property Definition

Defined as the enclosing of data and behavior within a single construct. In object-oriented designs the property specifically refers to designing classes that prevent access to attribute declarations by defining them to be private, thus protecting the internal representation of the objects.

### Design Metrics Description

This metric is the ratio of the number of private (protected) attributes to the total number of attributes declared in the class. A high value for DAM is desired (Range 0 and 1)

### Interpreted As

It counts the average across all user-defined classes with at least one attribute, of the ratio of non-public to total attributes in a class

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
qmood.design.messaging = 1.0
```

This design have two classes and three public methods. Then the metric would be 2/2 = 1.0.

