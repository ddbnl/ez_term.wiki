An interactive textbox. User can select it through keyboard up/down (if selection_order) is set,
or by clicking in the textbox. A cursor will appear and the user can type text, or
backspace/delete text.


# Properties


## text

The current text of the textbox.

**Property type:**

String

**Possible values:**

Any string.

**Default value:**

Empty String.

**Usage examples:**

In EzLang files:
```YAML
- TextInput:
    text: Hello world!
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_text_input").as_text_input_mut();

state.set_text("Hello world!".to_string());

run(root_widget, state_tree, scheduler);
```


## max_length

Maximum amount of allowed characters. When reached, typing in the texbox does nothing. If set to
0 then the max_length is infinite.

**Property type:**

usize

**Possible values:**

Any usize (0 means infinite)

**Default value:**

0 (infinite)

**Usage examples:**

In EzLang files:
```YAML
- TextInput:
    max_length: 100
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_text_input").as_text_input_mut();

state.set_max_length(100);

run(root_widget, state_tree, scheduler);
```


## cursor_color

Color used for the cursor of the text input.

**Property type:**

Color

**Possible values:**

- RGB value: 0-255, 0-255, 0-255
- Color words:
    - black
    - blue
    - dark_blue
    - cyan
    - dark_cyan
    - green
    - dark_green
    - grey
    - dark_grey
    - magenta
    - dark_magenta
    - red
    - dark_red
    - white
    - yellow
    - dark_yellow

**Default value:**

dark_yellow

**Usage examples:**

In EzLang files:
```YAML
- Layout:
    - Label:
        cursor_color: red
```
```YAML
- Layout:
    - Label:
        cursor_color: 255, 0, 0
        border: true
```

In code:
```RUST
use ez_term::*;
use ez_term::GenericState;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_layout").as_layout_mut();

// Table properties are wrapping into a TableConfig object, which we have to retrieve
// first:
state.get_color_config_mut().set_cursor_fg_color(Color::Red);
state.get_color_config_mut().set_cursor_fg_color(Color::from((255, 0, 0)));

run(root_widget, state_tree, scheduler);
```



# Default callbacks implementations


## on_left_click

Calls on-select.


## on_select

Enters text editing mode.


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
