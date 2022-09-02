Method that allows you to schedule a closure or function for single execution after a delay
(which can be 0).
Only intended for code that returns immediately (like manipulating the UI); to run blocking
app-code, use schedule threaded.
For a tutorial see: [Single execution](#scheduler_tasks_single).

# Parameters:

- Scheduled task name: String
- Function: Box<FnMut(Context)>
- Delay: std::Duration;

# Example:

As an example, we'll create a scheduled task that changes a label text:
```RUST
use std::time::Duration;
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_closure = |context: Context| {
    let state = context.state_tree.get_mut("my_label").as_label_mut();
    state.set_text("New text!".to_string());
    state.update(context.scheduler);
};
scheduler.schedule_once("my_task", Box::new(my_closure), Duration::from_secs(0));

run(root_widget, state_tree, scheduler);
```