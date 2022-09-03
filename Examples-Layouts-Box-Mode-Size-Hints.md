In this example we'll recreate a Piet Mondriaan painting using box layouts and size hints.

This is the painting we'll recreate:

![mondriaan](https://user-images.githubusercontent.com/40169436/188271659-39fac7f2-a58f-444b-9d51-ebe6a2b0c2d3.JPG)

```YAML
- <ColoredLayout@Layout>:
    fill: true
    filler_bg_color: white


- Layout:
    mode: box
    orientation: horizontal
    - Layout:
        id: left_half
        mode: box
        orientation: vertical
        size_hint_x: 0.45
        - ColoredLayout:
            size_hint_y: 0.5
            filler_bg_color: red
            padding_bottom: 1
        - ColoredLayout:
            size_hint_y: 0.2
            padding_bottom: 1
        - Layout:
            size_hint_y: 0.3
            - ColoredLayout:
                size_hint_x: 0.2
                filler_bg_color: yellow
                padding_right: 1
            - ColoredLayout:
                size_hint_x: 0.8
    - Layout:
        id: right_half
        mode: box
        orientation: vertical
        size_hint_x: 0.55
        padding_left: 1
        - ColoredLayout:
            size_hint_y: 0.5
            padding_bottom: 1
        - ColoredLayout:
            size_hint_y: 0.2
            padding_bottom: 1
        - Layout:
            size_hint_y: 0.3
            - Layout:
                size_hint_x: 0.6
                orientation: vertical
                - ColoredLayout:
                    size_hint_y: 0.9
                    filler_bg_color: dark_blue
                    padding_bottom: 1
                    padding_right: 1
                - ColoredLayout:
                    size_hint_y: 0.1
                    padding_right: 1
            - ColoredLayout:
                size_hint_x: 0.4
```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, state_tree, mut scheduler) = load_ui();
    run(root_widget, state_tree, scheduler);
}
```
![box_layout_size_hints](https://user-images.githubusercontent.com/40169436/188271663-a92ffe5a-153c-47f9-a18d-528e58636892.JPG)
