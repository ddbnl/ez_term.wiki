This example will show a few dropdowns showing off the different options. There will also be
an example of binding an 'on_value_change' callback to a dropdown.

```YAML
- Layout:
    mode: box
    orientation: vertical
    border: true

    // This is a standard dropdown with four options. The second option is made initially active.
    // An empty options is not allowed.
    - Dropdown:
        choice: Option 2
        options: Option 1, Option 2, Option 3, Option 4
        allow_none: false
        auto_scale: true, true
        padding_bottom: 1
        selection_order: 1

    // This dropdown is similar to that above, but this one allows an empty choice (this is allowed
    // by default).
    - Dropdown:
        options: Option 1, Option 2, Option 3, Option 4
        auto_scale: true, true
        padding_bottom: 1
        selection_order: 2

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
use ez_term::*;

fn main () {
    let (root_widget, mut state_tree, mut scheduler) = load_ui();

    let change_label_callback = |context: Context| {

        let dropdown_state = context.state_tree.get_mut(&context.widget_path)
            .as_dropdown_mut();
        let choice = dropdown_state.get_choice().clone();

        let label_state = context.state_tree.get_mut("my_label").as_label_mut();
        label_state.set_text(choice);
        label_state.update(context.scheduler);
        false
    };

    let callback_config =
        CallbackConfig::from_on_value_change(Box::new(change_label_callback));
    scheduler.update_callback_config("change_label_dropdown", callback_config);

    run(root_widget, state_tree, scheduler);
}
```

![dropdown_example](https://user-images.githubusercontent.com/40169436/188275364-52da7005-14bd-496e-82ef-527eac65f906.gif)
