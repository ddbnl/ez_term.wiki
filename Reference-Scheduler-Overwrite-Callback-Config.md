Replace the entire CallbackConfig of a widget on the next frame. You can pass an empty
CallbackConfig to remove all callbacks for a widget.

# Parameters:

- Widget ID or path: &str
- New CallbackConfig: CallbackConfig

# Example:

We'll remove any existing callbacks by overwriting with an empty CallbackConfig for a button
with id "my_button".
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

let callback_config = CallbackConfig::default();
scheduler.overwrite_callback_config("my_button", callback_config);
run(root_widget, state_tree, scheduler);
```
