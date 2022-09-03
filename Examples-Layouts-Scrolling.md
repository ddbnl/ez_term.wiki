In this example we'll create a vertically growing label with a large amount of text. To always be
to display the entire label, we will enable vertical scrolling on the containing layout:

```YAML
- Layout:
    mode: box
    orientation: vertical
    border: true
    - Layout:
        scroll_y: true
        - Label:
            from_file: lorem_ipsum.txt
            auto_scale_height: true
```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, state_tree, mut scheduler) = load_ui();
    run(root_widget, state_tree, scheduler);
}
```

![scroll](https://user-images.githubusercontent.com/40169436/188272259-71dde594-c9ca-4b4f-8315-601097618a77.gif)



