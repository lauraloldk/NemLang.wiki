NemLang.AddP(text, skipAppend)
The NemLang.AddP(content) function allows you to easily create a new paragraph element (<p>) and add it to the web page. This function takes a single input content, which is the text that will be displayed inside the paragraph element.

Here are some ways to use the NemLang.AddP() function:

Way 1: Adding a simple text paragraph

You can create a paragraph with plain text using the following code:
NemLang.AddP("This is a simple paragraph.");

or Create a paragraph element without appending it to the document body:
var p = NemLang.AddP("This is another paragraph.", true);

In this second example, the skipAppend parameter is set to true, which means that the created paragraph element will not be appended to the document body. You can later append it using another method, such as [NemLang.SpawnObject](https://github.com/lauraloldk/NemLang/wiki/NemLang.SpawnObject):

Way 2: Combining text with the result of another function

You can use the NemLang.plus() function inside the NemLang.AddP() function to display the result of a calculation in the paragraph:
NemLang.AddP("50 + 50 equals " + NemLang.plus(50, 50) + ".");

Way 3: Creating a paragraph with a variable

If you have a variable containing text or a number, you can use it as the content of the paragraph:

var myText = "This is a paragraph with a variable.";
NemLang.AddP(myText);

The NemLang.AddP() function is a convenient way to add paragraphs with various content to your web page, making it easier to display information and create a dynamic user interface.

