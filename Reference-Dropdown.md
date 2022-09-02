A widget with a list op options (Vec<String>). Initially, only the active option is visible.
When pressed, the full list drops down for the user to choose from.


# Properties


## choice

Property that determines the active option, i.e. current choice.

**Property type:**

String

**Possible values:**

Any string.

**Default value:**

Empty value if allow_none is true, otherwise the first option from the options property.

**Usage examples:**

In EzLang files:
```YAML
- Dropdown:
    choice: my_option_1
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_dropdown").as_dropdown_mut();

state.set_choice("my_option_1");

run(root_widget, state_tree, scheduler);
```


## options

The list of options the user can choose from. If you want to allow an empty choice, set
allow_none to true rather than adding an empty string. A dropdown must have at least one value,
so either this property must be set, or the allow_none property.

**Property type:**

Vec<String>

**Possible values:**

A vector of >0 character Strings.

**Default value:**

Empty vec.

**Usage examples:**

In EzLang files:
```YAML
- Dropdown:
    options: my_option_1, my_option_2, my_option_3
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_dropdown").as_dropdown_mut();

let options = vec!("my_option_1".to_string(),
                   "my_option_2".to_string(),
                   "my_option_3".to_string());
state.set_options(options);

run(root_widget, state_tree, scheduler);
```


## allow_none

If set to true, includes an empty choice in the dropdown. Enabled by default.

**Property type:**

bool

**Possible values:**

- true
- false

**Default value:**

true

**Usage examples:**

In EzLang files:
```YAML
- Dropdown:
    allow_none: false
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_dropdown").as_dropdown_mut();

state.set_allow_none(false);

run(root_widget, state_tree, scheduler);
```


# Default callbacks implementations


## on_left_click

Opens the dropped down menu.


## on_keyboard_enter

Opens the dropped down menu.


# Available callbacks

- on_value_change
- on_keyboard_enter
- on_press
- on_select
- on_deselect
- on_scroll_up
- on_scroll_down
- on_hover
- on_drag
- on_left_click
- on_right_click
- Custom keys
