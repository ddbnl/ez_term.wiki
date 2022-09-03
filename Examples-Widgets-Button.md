This example will show a few different ways to use buttons, including binding a callback
to one. Check the comments above the different buttons for more info.

```YAML
- Layout:
    mode: box
    orientation: vertical
    border: true

    // This is a button with auto scale enabled. This way it will not take up any more space than needed.
    // Keep in mind that since auto scale width is enabled, the button will always be height 1. Check the next button
    // for multi line button text.
    - Button:
        text: Scaled button
        auto_scale: true, true
        fg_color: yellow
        selection_order: 1

    // This button has multi-line text.
    - Button:
        text: Multi Line
        size_hint_x: none
        width: 9
        auto_scale_height: true
        fg_color: yellow
        selection_order: 2


    // This is a layout with a normal button and a disabled button. We'll give the enabled button a color so it's easier
    // for the user to see what is enabled and what is disabled.
    - Layout:
        auto_scale: true, true
        - Button:
            text: Enabled button
            auto_scale: true, true
            fg_color: yellow
            selection_order: 3
        - Button:
            text: Disabled button
            auto_scale: true, true
            disabled: true
            fg_color: yellow
            selection_order: 4

    // Buttons are of course only useful if bound to a callback. We'll bind this button to a callback that changes the
    // text of the label next to it (see button_example.rs).
    - Layout:
        auto_scale: true, true
        - Button:
            id: change_label_button
            text: Change label
            auto_scale: true, true
            fg_color: yellow
            selection_order: 5

        - Label:
            id: my_label
            text: Original text
            auto_scale: true, true
            valign: middle
            selection_order: 6
```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, mut state_tree, mut scheduler) = load_ui();

    let change_label_callback = |context: Context| {
        let state = context.state_tree.get_mut("my_label").as_label_mut();
        state.set_text("Button was clicked!".to_string());
        state.update(context.scheduler);
        false
    };
    let callback_config =
        CallbackConfig::from_on_press(Box::new(change_label_callback));
    scheduler.update_callback_config("change_label_button", callback_config);

    run(root_widget, state_tree, scheduler);
}
```

![button_example](https://user-images.githubusercontent.com/40169436/188274892-ea56fc36-5cdd-4a7d-837f-c135d5f0e43d.gif)
