## Definition

### Design Property

Encapsulation

### Design Property Definition

Defined as the enclosing of data and behavior within a single construct. In object-oriented designs the property specifically refers to designing classes that prevent access to attribute declarations by defining them to be private, thus protecting the internal representation of the objects.

### Design Metrics Description

This metric is the ratio of the number of private (protected) attributes to the total number of attributes declared in the class. A high value for DAM is desired (Range 0 and 1)

### Interpreted As

It is a ratio of the number of non-public attributes divided by the total number of attributes on each class in the design (not interfaces), including `final` and `static`, and then divided by the total of classes in the design. If the class has zero attributes, then this metric is 0 for it. 

## Case Studies

### Design A

```java
public class ClassA {
    // Fields and Methods ignored
}
```

```properties
qmood.design.encapsulation = 0.0
```

This design has no fields then use the default value.

### Design B

```java
public class ClassA {
    
    public int a;
}
```

```properties
qmood.design.encapsulation = 0.0
```

This design only has a public field. Then, 0.0 (non-public fields) / 1.0 (total fields) = 0.0;

### Design C

```java
public class ClassA {
    
    private int a;
}
```

```properties
qmood.design.encapsulation = 1.0
```

This design only has a private field. Then, 1.0 (non-public fields) / 1.0 (total fields) = 1.0;

### Design D

```java
public class ClassA {
    
    private int a;
}

public class ClassA {
    
    public int a;

    protected int b; 
}
```

```properties
qmood.design.encapsulation = 0.875
```

The metric for the first class is 1.0/1.0 = 1.0. The metric for the second class is 1.0 / 2.0 = 0.5. The ratio for all classes is (1.0+0.5) / 2 (total of classes) = 0.875.

