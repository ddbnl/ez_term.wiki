This callback is activated when a widget is either clicked by the left mouse button, or
keyboard entered when it is selected. In other words, it is a composite callback containing both
on_keyboard_enter and on_left_mouse_click. This can be useful for example with buttons, where
you want something done regardless of whether the user used his mouse or keyboard to press the
button. To set this callback with a closure:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_callback = move |context: Context| {

    true
};
let new_callback_config = CallbackConfig::from_on_press(Box::new(my_callback));
scheduler.update_callback_config("my_button", new_callback_config);
```
To set this callback with a function:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context) -> bool {

    true
};
let new_callback_config = CallbackConfig::from_on_press(Box::new(my_callback));
scheduler.update_callback_config("my_button", new_callback_config);
```


# Continue

The general tutorial continues with: [[Callback: On Select|Tutorial-Callback-On-Select]].