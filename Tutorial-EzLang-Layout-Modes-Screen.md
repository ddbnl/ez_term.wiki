Screen mode creates screens for you based on child layouts. This means that in screen mode,
you can only add other layouts, not individual widgets. Furthermore, only the root layout is
allowed to be in screen mode. Only the content of the active screen will be shown at any one
time. In effect, screen mode allows you to have multiple root widgets, where each screen is a
root. Of course, in reality we still have only one root. Here is an example of multiple screens:
```YAML
- Layout:
    mode: screen
    active_screen: screen_1
    - Layout:
        id: screen_1
        mode: box
        - Label:
            text: Hello screen one!
    - Layout:
        id: screen_2
        mode: box
        - Label:
            text: Hello screen two!
```
Note that the active_screen property is optional, by default the first screen is active.
Unlike tabs, there is no default way for users to switch between screens. You will have to
write callbacks for this. An example would be switching screen after clicking a button
(for example in a main menu). Callbacks will be discussed later in the Scheduler chapter, but
for reference we'll look at an example of switching screens through a callback. First we'll take the above EzLang example and add a button to each screen to switch between them. Then we'll write the rust code to create the callbacks:

**EzLang**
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
**Rust code**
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
This example used a button callback, but it could of course be any kind of callback or
scheduled task.

![19_ez_lang_screenmode](https://user-images.githubusercontent.com/40169436/187161112-5e0c1a73-a92a-4f5a-9242-e855657446be.gif)


# Continue

The general tutorial continues with: [[EzLang Layout Scrolling|Tutorial-EzLang-Layout-Scrolling]].