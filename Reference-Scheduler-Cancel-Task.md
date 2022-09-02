Cancel a run-once task. This of course only works if called before the task was executed (possible
if it had a delay). This function is always safe to call, if there's no task to cancel it will
not panic.

# Parameters:

- Scheduled task name: String

# Example:

We'll schedule a run-once task and then cancel it:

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

scheduler.cancel_task("my_task");
run(root_widget, state_tree, scheduler);
```
