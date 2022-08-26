# Box mode

In Box mode objects are placed from left to right (orientation: horizontal) or top to bottom
(orientation: vertical). This is the simplest layout mode and is useful in many scenarios. An
example of a vertical box mode layout could be a menu (a set of buttons placed under one
another):
```YAML
- <CustomButton@Button>:
    fg_color: yellow
    bg_color: blue
    auto_scale: true, true

- Layout:
    mode: box
    orientation: vertical
    - CustomButton:
        text: Option 1
    - CustomButton:
        text: Option 2
    - CustomButton:
        text: Option 3
```

![10_ez_lang_boxmode](https://user-images.githubusercontent.com/40169436/186924921-17f0af1f-7de5-4e71-854e-bf133775452a.PNG)


It can often be useful to nest Box layouts in other Box layouts to divide the screen into
rectangles. Let's say for example we want two menus, one on the left side of the screen and one
on the right. We could divide the screen horizontally with a Box layout, and then add two
vertical Box layouts (one menu for each side of the screen):
```YAML
- <CustomButton@Button>:
    fg_color: yellow
    bg_color: blue
    auto_scale: true, true

- Layout:
    mode: box
    orientation: horizontal
    - Layout:
        mode: box
        orientation: vertical
        border: true
        - CustomButton:
            text: Left option 1
        - CustomButton:
            text: Left option 2
        - CustomButton:
            text: Left option 3
    - Layout:
        mode: box
        orientation: vertical
        border: true
        - CustomButton:
            text: Right option 1
        - CustomButton:
            text: Right option 2
        - CustomButton:
            text: Right option 3
```

![11_ez_lang_boxmode](https://user-images.githubusercontent.com/40169436/186924954-94a29f01-da95-4b99-86dd-88a86eba58be.PNG)


# Continue

The general tutorial continues with: [[EzLang Stack mode layouts|Tutorial-EzLang-Layout-Modes-Stack]].