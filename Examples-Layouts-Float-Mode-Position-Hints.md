In this example we'll show of all possible position hints, placing
a label in each corner of the screen and one in the middle.


```YAML
- <MyLabelTemplate@Label>:
    text: hello
    border: True
    auto_scale: true, true

- Layout:
    mode: float
    - MyLabelTemplate:
        id: my_upper_left_label
        pos_hint: left, top
    - MyLabelTemplate:
        id: my_middle_label
        pos_hint: center, middle
    - MyLabelTemplate:
        id: my_lower_left_label
        pos_hint: left, bottom
    - MyLabelTemplate:
        id: my_upper_right_label
        pos_hint: right, top
    - MyLabelTemplate:
        id: my_lower_right_label
        pos_hint: right, bottom

````

```RUST
use ez_term::*;

fn main () {
    let (root_widget, state_tree, mut scheduler) = load_ui();
    run(root_widget, state_tree, scheduler);
}
```

![float_layout_pos_hints](https://user-images.githubusercontent.com/40169436/188271950-c8ca06d4-47cc-47fb-b1ea-2b8989c3a88e.JPG)
