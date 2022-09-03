In this example we'll schedule a recurring task that counts inside of a label. When it reaches 5, the 
task is cancelled.

```YAML
- Layout:
    - Label:
        id: my_label
        text: 0
```

```RUST
use ez_term::*;
use std::time::Duration;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

let mut counter: usize = 1;
let my_task = move |context: Context| {

    let state = context.state_tree.get_mut("my_label").as_label_mut();
    state.set_text(format!("Counting {}", counter));
    state.update(context.scheduler);
    counter += 1;
    return if counter <= 5 {
        true
    } else {
        false
    };
};

scheduler.schedule_recurring("my_task", Box::new(my_task), Duration::from_secs(1));

run(root_widget, state_tree, scheduler);
```
![48_scheduler_recurring](https://user-images.githubusercontent.com/40169436/188126898-231b41f1-8eb1-4830-8440-afbc7c62570f.gif)
