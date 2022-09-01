This callback is activated when a widget is clicked by the left mouse button. Keep in mind that
when a widget is clicked, any layouts underneath it are also clicked. The root layout is the
first to receive the mouse click event, followed by sub layouts, and finally the widget. If any
layout also has this callback bound and returns true, the event is consumed and does not reach further
layouts or widgets.
Note that the mouse_pos parameter is available to you; it contains the
coordinates of the mouse click relative to the widget. So if the coordinates are (3, 2), it
means the click was located in the widget on the third pixel from the left and the second pixel
from the top. You can access the coordinates through 'mouse_pos.x' and 'mouse_pos.y'.
To set this callback with a closure:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_callback = move |context: Context, mouse_pos: Coordinates| {

    true
};
let new_callback_config = CallbackConfig::from_on_left_mouse_click(Box::new(my_callback));
scheduler.update_callback_config("my_label", new_callback_config);
```

To set this callback with a function:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context, mouse_pos: Coordinates) -> bool {

    true
};
let new_callback_config = CallbackConfig::from_on_left_mouse_click(Box::new(my_callback));
scheduler.update_callback_config("my_label", new_callback_config);
```

# Continue

The general tutorial continues with: [[Callback: On Press|Tutorial-Callback-On-Press]].