<strong><ins>Design Property</ins></strong>

Design Size

<strong><ins>Description</ins></strong>

A measure of the number of classes used in a design

<strong><ins>Interpreted As</ins></strong>

It is the total number of user-defined classes (not interfaces) in the design, excluding both imported libraries and standard Java classes

<strong><ins> Calculated As</ins></strong>

Number

## Case Studies

### Project A

```java
public class ClassA {
  // Fields and Methods ignored
}
```

`qmood.design.design_size = 1.0`. This project only has one class.

### Project B

```java
public class ClassA {
  // Fields and Methods ignored
}

public class ClassB {
  // Fields and Methods ignored
}
```

`qmood.design.design_size = 2.0`. This project has two classes.

### Project C

```java

import java.util.ArrayList;

public class ClassA extends List<String> {
  // Fields and Methods ignored
}

public class ClassB {
  // Fields and Methods ignored
}
```

`qmood.design.design_size = 2.0`. 

The List class is not considered in this project because: i) it is not a class part of the project and it is a standard Java library.
