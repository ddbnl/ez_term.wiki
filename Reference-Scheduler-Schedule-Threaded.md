Method that allows you to schedule a closure or function for threaded execution. This allows
you to run code that does not return immediately (like your app code). You can use the
state tree from the threaded function to manipulate the UI, but the scheduler will not be
available from a thread. A hashmap with custom properties is also available.
For more a tutorial see: [Threaded execution](#scheduler_tasks_threaded)

# Parameters:

- Threaded function: Box<dyn FnOnce(HashMap<String, EzProperty>, StateTree) + Send>
- On_finish callback function: Option<Box<FnMut(Context)>>>

# Example:

We'll schedule a counter function that does not return immediately:
```RUST
use std::time::Duration;
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

fn example_app(mut properties: EzPropertiesMap, mut state_tree: StateTree) {

    let state = state_tree.get_mut("my_label").as_label_mut();
    for x in 1..10 {
        state.set_text(format!("Time passed {}", x));
        std::thread::sleep(Duration::from_secs(1))
    };
}

fn on_finish_callback(context: Context) {
    let state = state_tree.get_mut("my_label").as_label_mut();
    state.set_text("Finished!".to_string());
}

scheduler.schedule_threaded(Box::new(example_app), Some(Box::new(on_finish_callback)));
run(root_widget, state_tree, scheduler);
```