In this example we'll schedule a single-execution task from a callback, which changes a label
after three seconds.

```YAML
- Layout:
    mode: box
    orientation: vertical
    - Button:
        id: my_button
        text: Change text
        auto_scale: true, true
        halign: center
        padding_bottom: 2
    - Label:
        id: my_label
        text: Initial text
        auto_scale: true, true
        halign: center
```

```RUST
use std::time::Duration;
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();


let my_callback = |context: Context| {

    let my_task = |context: Context| {

        let state = context.state_tree.get_mut("my_label").as_label_mut();
        state.set_text("Button was pressed 3 seconds ago!".to_string());
        state.update(context.scheduler);
    };

    let state = context.state_tree.get_mut("my_label").as_label_mut();
    state.set_text("Waiting...".to_string());
    state.update(context.scheduler);

    context.scheduler.schedule_once("my_task", Box::new(my_task), Duration::from_secs(3));
    true
};
let new_callback_config = CallbackConfig::from_on_press(Box::new(my_callback));
scheduler.update_callback_config("my_button", new_callback_config);

run(root_widget, state_tree, scheduler);
```
![47_scheduler_stonce](https://user-images.githubusercontent.com/40169436/188126323-d7868bc0-47e4-457f-b2e4-1b805cfcb3e8.gif)
