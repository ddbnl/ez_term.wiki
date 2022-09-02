Method that allows you to schedule a closure or function for recurring execution; it will be
executed on an interval as long as the function keeps returning true.
Only intended for code that returns immediately (like manipulating the UI); to run blocking
app-code, use schedule threaded.
For more a tutorial see: [Recurring execution](#scheduler_tasks_recurring)

# Parameters:

- Scheduled task name: String
- Function: Box<FnMut(Context) -> bool>
- Interval: std::Duration;

# Example:

As an example, we'll create a scheduled task that changes a label text to count time. When 60
seconds have been counted, the function will be cancelled:
```RUST
use std::time::Duration;
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

let counter: usize = 0;
let my_closure = move |context: Context| {
    let state = context.state_tree.get_mut("my_label").as_label_mut();
    state.set_text(format!("Time passed {}", counter));
    state.update(context.scheduler);
    return if counter == 60 {
        false
    } else {
        true
   }
};
scheduler.schedule_recurring("my_task", Box::new(my_closure), Duration::from_secs(1));

run(root_widget, state_tree, scheduler);
```
