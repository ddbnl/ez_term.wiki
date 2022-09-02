A button that shows a small animation when clicked. Has text and always has a border. Usually
you want to bind an on_press callback to make something happen when pressed.


# Properties


## text

The text that will be displayed in the button. If the button has a height more than 1, it will
wrap text respecting word boundaries.

**Property type:**

String

**Possible values:**

Any String (including unicode)

**Default value:**

Empty string

**Usage examples:**

In EzLang files:
```YAML
- Button:
    text: Press me
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_button").as_button_mut();

state.set_text("Press me".to_string());

run(root_widget, state_tree, scheduler);
```

## flash_fg_color

Foreground color used for the button flash animation shown after the button is clicked.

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

white

**Usage examples:**

In EzLang files:
```YAML
- Layout:
    - Label:
        flash_fg_color: red
```
```YAML
- Layout:
    - Label:
        flash_fg_color: 255, 0, 0
```

In code:
```RUST
use ez_term::*;
use ez_term::GenericState;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_button").as_layout_mut();

// Table properties are wrapping into a TableConfig object, which we have to retrieve
// first:
state.get_color_config_mut().set_flash_fg_color(Color::Red);
state.get_color_config_mut().set_flash_fg_color(Color::from((255, 0, 0)));

run(root_widget, state_tree, scheduler);
```

## flash_bg_color

Background color used for the button flash animation shown after the button is clicked.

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

white

**Usage examples:**

In EzLang files:
```YAML
- Layout:
    - Label:
        flash_bg_color: red
```
```YAML
- Layout:
    - Label:
        flash_bg_color: 255, 0, 0
```

In code:
```RUST
use ez_term::*;
use ez_term::GenericState;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_button").as_layout_mut();

// Table properties are wrapping into a TableConfig object, which we have to retrieve
// first:
state.get_color_config_mut().set_flash_bg_color(Color::Red);
state.get_color_config_mut().set_flash_bg_color(Color::from((255, 0, 0)));

run(root_widget, state_tree, scheduler);
```



# Default callbacks implementations


## on_left_click

Calls the on_press callback.


## on_keyboard_enter

Calls the on_press callback.


## on_press

Button flashes to indicate it has been clicked. This is done by briefly showing the
flash_fg_color and flash_bg_color.



# Available callbacks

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

