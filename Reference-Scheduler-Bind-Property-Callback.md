Bind a callback to a property (can be a widget property or a custom property). Whenever the
property value changes, the callback is called. This method only takes a full property path
(e.g. "/root/layout/my_label/width"); it is usually more convenient to get the property from
the widget state, and then call "property.bind".

# Parameters:

- property path: &str
- callback function: Box<dyn FnMut(Context)>

# Example:

Let's bind a property; we'll show how to do it from the scheduler, and how to do it from the
property itself. We'll create a callback that displays the width of a label in its text:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn my_callback(context: Context) {
    let state = context.state_tree.get_mut("my_label").as_label_mut();
    let width = state.get_size().get_width();
    state.set_text(format!("My width is: {}", width));
}

// bind from scheduler
scheduler.bind_property_callback("/root/layout/my_label/width", Box::new(my_callback));

// bind from property
    let state = state_tree.get_mut("my_label").as_label_mut();
    state.size.width.bind(Box::new(my_callback), &mut scheduler);


run(root_widget, state_tree, scheduler);
```