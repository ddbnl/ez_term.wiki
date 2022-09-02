A widget representing a numerical value. User can slide left or right to decrease/increase the
value (using left click, mouse drag, or left/right keyboard arrow keys.
Thee slider has a minimum-, maximum-, current- and step value. The step value determines the
amount by which the value can be adjusted; it also determines (together with min and max) how
many possible values there are with the equation: (max - min) / step.
Auto scaling for sliders depends on the amount of possible values; 1 width will be added for
each possible value (the amount of values depends on min, max and step as explained above).


# Properties


## value

Current value of the widget. *Must* be a multiple of the step value, not be higher than the
minimum value, and not be higher than the maximum value. If minimum is 0, maximum is 10,
and step is 5, then value can be 0, 5 or 10.

**Property type:**

usize

**Possible values:**

Multiple of step between minimum and maximum.

**Default value:**

minimum

**Usage examples:**

In EzLang files:
```YAML
- Slider:
    value: 10
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_slider").as_slider_mut();

state.set_value(10);

run(root_widget, state_tree, scheduler);
```


## min

Minimum possible value of the widget. *Must* be a multiple of the step value.

**Property type:**

usize

**Possible values:**

Multiple of step.

**Default value:**

0

**Usage examples:**

In EzLang files:
```YAML
- Slider:
    min: 1
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_slider").as_slider_mut();

state.set_min(1);

run(root_widget, state_tree, scheduler);
```


## max

Maximum possible value of the widget. *Must* be a multiple of the step value.

**Property type:**

usize

**Possible values:**

Multiple of step.

**Default value:**

100

**Usage examples:**

In EzLang files:
```YAML
- Slider:
    max: 50
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_slider").as_slider_mut();

state.set_max(50);

run(root_widget, state_tree, scheduler);
```


## step

Determines the amount by which the value may be adjusted. Keep in mind that the min, max and
value properties must all be multiples of step.

**Property type:**

usize

**Possible values:**

Any usize.

**Default value:**

1

**Usage examples:**

In EzLang files:
```YAML
- Slider:
    step: 5
```

In code:
```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();
let state = state_tree.get_mut("my_slider").as_slider_mut();

state.set_step(5);

run(root_widget, state_tree, scheduler);
```


# Default callbacks implementations


## on_left_click

Instantly sets the slider to the value under the cursor.


## on_drag

Drags the slider along the cursor.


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

