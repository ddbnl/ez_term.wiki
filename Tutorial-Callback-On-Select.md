This callback is activated when a widget is selected. A selection can occur when the user uses
the keyboard up/down buttons (and the widget has a selection_order) or when the widget is
hovered. Selectable widgets are: buttons, checkboxes, dropdowns, radio buttons and sliders.
Text inputs are selectable by keyboard, but not by mouse hovering; instead they have to be
clicked to be selected. The second argument in a on_select callback is an Option<Coordinates>.
If a widget was selected by keyboard, this argument will be None. If it was selected by mouse,
it will contains the coordinates the mouse click relative to the widget. So if the coordinates
are (3, 2), it means the click was located in the widget on the third pixel from the left and
the second pixel from the top. You can access the coordinates through 'mouse_pos.x' and
'mouse_pos.y'.

To set this callback with a closure:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_callback = move |context: Context, mouse_pos: Option<Coordinates>| {

    true
};
let new_callback_config = CallbackConfig::from_on_select(Box::new(my_callback));
scheduler.update_callback_config("my_button", new_callback_config);
```

To set this callback with a function:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context, mouse_pos: Option<Coordinates>) -> bool {

    true
};
let new_callback_config = CallbackConfig::from_on_select(Box::new(my_callback));
scheduler.update_callback_config("my_button", new_callback_config);
```

# Continue

The general tutorial continues with: [[Callback: On Deselect|Tutorial-Callback-On-Deselect]].