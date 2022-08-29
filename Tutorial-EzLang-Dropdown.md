A dropdown is a list of items (including an optional empty choice). Initially, only the active
choice is displayed. When clicked, a dropdown list becomes visible, from which the user can
choose a new option. Use the 'options' EzLang property to set the possible choices. Use the
'allow_none' EzLang property to enable or disable an empty choice. Use the 'choice' EzLang
property to set the initial choice; if you don't do this, the empty choice will be active if
'allow_none' is true; if not, then the first option will be active by default.

The dropdown becomes useful when an 'on_value_change' callback is bound to it. We will discuss
callbacks in detail in the scheduler chapter, but we'll show an example here.

Here are a few cropped examples with screenshots (see 'examples' for the full functional EzLang/code):

### Dropdown without empty choice
```YAML
// This is a standard dropdown with four options. The second option is made initially active.
// An empty options is not allowed.
- Dropdown:
    choice: Option 2
    options: Option 1, Option 2, Option 3, Option 4
    allow_none: false
    auto_scale: true, true
    padding_bottom: 1
    selection_order: 1
```

### Dropdown with empty choice
```YAML
// This dropdown is similar to that above, but this one allows an empty choice (this is allowed
// by default).
- Dropdown:
    options: Option 1, Option 2, Option 3, Option 4
    auto_scale: true, true
    padding_bottom: 1
    selection_order: 2
```

### Dropdown with callback
```YAML
// This dropdown will have an 'on_value_change' callback bound to it, which will change the
// label next to it to reflect the current choice.
- Layout:
    auto_scale: true, true
    - Dropdown:
        id: change_label_dropdown
        options: Option 1, Option 2, Option 3, Option 4
        auto_scale: true, true
        selection_order: 3
    - Label:
        id: my_label
        auto_scale: true, true
        valign: middle
```
```RUST
let change_label_callback = |context: Context| {

    let dropdown_state = context.state_tree.get_mut(&context.widget_path)
        .as_dropdown_mut();
    let choice = dropdown_state.get_choice().clone();

    let label_state = context.state_tree.get_mut("my_label").as_label_mut();
    label_state.set_text(choice);
    label_state.update(context.scheduler);
    false
};
```

# Continue

The general tutorial continues with: [[EzLang Slider|Tutorial-EzLang-Slider]].