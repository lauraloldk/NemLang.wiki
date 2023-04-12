NemLang.dot(callback, showInput)
NemLang.dot() is a function that allows you to get the x and y coordinates of a mouse click on the page. It takes two parameters: a callback function that will be executed after the click, and a showInput boolean that controls whether or not to display the coordinates in a textbox next to the clicked location.

Parameters
callback: A function that will be executed after the click event. This function will receive two arguments: x and y, which are the x and y coordinates of the click.
showInput (optional): A boolean value that, if set to true, will display an input box with the x and y coordinates next to the clicked location. If set to false or not provided, the input box will not be displayed.
Usage
Here's an example of how to use NemLang.dot() to create a button at the clicked location:
`NemLang.dot(function(x, y) {`
    `var button = document.createElement("button");`
    `button.textContent = "My Button";`
    `button.style.position = "absolute";`
    `button.style.left = x + "px";`
    `button.style.top = y + "px";`
    `document.body.appendChild(button);`
 `}, true);`

With this code, when you call NemLang.dot(), it will wait for you to click on the page. After clicking, a black dot will appear at the clicked position, an input box with the coordinates will be shown if showInput is true, and a button will be created at the same location.

You can clear the dots using `NemLang.Cleardot();`