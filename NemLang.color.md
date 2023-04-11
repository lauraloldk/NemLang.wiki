NemLang.color is a method that allows you to apply a specific color to a text or a value within a string. It takes two arguments: the text or value you want to color and the color you'd like to apply.

Here's an explanation of NemLang.color that you can use in your wiki:

NemLang.color(value, color)
The NemLang.color() method is used to apply a specified color to a given text or value. It accepts two arguments:

value: The text or value you want to color. It can be a string, a number, or a combination of both.
color: The color you want to apply to the value. This should be a valid CSS color value, such as a color name (e.g., 'red'), a hexadecimal color code (e.g., '#FF5733'), or an RGB value (e.g., 'rgb(255, 87, 51)').
Usage:
You can use NemLang.color() in conjunction with other NemLang methods or within a string. Here are some examples:

Example 1: 
NemLang.AddP("This text is black " + NemLang.color("But This is Red", "red"));

This code adds a paragraph to the page with the text "This text is black " in the default color (usually black) followed by "But This is Red" in red color.

Example 2:
var age = NemLang.plus(28, 1);
NemLang.AddP("Hello, I am " + NemLang.color(age, "red") + " years old");

In this example, the age variable is calculated using the NemLang.plus() function, and then the age value is displayed in red color within the paragraph.

Remember to enclose the color value in quotes when using color names, hexadecimal codes, or RGB values.
