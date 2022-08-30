All widgets and layouts support auto-scaling; when enabled, they will automatically size themselves to their
contents. Auto-scaling is turned off by default, and overwrites size_hint if enabled.
A widget with auto-scaling enabled for one or both axes (auto_scale_height and/or
auto_scale_width) will initially be given infinite size on those axes to create their content.
Once they have created their content, their size is then set to the size of their content.
For example, a label with text "Hello world" and "auto_scale_width" enabled will have infinite
width to create its' content. After creating the label, the width of the content will be 11
pixels; the width of the label will then be set to 11.

Let's see how auto scaling works in practice; first we look at a label without auto_scaling:

```YAML
- Layout:
    mode: box
    - Label:
        text: Hello world
        border: true
```

![24_ez_lang_scalesize](https://user-images.githubusercontent.com/40169436/187407948-5c24bcb6-91a7-41e8-bcd8-d2e9d289e809.PNG)

Since the default sizing option for widgets is "size_hint: 1, 1", this label now takes up the root layout.

Let's enable auto_scale_width:

```YAML
- Layout:
    mode: box
    - Label:
        text: Hello world
        border: true
        auto_scale_width: true
```

![25_ez_lang_scalesize](https://user-images.githubusercontent.com/40169436/187407988-51639731-d503-49bc-a589-dd13f9c11fdb.PNG)

The label still takes up the entire height of the screen, but the width is now cropped to the
content of the label. We could enable scaling on both axes, using the convenience "auto_scale"
property that allows us to set both at the same time in the format "auto_scale: width, height":
```YAML
- Layout:
    mode: box
    - Label:
        text: Hello world
        border: true
        auto_scale: true, true
```

![26_ez_lang_scalesize](https://user-images.githubusercontent.com/40169436/187408042-81cf9442-5397-4223-ac3a-e4ed3ee347f8.PNG)

The label is now cropped entirely to its' content. 

Another good use of auto_scale is to allow
a widget to grow on one axis. Let's say for example we have a Label with a large amount of text;
we could set "auto_scale_height: true" for it. Since the default sizing is "size_hint: 1, 1",
and since auto_scale overwrites size_hint, this means the Label will have the width of the
parent layout, but its height will now be auto-scaled to its content. In other words: the
label is horizontally fixed in size, but can grow vertically:

```YAML
- Layout:
    mode: box
    - Label:
        auto_scale_height: true
        from_file: lorem_ipsum.txt
        border: true
```

![23_ez_lang_scalesize](https://user-images.githubusercontent.com/40169436/187407669-55306d5f-3a18-40a1-8119-d529c03e63e1.gif)

The Label is now growing vertically.

# Continue

The general tutorial continues with: [[EzLang Maths Sizing|Tutorial-EzLang-Maths-Sizing]].