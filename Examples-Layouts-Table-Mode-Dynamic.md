In this example we'll create a dynamic table, displaying information
about a shop inventory. The amount of columns is fixed
but the amount of rows will grow based on the widgets we add. We will
not force any column widths or row heights, so their size will be dynamic.

Adding all these widgets is tedious; the table widget is a prime
candidate for programmatically generating widgets. See the scheduler
examples or scheduler tutorial on 'creating widgets programmatically'
for more information on this.

```YAML
- <CustomLabel@Label>:
    auto_scale_height: true
    halign: center

- Layout:
    mode: table
    orientation: lr-tb
    cols: 3
    border: true

    - CustomLabel:
        text: Fruit:
        padding_bottom: 1
    - CustomLabel:
        text: Stock:
        padding_bottom: 1
    - CustomLabel:
        text: Price:
        padding_bottom: 1

    - CustomLabel:
        text: Apple
    - CustomLabel:
        text: 42
    - CustomLabel:
        text: $3

    - CustomLabel:
        text: Orange
    - CustomLabel:
        text: 92
    - CustomLabel:
        text: $2


    - CustomLabel:
        text: Banana
    - CustomLabel:
        text: 12
    - CustomLabel:
        text: $2.50
```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, state_tree, mut scheduler) = load_ui();
    run(root_widget, state_tree, scheduler);
}
```

![table_layout_basic](https://user-images.githubusercontent.com/40169436/188271778-ad02d577-3c35-47c7-8e7f-60de511af973.JPG)
