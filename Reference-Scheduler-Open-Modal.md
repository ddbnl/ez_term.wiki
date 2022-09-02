Method that allows you to open a modal (e.g. a popup). To open a modal you need to define a
Layout template in an .ez file. You can then spawn an instance of the template as a modal using
this method. The ID of the layout spawned as a modal will be 'modal', its full path will be
'/root/modal'.

# Parameters:

- Layout template name: &str
- State tree: &mut StateTree

# Example:

We'll create a popup and open it. The popup will have some text and a dismiss button.
First we need to define a Layout template in an .ez file:
```YAML
- <MyPopupTemplate@Layout>:
    mode: float
    size_hint: 0.5, 0.5
    pos_hint: center, middle
    border: true
    - Label:
        text: This is a test popup.
        auto_scale: true, true
        pos_hint: center, top
    - Button:
        id: dismiss_button
        text: Dismiss
        size_hint_x: 1
        auto_scale_height: true
        pos_hint: center, bottom
        selection_order: 1
```
Now we'll spawn the popup from code based on this template.
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

let dismiss = |context: Context| {

    context.scheduler.dismiss_modal(context.state_tree);
    false
};

scheduler.update_callback_config("dismiss_button",
                                 CallbackConfig::from_on_press(Box::new(dismiss)));

scheduler.open_modal("MyPopupTemplate", &mut state_tree);
run(root_widget, state_tree, scheduler);
```
