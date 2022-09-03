In this example we'll put a label in each corner of the screen
and one in the middle, using only manual positions.

```YAML
- <MyLabelTemplate@Label>:
    text: Test
    border: True
    auto_scale: true, true

- Layout:
    mode: float
    size: 20, 20
    - MyLabelTemplate:
        id: my_upper_left_label
        pos: 0, 0
    - MyLabelTemplate:
        id: my_middle_label
        pos: 7, 9
    - MyLabelTemplate:
        id: my_lower_left_label
        pos: 0, 17
    - MyLabelTemplate:
        id: my_upper_right_label
        pos: 14, 0
    - MyLabelTemplate:
        id: my_lower_right_label
        pos: 14, 17

```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, state_tree, mut scheduler) = load_ui();
    run(root_widget, state_tree, scheduler);
}
```

![float_layout_manual](https://user-images.githubusercontent.com/40169436/188271903-dd5285b2-a227-4f99-94d3-8f16db26aa20.JPG)
