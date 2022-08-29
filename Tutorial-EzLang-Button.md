Clickable button; displays a small animation when clicked. Bind an 'on_press' callback to a button
to make it functional. Callbacks are explained in details the scheduler chapter, but an example will be shown here.
Buttons always have borders, so the effective height and width (i.e. surface for button text) are always 2 pixels smaller.

Here are a few cropped examples with screenshots (see 'examples' for the full functional EzLang/code):

### Auto scaling button
```YAML
// This is a button with auto scale enabled. This way it will not take up any more space than needed.
// Keep in mind that since auto scale width is enabled, the button will always be height 1. Check the next button
// for multi line button text.
- Button:
    text: Scaled button
    auto_scale: true, true
    fg_color: yellow
```

![button_1](https://user-images.githubusercontent.com/40169436/187184687-1c512105-5c1c-4f9c-b7a7-9dcf168a65c7.gif)

### Multi line button
```YAML
// This button has multi-line text.
- Button:
    text: Multi Line
    size_hint_x: none
    width: 9
    auto_scale_height: true
    fg_color: yellow
```

![button_2](https://user-images.githubusercontent.com/40169436/187184711-b84fe48d-4a7c-4ec5-9b26-d327a019694d.gif)

### Enabled and disabled button
```YAML
// This is a layout with a normal button and a disabled button. We'll give the enabled button a color so it's easier
// for the user to see what is enabled and what is disabled.
- Layout:
    auto_scale: true, true
    - Button:
        text: Enabled button
        auto_scale: true, true
        fg_color: yellow
    - Button:
        text: Disabled button
        auto_scale: true, true
        fg_color: yellow
        disabled: true
```

![button_3](https://user-images.githubusercontent.com/40169436/187184745-cdee9588-04e8-49b2-90da-35b2c3eacdf4.gif)

### Button with callback
```YAML
// Buttons are of course only useful if bound to a callback. We'll bind this button to a callback that changes the
// text of the label next to it (see button_example.rs).
- Layout:
    auto_scale: true, true
    - Button:
        id: change_label_button
        text: Change label
        auto_scale: true, true
        fg_color: yellow
        selection_order: 1
    - Label:
        id: my_label
        text: Original text
        auto_scale: true, true
        valign: middle
```
```RUST
let change_label_callback = |context: Context| {
    let state = context.state_tree.get_mut("my_label").as_label_mut();
    state.set_text("Button was clicked!".to_string());
    state.update(context.scheduler);
    false
};
```

![button_4](https://user-images.githubusercontent.com/40169436/187184766-69bf1e2f-8d81-4896-8132-fb807b4ed675.gif)

# Continue

The general tutorial continues with: [[EzLang Checkbox|Tutorial-EzLang-Checkbox]].