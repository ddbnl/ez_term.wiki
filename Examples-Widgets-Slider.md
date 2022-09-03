This examples shows how to style and bind callbacks to sliders.

```YAML
- Layout:
    mode: table
    orientation: lr-tb
    cols: 2
    border: true

    // This is a regular slider
    - Label:
        text: Regular:
        auto_scale: true, true
        padding_right: 1
    - Slider:
        min: 0
        max: 100
        step: 5
        value: 50
        padding_bottom: 1
        selection_order: 1
        auto_scale: true, true

    // This is a disabled slider
    - Label:
        text: Disabled:
        auto_scale: true, true
        padding_right: 1
    - Slider:
        min: 0
        max: 100
        step: 5
        disabled: true
        value: 50
        padding_bottom: 1
        selection_order: 2
        auto_scale: true, true

    // This is a slider with a hovering value label
    - Label:
        text: With label:
        auto_scale: true, true
        padding_right: 1
    - Layout:
        mode: float
        auto_scale: true, true

        - Label:
            id: my_label
            text: parent.label_slider.value
            x: ( parent.label_slider.width - 1 ) * (parent.label_slider.value / (parent.label_slider.max - parent.label_slider.min))
            y: 0
            auto_scale: true, true
        - Slider:
            id: label_slider
            pos: 0, 1
            min: 0
            max: 100
            step: 5
            value: 50
            padding_bottom: 1
            selection_order: 3
            auto_scale: true, true

    // This is a slider with a synced text input; the user can use either one to set the value
    - Label:
        text: With text input:
        auto_scale: true, true
        padding_right: 1
    - Layout:
        mode: box
        orientation: horizontal
        auto_scale: true, true
        - Slider:
            id: input_slider
            min: 0
            max: 100
            step: 5
            value: 50
            padding_bottom: 1
            selection_order: 4
            auto_scale: true, true
            padding_right: 1
        - TextInput:
            id: my_input
            text: parent.input_slider.value
            size_hint_x: none
            width: 4
            max_length: 3

```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, mut state_tree, mut scheduler) = load_ui();



    // Let's write the callback that syncs a new text input value to the slider
    let sync_slider_callback = |context: Context| {

        let input_state = context.state_tree.get_mut("my_input")
            .as_text_input_mut();
        let mut value = input_state.get_text();
        if value.is_empty() {
            return false
        }

        let slider_state = context.state_tree.get_mut("input_slider")
            .as_slider_mut();
        match value.trim().parse() {
            Ok(i) => {
                if i != slider_state.get_value() {
                    slider_state.set_value(i);
                    slider_state.update(context.scheduler);
                }
            },
            Err(_) => {
                let old_value = slider_state.get_value();
                let input_state = context.state_tree.get_mut("my_input")
                    .as_text_input_mut();
                input_state.set_text(old_value.to_string());
                input_state.update(context.scheduler);
            }
        }
        false
    };
    let callback_config =
        CallbackConfig::from_on_value_change(Box::new(sync_slider_callback));
    scheduler.update_callback_config("my_input", callback_config);

    run(root_widget, state_tree, scheduler);
}
```

![slider](https://user-images.githubusercontent.com/40169436/188275579-2b61d725-3e10-4eb3-91ea-c2fbf405d846.gif)
