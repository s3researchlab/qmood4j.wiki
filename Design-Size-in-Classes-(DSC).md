## Definition

**Design Property:** Design Size

**Description:** A measure of the number of classes used in a design

<strong><ins>Interpreted As</ins></strong>

It is the total number of user-defined classes (not interfaces) in the design, excluding both imported libraries and standard Java classes

## Case Studies

### Project A

```java
public class ClassA {
  // Fields and Methods ignored
}
```

`qmood.design.design_size = 1.0` This project only has one class.

### Project B

```java
public final class ClassA {
  // Fields and Methods ignored
}

public abstract class ClassB {
  // Fields and Methods ignored
}

public class ClassC extends ClassB {
  // Fields and Methods ignored
}
```

`qmood.design.design_size = 3.0` This project has three classes. It also counts _abstract_ or/and _final_ ones.

### Project C

```java

import java.util.ArrayList;

public class ClassA extends ArrayList<String> {
  // Fields and Methods ignored
}

public class ClassB {
  // Fields and Methods ignored
}

public interface InterfaceA {
  // Methods ignored
}
```

`qmood.design.design_size = 2.0` The metric only counts the class itself, not classes from _extends_ nor _implements_. In addition to this, this metric does not count interfaces in the project. 
