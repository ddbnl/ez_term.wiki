Update the CallbackConfig of a widget on the next frame. Any callback set on the new callback
config will be set on the existing one (overwriting if one already exists). Any existing
callbacks that are *not* set on the new config are left intact. In other words, this allows
you to set new callbacks without removing the existing ones.


# Parameters:

- Widget ID or path: &str
- New CallbackConfig: CallbackConfig

# Example:

We'll add a callback for a button with id "my_button".
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_callback = |context: Context| {
    let state = context.state_tree.get_mut("my_button").as_button_mut();
    state.set_disabled(true);
    state.update(context.scheduler);
};

let callback_config = CallbackConfig::from_on_press(Box::new(my_callback));
scheduler.update_callback_config("my_button", callback_config);
run(root_widget, state_tree, scheduler);
```
