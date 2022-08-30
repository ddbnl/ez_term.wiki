It is possible to set an absolute size for widgets manually. Keep in mind that size_hint will
overwrite any manual sizes, so it has to be turned off in those cases. Let's say you want a
button to always have 10 width and 3 height:

```YAML 
- Layout:
    mode: box
    - Button:
        text: Click me
        size_hint: none, none
        size: 15, 7
```

![27_ez_lang_mansize](https://user-images.githubusercontent.com/40169436/187420537-2c4a739f-d0c2-4ae4-948c-70a56fcc68e8.PNG)

The button will now always be fixed in size. It is of course possible to use absolute size
for only one axis, while the other axis uses size_hint or auto_scale:

```YAML
- Layout:
    mode: box
    - Button:
        text: Click me
        size_hint_y: none
        height: 3
```

![28_ez_lang_mansize](https://user-images.githubusercontent.com/40169436/187420559-4c789a3f-5025-4328-b1ff-dccd67b08076.PNG)

The button will now be fixed to height 3, but its width will scale to the width of the parent
layout (because the default is "size_hint: 1, 1").

# Continue

The general tutorial continues with: [[EzLang Positioning|Tutorial-EzLang-Positioning]].