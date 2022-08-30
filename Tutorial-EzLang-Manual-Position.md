Manual positions can only be used with widgets in a layout in float mode. The properties "x" and
"y" can be used to control one or both positions. It's also possible to use the "pos"
convenience property to set both at the same time in the format "pos: x, y". Let's set a Label
with absolute position:

```YAML
- Layout:
    mode: float
    border: true
    - Label:
        text: Hello world
        pos: 5, 5
        auto_scale: true, true
        border: true
```

![34_ez_lang_abspos](https://user-images.githubusercontent.com/40169436/187438255-7996c23d-39bd-4928-b3e9-49eaf0777253.PNG)

# Continue

The general tutorial continues with: [[EzLang Adjusting Position|Tutorial-EzLang-Adjusting-Position]].