NemLang.AddButton
NemLang.AddButton(text, skipAppend) is a function for creating and adding buttons to your webpage.

Arguments:

text: The text displayed on the button.
skipAppend: (Optional) If set to true, the button will not be appended to the DOM automatically. Default value is false.

Example:
`var myButton = NemLang.AddButton("Click me!", false);`

NemLang.click
NemLang.click(object, do) is a function that adds a click event listener to the specified object.

Arguments:

object: The target object (e.g., a button) that you want to attach the click event to.
do: The function or action to execute when the target object is clicked. If you want to execute multiple actions, use {} to wrap them.
Example:

`var myP = NemLang.AddP("Button not clicked yet.");`
`var myButton = NemLang.AddButton("Click me!", false);`

`NemLang.click(myButton, function() {`
  `NemLang.ChangeObject(myP, NemLang.text("Button clicked!"));`
`});`

In this example, a button and a paragraph are created. When the button is clicked, the text in the paragraph changes to "Button clicked!".
