This callback is activated when a widget is selected and the 'enter' key is pressed on the keyboard.

To set this callback with a closure:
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

The general tutorial continues with: [[Callback: On Left Mouse Click|Tutorial-Callback-On-Left-Mouse-Click]].