This callback is activated when a widget is scrolled down by the mouse. Keep in mind that
when a widget is scrolled, any layouts underneath it are also scrolled. The root layout is the
first to receive the scroll event, followed by sub layouts, and finally the widget. If any
layout returns true, the event is consumed and does not reach further
layouts or widgets. 

To set this callback with a closure:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_callback = move |context: Context| {

    true
};
let new_callback_config = CallbackConfig::from_on_scroll_down(Box::new(my_callback));
scheduler.update_callback_config("my_label", new_callback_config);
```


To set this callback with a function:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context) -> bool {

    true
};
let new_callback_config = CallbackConfig::from_on_scroll_down(Box::new(my_callback));
scheduler.update_callback_config("my_label", new_callback_config);
```

# Continue

The general tutorial continues with: [[Callback: On Value Change|Tutorial-Callback-On-Value-Change]].