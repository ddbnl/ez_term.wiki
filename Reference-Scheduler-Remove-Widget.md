Remove a widget from a layout. Removing a layout will also remove all children of that layout.
You cannot remove the root layout. You cannot remove a modal root, use scheduler.dismiss_modal
instead.


# Parameters:

- ID or path of widget to remove: &str

# Example:

We'll remove labels from a layout from a for loop:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

for x in 1..=10 {

    let label_id = format!("label_{}", x).as_str();
    scheduler.remove_widget(label_id);
}

run(root_widget, state_tree, scheduler);
```