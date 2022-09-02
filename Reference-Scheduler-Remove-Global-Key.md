Remove one specific global key bind.


# Parameters:

- key: KeyCode
- modifiers: Option<Vec<KeyModifiers>>

# Example:

We'll remove the key combination "shift + A" from the global key binds:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();


scheduler.remove_global_key(KeyCode::Char('a'), Some(vec!(KeyModifiers::SHIFT)));

run(root_widget, state_tree, scheduler);
```
