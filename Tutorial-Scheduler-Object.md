The scheduler is an object which you can use in three places: when initializing the UI, when
inside of a callback, and when inside a scheduled function.

### Scheduler at initialization

Here is an example of using the scheduler when initializing the UI:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.set_selected_widget("my_widget", None);

run(root_widget, state_tree, scheduler);
```

Don't worry about the 'set_selected_widget' method for now, we are just looking at accessing the
scheduler. 

### Scheduler in callbacks

When we are inside of a callback, the scheduler is available to us from the context parameter:

```RUST
use ez_term::*;
fn my_callback(context: Context) -> bool {

    context.scheduler.set_selected_widget("my_widget", None);
    true
}
```

### Scheduler in tasks

The same is true from inside a scheduled task:

```RUST
use ez_term::*;
fn my_task(context: Context) {

    context.scheduler.set_selected_widget("my_widget", None);
}
```

Now that we know how to use the scheduler object when initializing the UI, from callbacks, and
from scheduled tasks, we will look at everything we can do with the scheduler. First up: Callbacks.


# Continue

The general tutorial continues with: [[Managing callbacks|Tutorial-Managing-Callbacks]].