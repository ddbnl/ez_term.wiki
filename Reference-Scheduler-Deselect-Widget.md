Users can select certain widget types through mouse or keyboard. This method allows deselecting
the current widget programmatically.
For a tutorial on this see: [Managing widget selection](#scheduler_selection)

# Parameters:

This method takes no parameters.

# Example:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.deselect_widget();

run(root_widget, state_tree, scheduler);
```