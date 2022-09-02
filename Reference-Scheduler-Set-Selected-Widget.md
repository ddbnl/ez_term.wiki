Users can select certain widget types through mouse or keyboard. This method allows selecting
widgets programmatically.


# Parameters:

- Widget ID or path: &str
- Optional mouse coordinates for selection: Option<Coordinates>

# Example:

We'll select a widget once with no mouse_pos, and once with mouse_pos:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.set_selected_widget("my_button", None);
scheduler.set_selected_widget("my_button", Some(Coordinates::new(3, 1)));

run(root_widget, state_tree, scheduler);
```