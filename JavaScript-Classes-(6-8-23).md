1. Syntax:
The syntax for creating a JavaScript class is straightforward.
```
class MyClass {
  // class body
}
```

2. Constructor:
The constructor is a special method within a class that gets executed when a new object is created from the class blueprint. It is used to initialize object properties.
```
class MyClass {
  constructor(param1, param2) {
    this.property1 = param1;
    this.property2 = param2;
  }
}

```

3. Methods:
Methods are functions defined within a class and are used to perform actions or provide functionality for objects created from the class.
```
class MyClass {
  constructor() {
    // constructor code
  }

  myMethod() {
    // method code
  }
}
```

4. Static Methods:
Static methods are methods that are called on the class itself, rather than on instances of the class. They are useful for utility functions or operations that do not require access to instance-specific data.
```
class MyClass {
  static staticMethod() {
    // static method code
  }
}

MyClass.staticMethod(); // calling the static method
```

5. Using Classes:
To create a new class, we use the **new** keyword followed by the class name and any necessary arguments for the constructor.
```
const myObject = new MyClass(arg1, arg2);
```


6. Inheritance:
JavaScript classes support inheritance, allowing you to create a new class based on an existing one. The derived class inherits the properties and methods from the base class and can override or extend them.

```
class ChildClass extends ParentClass {
  constructor() {
    super(); // calls the parent class constructor
    // additional constructor code
  }

  // additional methods
}
```


- Methods
  - Internal
  - Static
  - Prototypal Inheritance
- 'this'
  - in context
  - out of context
    - binding methods
    - arrow functions
- Getters & Setters
  - Getters
  - Setters
- Static properties
- Extending Classes
