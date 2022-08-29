A checkbox is a clickable switch; it has two states: active and inactive. Bind an 'on_value_change' callback to a checkbox
to make it functional. This will be explained in the callback section of the scheduler (see table of contents), but an example
will be shown here as well.

Checkboxes are always 5 width and 1 height. You can change the look of the checkbox through the 'active_symbol' and 'inactive_symbol' properties.

Here are a few cropped examples with screenshots (see 'examples' for the full functional EzLang/code):

### Active checkbox
```YAML
// This is a regular checkbox
- Label:
    text: Regular:
    auto_scale: true, true
- CheckBox:
    active: true
```

![checkbox_1](https://user-images.githubusercontent.com/40169436/187199232-b5aac9ad-aa8b-4561-aef7-d9b8d884098b.gif)

### Styled checkbox
```YAML
// This is a checkbox with custom symbols and colors; its state is also turned to active.
- Label:
    text: Styled:
    auto_scale: true, true
- CheckBox:
    active_symbol: ✓
    inactive_symbol: x
    fg_color: red
    active: true
```

![checkbox_2](https://user-images.githubusercontent.com/40169436/187199267-bb735dfd-b3c6-46a3-93f9-6707478f6a00.gif)

### Checkbox with callback
```YAML
// This is a checkbox to which we will bind an 'on_value_change' callback. When the value changes
// from on to off or vice versa, the label will change text and color.
- Label:
    text: Callback:
    auto_scale: true, true
- Layout:
    auto_scale: true, true
    - CheckBox:
        id: change_label_checkbox
    - Label:
        id: my_label
        text: Inactive
        fg_color: red
        auto_scale: true, true
```
```RUST
let change_label_callback = |context: Context| {

    let checkbox_state = context.state_tree.get_mut(&context.widget_path)
        .as_checkbox_mut();
    let active = checkbox_state.get_active();
    let (text, color) = if active {
        ("Active".to_string(), Color::Green)
    } else {
        ("Inactive".to_string(), Color::Red)
    };

    let label_state = context.state_tree.get_mut("my_label").as_label_mut();
    label_state.set_text(text);
    label_state.get_color_config_mut().set_fg_color(color);
    label_state.update(context.scheduler);
    false
};
```

![checkbox_3](https://user-images.githubusercontent.com/40169436/187199297-2d93bc82-ddac-4398-a3e5-8b393be0ab17.gif)

# Continue

The general tutorial continues with: [[EzLang RadioButton|Tutorial-EzLang-RadioButton]].