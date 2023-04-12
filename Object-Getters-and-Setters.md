Object Getters and Setters
NemLang provides easy-to-use getter and setter functions to interact with objects on the page. The NemLang.Set() function sets an object's properties, while the NemLang.Get() function retrieves the current value of an object's property.

Syntax
`NemLang.Set(object, propertySetter, ...args);`
`NemLang.Get(object, propertyGetter);`

Usage
To set an object's property, use the NemLang.Set() function with the object, the property setter method, and any necessary arguments.
`var myP = NemLang.AddP("Test");`
`NemLang.Set(myP, NemLang.text, "New Test");`

To retrieve the value of an object's property, use the NemLang.Get() function with the object and the property getter method.
`var myP = NemLang.AddP("Test");`
`var currentText = NemLang.Get(myP, NemLang.text);`
`console.log(currentText); // "Test"`

Supported Properties
Currently, the following properties are supported:

NemLang.text: Get or set the text content of an object.
NemLang.color: Get or set the text color of an object.

Example
`var myP = NemLang.AddP("Test");`
`var currentText = NemLang.Get(myP, NemLang.text);`
`console.log(currentText); // "Test"`

`var currentColor = NemLang.Get(myP, NemLang.color);`
`console.log(currentColor); // ""`

`NemLang.Set(myP, NemLang.text, "New Test");`
`currentText = NemLang.Get(myP, NemLang.text);`
`console.log(currentText); // "New Test"`

In this example, we create a paragraph element, retrieve its current text and color, update the text, and then retrieve the updated text.




