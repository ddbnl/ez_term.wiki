Schedule a widget to be redrawn on the next frame. If you are working with a widget state,
it is usually more convenient to call "state.update" instead of this method. This method
only accepts a full widget path, not an ID.

# Parameters:

- Path of the widget: &str

# Example:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.update_widget("/root/my_layout/my_label");

run(root_widget, state_tree, scheduler);
```