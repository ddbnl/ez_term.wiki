This callback is activated when the value of a widget has changed. Only widgets with values
support this, which are: checkbox, dropdown, radio button, text input and slider. The only
special case is the radio button; when a radio button is activated, all other radio buttons in
that group are deactivated (because they're mutually exclusive). For radio buttons,
on_value_change is only called when a button becomes *active*.

To set this callback with a closure:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_callback = move |context: Context| {

    true
};
let new_callback_config = CallbackConfig::from_on_value_change(Box::new(my_callback));
scheduler.update_callback_config("my_checkbox", new_callback_config);
```

To set this callback with a function:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context) -> bool {

    true
};
let new_callback_config = CallbackConfig::from_on_value_change(Box::new(my_callback));
scheduler.update_callback_config("my_checkbox", new_callback_config);
```

# Continue

The general tutorial continues with: [[Callback: Custom key binds|Tutorial-Callback-Custom-Key-Binds]].