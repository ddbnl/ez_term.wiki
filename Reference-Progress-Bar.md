 # Progress bar:

 A widget with a max- and current value used to display progress


 # Properties


 ## value

 Property that determines the current value; used together with max to determine progress
 (minimum value is always implicitly 0).

 **Property type:**

 usize

 **Possible values:**

 Any usize.

 **Default value:**

 0

 **Usage examples:**

 In EzLang files:
 ```YAML
 - ProgressBar:
     value: 50
 ```

 In code:
 ```RUST
 use ez_term::*;
 let (root_widget, mut state_tree, mut scheduler) = load_ui();
 let state = state_tree.get_mut("my_progress_bar").as_progress_bar_mut();

 state.set_value(50);

 run(root_widget, state_tree, scheduler);
 ```


 ## max

 Maximum value; i.e. value where progress is 100%. Must be larger than 0.

 **Property type:**

 usize

 **Possible values:**

 Any usize > 0.

 **Default value:**

 100

 **Usage examples:**

 In EzLang files:
 ```YAML
 - ProgressBar:
     max: 50
 ```

 In code:
 ```RUST
 use ez_term::*;
 let (root_widget, mut state_tree, mut scheduler) = load_ui();
 let state = state_tree.get_mut("my_progress_bar").as_progress_bar_mut();

 state.set_max(50);

 run(root_widget, state_tree, scheduler);
 ```


 # Default callbacks implementations

 The Progress bar widget does not have any default callback implementations.


 # Available callbacks

 - on_scroll_up
 - on_scroll_down
 - on_hover
 - on_drag
 - on_left_click
 - on_right_click
 - Custom keys
