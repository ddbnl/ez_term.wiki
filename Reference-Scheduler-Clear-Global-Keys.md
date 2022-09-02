Remove all global key binds.
For a tutorial on this see: [Managing callbacks](#scheduler_callbacks)

# Parameters:

This method takes no parameters.

# Example:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();


scheduler.clear_global_keys();

run(root_widget, state_tree, scheduler);
```
