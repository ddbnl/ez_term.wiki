Exit the program gracefully. EzTerm makes several changes to the terminal to display the UI,
so if you do not exit gracefully it may leave the terminal in an unusable state.

# Parameters:

This method takes no parameters.

# Example:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.exit();
```