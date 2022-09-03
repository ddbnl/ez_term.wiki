In this example we'll schedule a single execution task to change a label, with a delay
of three seconds.

```YAML
- Layout:
    - Label:
        id: my_label
        text: Waiting...
```

```RUST
use std::time::Duration;
use ez_term::*;

fn main() {

    let (root_widget, mut state_tree, mut scheduler) = load_ui();

    let my_task = |context: Context| {

        let state = context.state_tree.get_mut("my_label").as_label_mut();
        state.set_text("3 seconds have passed!".to_string());
        state.update(context.scheduler);
    };

    scheduler.schedule_once("my_task", Box::new(my_task), Duration::from_secs(3));
    run(root_widget, state_tree, scheduler);
}
```

![46_scheduler_stonce](https://user-images.githubusercontent.com/40169436/188126276-abfc5bee-907e-4eb9-a4b3-15748ebe7e5c.gif)