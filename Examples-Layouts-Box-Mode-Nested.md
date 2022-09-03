This examples uses nested box layouts to divide the screen into four labels.
Nested box layouts are a good way to divide the screen into rectangles.

```YAML
- Layout:
    mode: box
    orientation: horizontal
    - Layout:
        id: my_vertical_box_left
        mode: box
        orientation: vertical
        - Label:
            id: my_upper_left_label
            text: hello
            border: true
        - Label:
            id: my_lower_left_label
            text: hello
            border: true
    - Layout:
        id: my_vertical_box_right
        mode: box
        orientation: vertical
        - Label:
            id: my_upper_right_label
            text: hello
            border: true
        - Label:
            id: my_lower_right_label
            text: hello
            border: true
```
```RUST
use ez_term::*;

fn main () {
    let (root_widget, state_tree, mut scheduler) = load_ui();
    run(root_widget, state_tree, scheduler);
}
```
![box_layout_nested](https://user-images.githubusercontent.com/40169436/188271584-a5001ff7-3f05-452c-a361-09dd68009864.JPG)
