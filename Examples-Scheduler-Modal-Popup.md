In this example we'll spawn a popup. We create a base UI, and a Layout template that we will use
to spawn a popup. We'll then spawn this Layout template from code when a button is pressed. The popup
will have a dismiss button with a callback that dismisses the popup.

```YAML
- Layout:
    mode: float
    - Button:
        id: create_button
        text: Create popup
        auto_scale: true, true
        pos_hint: center, middle

- <MyPopup@Layout>:
    mode: box
    orientation: vertical
    size_hint: 0.5, 0.5
    pos_hint: center, middle
    border: true
    - Label:
        text: This is my popup!
        size_hint_y: none
        height: parent.height - parent.dismiss_button.height
        auto_scale_width: true
        halign: center
    - Button:
        id: dismiss_button
        text: Close popup
        auto_scale_height: true
```

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

let create_popup_callback = |context: Context| {

    let dismiss_popup_callback = |context: Context| {
        context.scheduler.dismiss_modal(context.state_tree);
        true
    };

    context.scheduler.open_modal("MyPopup", context.state_tree);
    let callback_config = CallbackConfig::from_on_press(Box::new(dismiss_popup_callback));
    context.scheduler.update_callback_config("dismiss_button", callback_config);
    true
};

let callback_config = CallbackConfig::from_on_press(Box::new(create_popup_callback));
scheduler.update_callback_config("create_button", callback_config);

run(root_widget, state_tree, scheduler);
```
![100_scheduler_modals](https://user-images.githubusercontent.com/40169436/188174286-d4987ff3-7fd6-416c-899c-32a985af0036.gif)