In this example we'll create a mock app, which will manipulate the UI from a thread using a custom
property. The mock app will sleep regularly to simulate a long running function. We'll create a UI that
contains a progress bar and a label, and every time we finish sleeping we will update the
progress bar and the label. We will also use an on_finish closure to make the label say
"finished!" when the thread terminates (if you do not want an on_finish function, just pass "None"):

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
        text: properties.my_progress
        auto_scale: true, true
        halign: center
    - ProgressBar:
        id: my_progress_bar
        value: properties.my_progress
        border: true
```

```RUST
use ez_term::*;
use std::time::Duration;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

// We must register our custom property!
scheduler.new_usize_property("my_progress", 0);

fn mock_app(mut context: ThreadedContext) {

   for x in 1..=5 {
       let my_progress = context.scheduler.get_property_mut("my_progress");
       my_progress.as_usize_mut().set(x*20);
       std::thread::sleep(Duration::from_secs(1)) };
}

let start_button_callback = |context: Context| {

    context.scheduler.schedule_threaded(Box::new(mock_app), None);
    true
};

let new_callback_config = CallbackConfig::from_on_press(Box::new(start_button_callback));
scheduler.update_callback_config("my_button", new_callback_config);

run(root_widget, state_tree, scheduler);
```
![51_scheduler_threaded](https://user-images.githubusercontent.com/40169436/188154912-dd56c8a7-9311-4996-a27a-c2a246cf1105.gif)