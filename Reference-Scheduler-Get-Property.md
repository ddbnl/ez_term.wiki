Get a reference to a custom property.

# Parameters:

- Name of the custom property: &str

# Example:

We'll retrieve a custom property:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_usize_property("my_property", 10);
let property = scheduler.get_property("my_property");

run(root_widget, state_tree, scheduler);
```
