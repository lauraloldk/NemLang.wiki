NemLang.SpawnObject(x, y, element)
The NemLang.SpawnObject method allows you to place an HTML element at a specified position on the page. It takes three arguments: x, y, and element.

Arguments
x (number): The horizontal position (in pixels) of the element relative to the left edge of the page.
y (number): The vertical position (in pixels) of the element relative to the top edge of the page.
element (HTMLElement): The HTML element to be placed at the specified position.
Usage
To use NemLang.SpawnObject, first create an HTML element using JavaScript, and then pass the element along with the desired x and y coordinates as arguments to the method.

Here's an example of using NemLang.SpawnObject to place a paragraph at a specific position on the page:
var p = NemLang.AddP("This paragraph has an X of 50 and a Y of 50.", true);
NemLang.SpawnObject(50, 50, p);

In this example, we first create a paragraph element using NemLang.AddP with the skipAppend parameter set to true. Then, we use NemLang.SpawnObject to place the paragraph at the desired position (x: 50, y: 50).

Note
The NemLang.SpawnObject method sets the CSS position property of the given element to absolute. The specified x and y coordinates are then applied to the left and top CSS properties, respectively.