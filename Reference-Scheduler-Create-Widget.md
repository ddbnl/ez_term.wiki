Create a widget from a template or base widget type and add it to a layout. This allows you to
create widgets from code.


# Parameters:

- Widget type or template: &str
- ID of new widget: &str
- ID or path of parent layout: &str
- State tree: &mut StateTree

# Example:

We'll add labels to a layout from a for loop; after creating the labels we'll alter the text of
each label based on the for loop number:

```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

let parent_id = "my_layout";

for x in 1..=10 {

    let new_id = format!("label_{}", x).as_str();
    let (new_widget, mut new_states) =
            scheduler.prepare_create_widget("Label", new_id, parent_id, &mut state_tree);

    new_states.as_label_mut().set_text(format!("Hello world {}!", x));

    scheduler.create_widget(new_widget, new_states, &mut state_tree);

}

run(root_widget, state_tree, scheduler);
```