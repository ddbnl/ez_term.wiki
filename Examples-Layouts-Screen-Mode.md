This example creates a tabbed layout with two screens. The second screen is
made active initially. As there is no default way for users to switch between
screens, we have to write a callback to do it. For this we will create a button
on each screen, to which we will bind a callback that switches to the other screen.

```YAML
- Layout:
    mode: screen
    - Layout:
        id: screen_1
        mode: box
        orientation: vertical
        - Label:
            text: Hello screen one!
        - Button:
            id: to_screen_2_btn
            text: Go to screen 2
    - Layout:
        id: screen_2
        mode: box
        orientation: vertical
        - Label:
            text: Hello screen two!
        - Button:
            id: to_screen_1_btn
            text: Go to screen 1
```

```RUST
use ez_term::*;

fn main() {
    // We load the UI from the .ez files
    let (root_layout, mut state_tree, mut scheduler) = load_ui();

    // We update the callbacks for the buttons, using the functions defined below
    scheduler.update_callback_config("to_screen_2_btn",
                                     CallbackConfig::from_on_press(Box::new(to_screen_two_callback)));
    scheduler.update_callback_config("to_screen_1_btn",
                                     CallbackConfig::from_on_press(Box::new(to_screen_one_callback)));
    // We run the UI
    run(root_layout, state_tree, scheduler);
}

// We define the callback functions. We could also use closures if we wanted to.
fn to_screen_one_callback(context: Context) -> bool {
    let state = context.state_tree.get_mut("root").as_layout_mut();
    state.set_active_screen("screen_1");
    state.update(context.scheduler);
    true
}

fn to_screen_two_callback(context: Context) -> bool {
    let state = context.state_tree.get_mut("root").as_layout_mut();
    state.set_active_screen("screen_2");
    state.update(context.scheduler);
    true
}
```

![screen_layout](https://user-images.githubusercontent.com/40169436/188271987-f985fba0-d06c-4dd5-8552-65a50c42ba07.gif)
