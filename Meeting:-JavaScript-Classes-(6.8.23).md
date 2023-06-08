## Getting Started
Outside of null and undefined, almost everything in JavaScript can be considered or behave like an object. See some examples below.

**Primitive Wrapper Objects:**
JavaScript provides wrapper objects for primitive data types (string, number, boolean). These wrapper objects have built-in properties and methods that allow you to perform operations on primitive values as if they were objects.

**Functions:**
They can have properties and methods, and you can assign them to variables, pass them as arguments, and return them from other functions.

**Dates:**
The Date object in JavaScript is used for working with dates and times. It provides methods for manipulating dates, formatting them, and performing various operations.

**Regular Expressions:**
Regular expressions in JavaScript are represented by objects of the RegExp class. They are used for pattern matching and manipulation of strings.

**Arrays:**
Arrays are specialized objects that hold an ordered collection of values and provide various methods for manipulating and iterating over those values.

**Objects and Object Literals:**
The built-in Object type serves as the base for all other objects. Objects can be created using object literals ({}) or through the new Object() constructor. They allow you to store and organize data using key-value pairs.

**Custom Objects/Classes:**
JavaScript classes allow for the implementation of object-oriented programming (OOP) concepts in JavaScript. They provide a way to define reusable blueprints for creating objects.

## Classes

### 1. Syntax:
The syntax for creating a JavaScript class is straightforward.
```
class MyClass {
  // class body
}
```

### 2. Constructor:
The constructor is a special method within a class that gets executed when a new object is created from the class blueprint. It is used to initialize object properties.

Inside the constructor of a class, 'this' is used to refer to the current instance being created. It allows you to assign values to instance variables.
```
class MyClass {
  constructor(param1, param2) {
    this.property1 = param1;
    this.property2 = param2;
  }
}

```

### 3. Methods:
Methods are functions defined within a class and are used to perform actions or provide functionality for objects created from the class.

Within class methods, 'this' is used to access instance variables and invoke other methods within the class. It allows you to refer to the current instance and perform operations specific to that instance. 
```
class MyClass {
  constructor() {
    // constructor code
  }

  sayHello() {
    console.log(this.property + ' World!');
  }
}
```

### 4. Static Methods:
Static methods are methods that are called on the class itself, rather than on instances of the class. They are useful for utility functions or operations that do not require access to instance-specific data.
```
class MyClass {
  static square(num) {
    return num * num;
  }
}

MyClass.square(5); // Output: 25
```

Unlike regular methods defined within a class, static methods cannot be called on instances of the class. If you try to call a static method on an instance, it will result in an error. Static methods are designed to be called directly on the class itself.

```
const myObject = new MyClass();
myObject.staticMethod(); // Error: myObject.staticMethod is not a function
```

### 5. Using Classes:
To create a new class, we use the **new** keyword followed by the class name and any necessary arguments for the constructor.
```
const myObject = new MyClass(arg1, arg2);
```


### 6. Inheritance:
JavaScript classes support inheritance, allowing you to create a new class based on an existing one. The derived class inherits the properties and methods from the base class and can override or extend them.

```
class ChildClass extends ParentClass {
  constructor() {
    super(); // calls the parent class constructor
    // additional constructor code
  }

  // Additional methods
}
```

## More on 'this'?
When using 'this' inside event handlers or callbacks, the context of 'this' can change. It might refer to the object that triggers the event or a different context altogether. To ensure the correct 'this' reference, you can use techniques such as arrow functions or binding.

```
class MyClass {
  constructor() {
    this.name = 'Mr. Quattlebaum';
    this.handleClick = this.handleClick.bind(this);
  }

  handleClick() {
    console.log('Hello, ' + this.name);
  }

  addEventListener() {
    document.addEventListener('click', this.handleClick);
  }
}

const myObject = new MyClass();
myObject.addEventListener(); // Output: Hello, Mr. Quattlebaum
```

### Extending Built-ins
Adding new methods or properties to the existing prototype objects of built-in JavaScript types like Array, String, Number, and Object. It allows you to augment the functionality of these types by defining custom methods that can be used on instances of these types.

```
Element.prototype.getAsElement = function (element) {
    return getAsElement(element, this);
}

DocumentFragment.prototype.getAsElement = function (element) {
    return getAsElement(element, this);
}

Element.prototype.getAsElementAll = function (element) {
    return getAsElementAll(element, this);
}

// Use Case
document.getAsElement('selector');
```

**Potential Conflicts:**
Extending built-in prototypes globally affects all instances of the respective types throughout your codebase. There is a risk of naming conflicts with existing or future methods or properties. This can lead to unexpected behavior and compatibility issues when working with other libraries or code that might make assumptions about the built-in prototypes.


### Example Class
```
import { decodeArrayString, elementNotFound } from './utilities.js';

/**
 * Dialog class with methods to open, close, and populate the content
 *
 * @class Dialog
 */
class Dialog {
	constructor(selector) {
		this.name = selector;
		this.element = document.querySelector(`.${selector}`);
		this.closeSelector = '[data-close="true"]';
		this.closeButtons = this.element.querySelectorAll(this.closeSelector);
	}

	open() {
		this.element.showModal();
	}

	close() {
		this.element.close();
	}

	closeListener() {
		const myDialog = this.element;
		myDialog.addEventListener('click', (event) => {
			if (event.target.dataset.closed || event.target.dataset.close) {
				if (event.target.dataset.staticclose) event.preventDefault();
				this.clearContent();
				this.hideDialog();
			}
		});
	}

	clearContent() {
		this.element.innerHTML = '';
	}

	insertContent(theContent) {
		this.element.innerHTML = theContent;
	}
}

function initDialog(dialogClass) {
	const dialogEl = new Dialog(dialogClass);
	const openButtons = document.querySelectorAll(`[data-dialog="${dialogClass}"]`);

	openButtons.forEach((openButton) => {
		openButton.addEventListener('click', (e) => {
			dialogEl.open();
			dialogEl.closeListener();
		});
	});

	return dialogEl;
}

export { initDialog, initCallFormDialog };
```


