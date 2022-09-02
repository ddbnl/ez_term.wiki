Widgets can be selected by the user by mouse hover and up/down arrow keyboard keys (as long as
the widget has the 'selection_order' property set). Widgets can only be selected if they're
selectable in general; selectable widgets are:
- Layout (when scrolling or when tabbed)
- Button
- Checkbox
- Radio button
- Dropdown
- Slider
- Text input (selectable by keyboard up/down or mouse click, not hover)

Only one selection can be active at any time. You can control selection from code as well,
using scheduler.set_selected_widget and scheduler.deselect_widget:


### Selecting

A widget can be selected through code. You have to pass the widget path or ID (must be globally
unique), and an optional mouse_pos parameter. As selection can occur through the mouse, you have
the option of passing custom coordinates, or just passing None.

Let's select a text input from code on the first character (position (1, 1):

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.set_selected_widget("my_text_input", Some(Coordinates::new(1, 1)));

run(root_widget, state_tree, scheduler)
```

If we don't care about coordinates it could look like this:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.set_selected_widget("my_text_input", None);

run(root_widget, state_tree, scheduler)
```

### Deselection

To deselect a widget from code we do not need any parameters. Only one widget can be selected at
any time, so deselect simply deselects any active selection, or does nothing if there is no
selection. It's always safe to call this method.

Let's deselect:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.deselect_widget();

run(root_widget, state_tree, scheduler)
```


# Continue

The general tutorial continues with: [[Default global (key)binds|Tutorial-Default-Global-Binds]].