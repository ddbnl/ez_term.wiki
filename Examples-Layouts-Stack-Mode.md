In this example we'll create a stack mode layout, and programmatically fill
it with widgets of increasing size, so we can see how the stack layout fits
them inside of the layout. Resizing the window might rearrange the widgets
and shows the usefulness of the stack layout.

Feel free to experiment with the orientation property
to get an idea of the different options.

```YAML
- <MyLabel@Label>:
    size_hint: none, none
    height: 3
    border: true

- Layout:
    mode: stack
    orientation: lr-tb
    border: true
```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, mut state_tree, mut scheduler) = load_ui();

    for x in 1..=30 {
        let new_id = format!("label_{}", x);
        let (new_widget, mut new_states) = scheduler.prepare_create_widget(
             "MyLabel", new_id.as_str(), "root", &mut state_tree);
        new_states.as_label_mut().set_width(x + 2); // +2 width for border
        new_states.as_label_mut().set_text(x.to_string());
        scheduler.create_widget(new_widget, new_states, &mut state_tree);
    }

    run(root_widget, state_tree, scheduler);
}
```

![stack_layout_1](https://user-images.githubusercontent.com/40169436/188271725-e610767b-9a9e-4edc-a174-ce0e843a34ba.JPG)

If we resize the window we see the stack layout at work:

![stack_layout_2](https://user-images.githubusercontent.com/40169436/188271742-2f6ceeb5-b5c5-4dc1-b3e4-3cdd79f6a9fb.JPG)




