# new_usize_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: usize

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_usize_property("my_property", 1);

run(root_widget, state_tree, scheduler);
```

Now the .ez file:

```YAML
- Layout:
    - ProgressBar:
        value: properties.my_property
```



# new_f64_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: f64

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_f64_property("my_property", 0.5);

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    scroll_y: true
    scroll_start_y: properties.my_property
```



# new_string_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: String

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_string_property("my_property", "Hello world!".to_string());

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    - Label:
        text: properties.my_property
```



# new_bool_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: bool

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_bool_property("my_property", true);

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    - Button:
        disabled: properties.my_property
```


# new_color_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: Color

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_color_property("my_property", Color::Yellow);

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    - Label:
        fg_color: properties.my_property
```



# new_layout_mode_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: LayoutMode

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_layout_mode_property("my_property", LayoutMode::Table);

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    mode: properties.my_property
```


# new_layout_orientation_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: LayoutOrientation

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_layout_orientation_property("my_property", LayoutOrientation::Vertical);

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    orientation: properties.my_property
```


# new_horizontal_alignment_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: HorizontalAlignment

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_horizontal_alignment_property("my_property", HorizontalAlignment::Center);

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    - Label:
        halign: properties.my_property
```



# new_vertical_alignment_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: VerticalAlignment

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_vertical_alignment_property("my_property", VerticalAlignment::Middle);

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    - Label:
        valign: properties.my_property
```



# new_horizontal_pos_hint_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: HorizontalPosHint

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_horizontal_pos_hint_property("my_property",
                                           Some((HorizontalAlignment::Right, 0.75)));

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    mode: float
    - Label:
        pos_hint_x: properties.my_property
```



# new_vertical_pos_hint_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: VerticalPosHint

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_vertical_pos_hint_property("my_property",
                                           Some((VerticalAlignment::Middle, 0.75)));

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    mode: float
    - Label:
        pos_hint_y: properties.my_property
```



# new_size_hint_property:

Create a custom property. You can bind this property to widget properties of the same type;
then when you update the custom property, the widget will update automatically as well.
The name of custom properties may not contain any '/'.
For a tutorial on this see: [Creating custom properties](#scheduler_properties).

## Parameters:

- Name of the new property: &str
- Value of the new property: SizeHint

## Example:

We'll create a custom property and bind it to a widget in an .ez file.
First the code:
```RUST
use ez_term::*;

let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_size_hint_property("my_property", Some(0.75));

run(root_widget, state_tree, scheduler);
```
Now the .ez file:
```YAML
- Layout:
    mode: float
    - Label:
        size_hint_x: properties.my_property
```
