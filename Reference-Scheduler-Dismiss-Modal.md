Dismiss the open modal. Can always be called safely even if one no longer exists (though this
does trigger a screen redraw so try to avoid that).
For a tutorial on modals see: [Managing popups](#scheduler_modals)

# Parameters:

- State tree: &mut StateTree

# Example:

We'll dismiss any open modal:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.dismiss_modal(&mut state_tree);
run(root_widget, state_tree, scheduler);
```