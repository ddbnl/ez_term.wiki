The label widget displays (colored) text non-interactively. If the label has a height higher than one,
text will be automatically wrapped to respect word boundaries. 

The text of a label comes either
from its 'text' property, or from a text file using the 'from_file' property. If you load the text from a text file,
then the file must be available in the folder specified by the EZ_FOLDER environment variable, and referred to as 
'./path/to/file.txt' (the relative path starts at your EZ_FOLDER).

Fully formatted text and justify options are on the roadmap with priority.

Here are a few cropped examples with screenshots (see 'examples' for the full functional EzLang/code):

### Scaled label
```YAML
// This is a label with auto scale enabled. This way it will not take up any more space than needed.
// Keep in mind that since auto scale width is enabled, the label will always be height 1. In the next example
// we'll show how to grow the label vertically.
- Label:
    text: Scaled label
    auto_scale: true, true
    border: true
```

![label_example_1](https://user-images.githubusercontent.com/40169436/187167194-a14d8d46-10a7-4ec7-abf8-352f8395b18b.png)

### Scrolled, vertically growing label from text file
```YAML
// This label loads a large dummy text from a file. We want the label to fit the text, so we want it to grow. We
// can accomplish this by fixing the width to the width of the layout (already true due to default
// 'size_hint_x: 1.0') and auto scaling height. We'll wrap it inside of a scrolling layout as well.
- Layout:
    scroll_y: true
    size_hint_y: 0.5
    border: true
    - Label:
        from_file: lorem_ipsum.txt
        auto_scale_height: true
```


![label_example_2](https://user-images.githubusercontent.com/40169436/187167219-bae7753d-c3e3-46a7-9e4e-23d825ed559d.png)

### Centered label
```YAML
// This label is centered. In order to center we have to scale the label, because if the label takes up the full
// width of the layout, it cannot be centered.
- Label:
    text: Centered label
    auto_scale: true, true
    halign: center
    border: true
```

![label_example_3](https://user-images.githubusercontent.com/40169436/187167281-47c1c8c4-72e9-4c86-a81b-f20b50f9ddd8.png)

### Colored text label
```YAML
// This label has colored text through fg_color
- Label:
    text: Yellow label
    auto_scale: true, true
    fg_color: yellow
    border: true
```

![label_example_4](https://user-images.githubusercontent.com/40169436/187167312-a2419d1c-8ae1-4188-99f9-fb169939cc99.png)


# Continue

The general tutorial continues with: [[EzLang Text input|Tutorial-EzLang-Text-Input]].