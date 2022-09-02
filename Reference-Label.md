A widget that displays (colored) text.


# Properties


## text

The text that will be displayed in the label. If the label has a height more than 1, it will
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
- Label:
    text: Hello world!
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_label").as_label_mut();

state.set_text("Hello world!".to_string());

run(root_widget, state_tree, scheduler);
```


## from_file

Label will display text loaded from this file path. Overwrites the text property if set. The
file content will be merged into your binary, so you do not need to ship the text file with
your binary. The file path you use must be relative to the folder specified in your
EZ_FOLDER environment variable.

**Property type:**

String

**Possible values:**

Any file path to a text file.

**Default value:**

Empty string

**Usage examples:**

In EzLang files:
```YAML
- Label:
    from_file: ./my_text_file.txt
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_label").as_label_mut();


state.set_from_file("./my_text_file.txt");
run(root_widget, state_tree, scheduler);
```


# Default callbacks implementations

The Label widget does not have any default callback implementations.


# Available callbacks

- on_scroll_up
- on_scroll_down
- on_hover
- on_drag
- on_left_click
- on_right_click
