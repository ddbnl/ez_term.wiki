Forces a global screen redraw (though only changed pixels will actually be redrawn). While this
method if exposed to give you the option to use it, this is generally not recommended for
performance reasons. It's preferred to call updates on changed widgets, rather than global
redraws.

# Parameters:

This method takes no parameters.

# Example:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.force_redraw();

run(root_widget, state_tree, scheduler);
```
