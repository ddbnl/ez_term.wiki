In this example we'll create a mock app, which will manipulate the UI from a thread using the 
state tree. The mock app will sleep regularly to simulate a long running function. We'll create a UI that
contains a progress bar and a label, and every time we finish sleeping we will update the
progress bar and the label. We will also use an on_finish closure to make the label say
"finished!" when the thread terminates:

```YAML
- Layout:
    mode: box
    orientation: vertical
    - Button:
        id: my_button
        text: Start
        auto_scale: true, true
        halign: center
    - Label:
        id: my_progress_label
        text: Not started.
        auto_scale: true, true
        halign: center
    - ProgressBar:
        id: my_progress_bar
        border: true
```
```RUST
use ez_term::*;
use std::time::Duration;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn mock_app(mut context: ThreadedContext) {

    for x in 1..=5 {
        let state = context.state_tree.get_mut("my_progress_bar").as_progress_bar_mut();
        state.set_value(x*20);
        state.update(&mut context.scheduler);

        let state = context.state_tree.get_mut("my_progress_label").as_label_mut();
        state.set_text(format!("{}%", x*20));
        state.update(&mut context.scheduler);

        std::thread::sleep(Duration::from_secs(1)) };
}


let start_button_callback = |context: Context| {

    let on_finish = |context: Context| {

       let state = context.state_tree.get_mut("my_progress_label").as_label_mut();
       state.set_text("Finished!".to_string());
       state.update(context.scheduler);
    };
    context.scheduler.schedule_threaded(Box::new(mock_app), Some(Box::new(on_finish)));
    true
};

let new_callback_config = CallbackConfig::from_on_press(Box::new(start_button_callback));
scheduler.update_callback_config("my_button", new_callback_config);

run(root_widget, state_tree, scheduler);
```
![50_scheduler_threaded](https://user-images.githubusercontent.com/40169436/188154333-953397f4-6b51-46dd-aafb-9e28f36ff1b2.gif)