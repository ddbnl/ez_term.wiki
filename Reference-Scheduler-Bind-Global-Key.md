Bind a callback to a custom key being pressed anywhere in the UI. Global key binds take
priority over widget key binds.


# Parameters:

- key: KeyCode
- modifiers: Option<Vec<KeyModifiers>>
- callback function: Box<dyn FnMut(Context, KeyCode, KeyModifiers)>

# Example:

We'll bind the key combination "shift + A" to change a label text:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context) {
    let state = context.state_tree.get_mut("my_label").as_label_mut();
    state.set_text("Shift A was pressed!".to_string());
}

scheduler.bind_global_key(KeyCode::Char('a'), Some(vec!(KeyModifiers::SHIFT)),
                          Box::new(my_callback));

run(root_widget, state_tree, scheduler);
