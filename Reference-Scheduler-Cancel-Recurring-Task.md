Cancel a recurring task. This function is always safe to call, if there's no task to cancel it
will not panic. An alternative way to cancel a recurring task is to return false from the
scheduled function (which is recommended for most use cases. This function lets you cancel a
recurring task 'from the outside'.

# Parameters:

- Scheduled task name: String

# Example:

We'll schedule a recurring task and then cancel it:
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

scheduler.cancel_recurring_task("my_task");
run(root_widget, state_tree, scheduler);
```

