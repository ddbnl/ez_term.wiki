Keyboard selection, unlike mouse selection, requires the configuration of a property. You need
to configure the 'selection_order' property of each widget that should be selectable through keyboard.
This selection order is global over the active screen or popup. The 'down arrow' button on the
keyboard cycles down through the selection order (1 > 2 > 3, etc.). The 'up arrow' button on the
keyboard cycles up (3 > 2 > 1, etc.). If the highest or lowest widget is reached, the selection
cycles back around.

For example, if you have a menu layout and you want to select buttons from top-to-bottom, you
would use:

```YAML
- Layout:
    mode: box
    orientation: vertical
    - Button:
        text: Option 1
        auto_scale_height: true
        selection_order: 1
    - Button:
        text: Option 2
        auto_scale_height: true
        selection_order: 5
    - Button:
        text: Option 3
        auto_scale_height: true
        selection_order: 10
```

![40_ez_lang_keysel](https://user-images.githubusercontent.com/40169436/187441593-e04d3328-7c92-48a2-a86a-ee63bfdb51c4.gif)

Note that we did not use consecutive numbers. Instead we increased the order by 5 each time, so
we can leave some space for possible future widgets.

If we have multiple layouts, we do not reset the selection order. The order is global. So if
we have two layouts:

```YAML
- Layout:
    mode: box
    - Layout:
        mode: box
        orientation: vertical
        - Button:
            text: Left Option 1
            auto_scale_height: true
            selection_order: 1
        - Button:
            text: Left Option 2
            auto_scale_height: true
            selection_order: 5
        - Button:
            text: Left Option 3
            auto_scale_height: true
            selection_order: 10
    - Layout:
        mode: box
        orientation: vertical
        - Button:
            text: Right Option 1
            auto_scale_height: true
            selection_order: 15
        - Button:
            text: Right Option 2
            auto_scale_height: true
            selection_order: 20
        - Button:
            text: Right Option 3
            auto_scale_height: true
            selection_order: 25
```

![41_ez_lang-keysel](https://user-images.githubusercontent.com/40169436/187441629-e4a95b8d-4006-4b42-b1d8-3d44b504f133.gif)

This concludes our overview of EzLang. All the features have been covered. You can use the Reference section to find all possible properties of each widget and layout. You can also look at the Examples section for inspiration on how to put these features to use.

Next we'll continue with the Scheduler. Where EzLang is how you manage your initial UI, the Scheduler is how you manage your UI at runtime. Let's take a look.


# Continue

The general tutorial continues with: [[Scheduler|Tutorial-Scheduler]].