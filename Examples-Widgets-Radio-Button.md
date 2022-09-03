This examples shows how to style and bind callbacks to Radio Buttons.

```YAML
- Layout:
    mode: box
    orientation: vertical
    border: true

    // These are regular radio buttons
    - Layout:
        mode: box
        orientation: horizontal
        auto_scale: true, true
        padding_bottom: 1
        border: true
        - RadioButton:
            active: true
            group: regular
            fg_color: yellow
            selection_order: 1
        - Label:
            text: Option 1
            auto_scale: true, true
            padding_right: 1
        - RadioButton:
            group: regular
            fg_color: yellow
            selection_order: 2
        - Label:
            text: Option 2
            auto_scale: true, true
            padding_right: 1
        - RadioButton:
            group: regular
            fg_color: yellow
            selection_order: 3
        - Label:
            text: Option 3
            auto_scale: true, true

    // These are styled radio buttons
    - Layout:
        mode: box
        orientation: horizontal
        auto_scale: true, true
        padding_bottom: 1
        border: true
        - RadioButton:
            active: true
            group: styled
            fg_color: yellow
            selection_order: 4
            active_symbol: ✓
            inactive_symbol: x
        - Label:
            text: Option 1
            auto_scale: true, true
            padding_right: 1
        - RadioButton:
            group: styled
            fg_color: yellow
            selection_order: 5
            active_symbol: ✓
            inactive_symbol: x
        - Label:
            text: Option 2
            auto_scale: true, true
            padding_right: 1
        - RadioButton:
            group: styled
            fg_color: yellow
            selection_order: 6
            active_symbol: ✓
            inactive_symbol: x
        - Label:
            text: Option 3
            auto_scale: true, true

    // These are Disabled radio buttons
    - Layout:
        mode: box
        orientation: horizontal
        auto_scale: true, true
        padding_bottom: 1
        border: true
        - RadioButton:
            active: true
            group: disabled
            fg_color: yellow
            selection_order: 7
            disabled: true
        - Label:
            text: Option 1
            auto_scale: true, true
            padding_right: 1
        - RadioButton:
            group: disabled
            fg_color: yellow
            selection_order: 8
            disabled: true
        - Label:
            text: Option 2
            auto_scale: true, true
            padding_right: 1
        - RadioButton:
            group: disabled
            fg_color: yellow
            selection_order: 9
            disabled: true
        - Label:
            text: Option 3
            auto_scale: true, true

    // These radio buttons with on_value_change callbacks, they change the label below them
    - Layout:
        mode: box
        orientation: vertical
        auto_scale: true, true
        border: true
        - Layout:
            mode: box
            orientation: horizontal
            auto_scale: true, true
            padding_bottom: 1
            - RadioButton:
                id: my_radio_1
                active: true
                group: callback
                fg_color: yellow
                selection_order: 10
            - Label:
                text: Option 1
                auto_scale: true, true
                padding_right: 1
            - RadioButton:
                id: my_radio_2
                group: callback
                fg_color: yellow
                selection_order: 11
            - Label:
                text: Option 2
                auto_scale: true, true
                padding_right: 1
            - RadioButton:
                id: my_radio_3
                group: callback
                fg_color: yellow
                selection_order: 12
            - Label:
                text: Option 3
                auto_scale: true, true
        - Label:
            text: Choice: Option 1
            id: my_label
            auto_scale: true, true
```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, mut state_tree, mut scheduler) = load_ui();

    for x in 1..=3 {

        let radio_id = format!("my_radio_{}", x);
        let change_label_callback = move |context: Context| {

            let label_state = context.state_tree.get_mut("my_label").as_label_mut();
            label_state.set_text(format!("Choice: Option {}", x));
            label_state.update(context.scheduler);
            false
        };

        let callback_config =
            CallbackConfig::from_on_value_change(Box::new(change_label_callback));
        scheduler.update_callback_config(&radio_id, callback_config);
    }


    run(root_widget, state_tree, scheduler);
}
```

![radio_button](https://user-images.githubusercontent.com/40169436/188275342-ce8165ee-7495-4235-8510-5b2184ce709e.gif)
