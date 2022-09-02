A recurring execution task is executed according to its interval. If the interval is set to
1 second, then the task will be executed every second. The closure or function used to create
this task must return a bool. If 'true' is returned, the function will be scheduled again. If
'false' is returned, the task is dropped and never executed again. To schedule a recurring task
we will use the 'schedule_recurring' method of the scheduler. The first parameter is a &str,
which is the task name. You can use this name to cancel the recurring task manually (as an
alternative to returning 'false' from the function).

Here is an example of updating the text of a label every second; the label text will be
counting along with the seconds. Once 5 is reached we stop executing the task. For this we
can only use a closure, because we cannot capture variables in regular functions:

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

It is of course possible to schedule a task from a callback. For example, scheduling a recurring
task with delay after a button is pushed. We will move the above example into a button "on_press"
callback. Now, the label will not start counting until the user presses a button:

```YAML
- Layout:
    mode: box
    orientation: vertical
    - Button:
        id: my_button
        text: Initial text
        auto_scale: true, true
        halign: center
        padding_bottom: 2
    - Label:
        id: my_label
        text: Initial text
        auto_scale: true, true
        halign: center
```
```RUST
use ez_term::*;
use std::time::Duration;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

let my_callback = |context: Context| {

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
    context.scheduler.schedule_recurring("my_task", Box::new(my_task), Duration::from_secs(1));
    true
};
let new_callback_config = CallbackConfig::from_on_press(Box::new(my_callback));
scheduler.update_callback_config("my_button", new_callback_config);

run(root_widget, state_tree, scheduler);
```
![49_scheduler_recurring](https://user-images.githubusercontent.com/40169436/188126937-50e15a80-6c7b-471c-b84e-a44f105c0fb0.gif)

To cancel a recurring task use the 'cancel_recurring_task' method of the scheduler. Of course,
this only works if called while the task is still running (i.e. it is still returning true). If
the task no longer exists this method will not panic, so it is always safe to try. Example:

```RUST
scheduler.cancel_recurring_task("my_task");
```


# Continue

The general tutorial continues with: [[Threaded Exectution Tasks|Tutorial-Scheduler-Threaded-Execution-Task]].