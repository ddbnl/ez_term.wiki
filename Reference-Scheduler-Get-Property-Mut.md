Get a mutable reference to a  custom property created earlier.

# Parameters:

- Name of the custom property: &str

# Example:

We'll retrieve a custom property and modify it:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_usize_property("my_property", 10);
let property = scheduler.get_property_mut("my_property");
property.set(20);

run(root_widget, state_tree, scheduler);
```