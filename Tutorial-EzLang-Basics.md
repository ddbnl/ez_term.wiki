# EzLang - Basics

Like everything in EzTerm, the language syntax is designed to be simple to use. There are only two
things you can do in EzLang: define widgets (or widget templates) and set properties on those
widgets. For example, you define a label, and then set the text property on it. The result is a
label displaying your text on screen. Here is an example of defining a label widget and setting
its text property:
```YAML
- Label:
    text: Hello world!
```

As you can see in the above example, widget definitions start with a "-" dash. This makes it
easier to read the .ez files. After a widget definition we can define the properties of that
widget by indenting four spaces on the next line and using the "property: value" syntax. You
can find every possible property of each widget in [reference](#reference). Keep in mind that
four space indentations are mandatory for each level.

The above example is not yet complete, because every widget must defined inside of a layout.
A layout can also be defined inside of another layout, or it can be the root layout.
Every EzTerm project must contain exactly one root layout. Let's update the example and place the Label in a layout:
```YAML
- Layout:
    mode: box
    - Label:
        text: Hello World!
        border: true
```
Now we can run the example:

![2_ez_lang_basics](https://user-images.githubusercontent.com/40169436/186914919-93657f53-3aad-41e8-a9d0-d93376ebf502.PNG)

This example contained only one Layout (the root). Here is an example of nested layouts
creating two labels (note we still have only one root layout):
```YAML
- Layout:
    mode: box
    orientation: horizontal
    - Layout:
        id: layout_1
        mode: box
        orientation: vertical
        - Label:
            text: Hello from layout 1!
            border: true
        - Label:
            text: Hello from layout 1!
            border: true
    - Layout:
        id: layout_2
        mode: box
        orientation: vertical
        - Label:
            text: Hello from layout 2!
            border: true
        - Label:
            text: Hello from layout 2!
            border: true
```

![3_ez_lang_basics](https://user-images.githubusercontent.com/40169436/186917092-ae53222f-d681-4b46-95e8-dec89544fc5c.PNG)


In the above example we gave the sub layouts an ID through the 'id' property; the ID is
optional but becomes necessary when you want to refer to your layout/widget either from code
or from EzLang (we'll discuss this later). It can also make the config file more readable.
You cannot set the ID property of the root layout, because it is always 'root' by default.
Don't worry if the other properties look unfamiliar, we'll learn more about them in later sections;
for now we are just discussing the basics of the syntax.

EzLang allows empty lines anywhere, and comments that starts with '//':
```YAML
- Layout:

    // Comments are allowed!
    mode: box
    - Label:
        text: Hello World!
```

# Continue

The general tutorial continues with: [[EzLang Templates|Tutorial-EzLang-Templates]].