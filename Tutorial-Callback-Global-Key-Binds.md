There is a global keymap. It functions like the custom keymap, except keys from the global
keymap always have priority in consuming events, and are available in all situations. The
'bind_global_key' function of the scheduler allows you to bind global keys to callbacks. The
'remove_global_key' and 'clear_global_keys' methods allow you to remove one or all global
keybinds.

Let's look at some examples: we want to bind various keys to a callback toggling a checkbox on
or off:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context, keycode: KeyCode) -> bool {

    let checkbox_state = context.state_tree.get_mut("my_checkbox").as_checkbox_mut();
    checkbox_state.set_active(!checkbox_state.get_active());
    checkbox_state.update(context.scheduler);
    true
};


// Bind a simple character
scheduler.bind_global_key(KeyCode::Char('a'), None, Box::new(my_callback));

// Bind a functional key like the Tab key
scheduler.bind_global_key(KeyCode::Tab, None, Box::new(my_callback));

// Bind a modified character
scheduler.bind_global_key(KeyCode::Char('a'), Some(vec!(KeyModifiers::CONTROL)),
                          Box::new(my_callback));

// Bind a double modifier
scheduler.bind_global_key(KeyCode::Char('a'),
                          Some(vec!(KeyModifiers::CONTROL, KeyModifiers::ALT)),
                          Box::new(my_callback));
```

If we now wanted to remove the above keybinds specifically:

```RUST
use ez_term::*;
scheduler.remove_global_key(KeyCode::Char('a'), None);
scheduler.remove_global_key(KeyCode::Tab, None);
scheduler.remove_global_key(KeyCode::Char('a'), vec!(KeyModifiers::CONTROL));
scheduler.remove_global_key(KeyCode::Char('a'), vec!(KeyModifiers::CONTROL, KeyModifiers::ALT));
```

If we wanted to clear all keys:

```RUST
scheduler.clear_global_keys();
```


# Continue

The general tutorial continues with: [[Callback: Property Binds|Tutorial-Callback-Property-Binds]].