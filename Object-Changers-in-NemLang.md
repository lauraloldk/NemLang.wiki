Object Changers in NemLang
Object Changers are a set of utility methods in NemLang that allow you to modify the properties of HTML elements easily. These methods are designed to be used with the NemLang.ChangeObject method, which takes an HTML element and an Object Changer function as its arguments.

NemLang.color(color, backgroundColor)
The NemLang.color method is an Object Changer that sets or gets the text color and background color of an HTML element.

Usage:
`// Create a new paragraph`
`var myP = NemLang.AddP("Colored Text");`

`// Set the text color and background color`
`NemLang.ChangeObject(myP, NemLang.color("red", "yellow"));`

`// Get the current colors`
`var currentColors = NemLang.ChangeObject(myP, NemLang.color());`
`console.log(currentColors); // Output: { color: "red", backgroundColor: "yellow" }`


Parameters
color (String, optional): The text color to set. If not provided, the current text color will be returned.
backgroundColor (String, optional): The background color to set. If not provided, the current background color will be returned.
Returns
An object containing the color and backgroundColor properties.


