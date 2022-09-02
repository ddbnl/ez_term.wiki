It is possible to create custom EzTerm properties. You can then bind widget properties to these
custom properties, so that when the custom property is updated the widget will automatically be
updated as well. This is useful when executing your personal app code in a scheduled
background task (see above chapter). If you have a variable in your app that you always want to
see in the UI, you would have to write code that constantly changes the UI when your variable
changes. Instead, you can change your app variable to be an EzProperty; this way, the UI will
be automatically updated.

In order for this to work, the type of the custom property must be the same
as the type of the widget property. The exception is if the widget property is of the String
type (like the Label Text property), because every property can be converted to a String.


Here is the shortest possible example, binding a custom usize property to a progress bar; first
the code, where we register a new custom property:

```RUST
use ez_term::*;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_usize_property("my_progress", 0);

run(root_widget, state_tree, scheduler);
```

Now the .ez file, where we bind the custom property to the progress bar:
```YAML
- Layout:
    - ProgressBar:
        value: properties.my_progress
```

![52_scheduler_custom_prop](https://user-images.githubusercontent.com/40169436/188166087-5205907f-0b61-434f-8662-219377fcc8d6.png)

Using the above code, we have created and bound a custom property. Let's look at how to actually
use it. We will create an entire mock app, meaning both the UI and personal app code in the form
of a long running function. When clicking a button, our personal app code will run, and slowly
fill up a progress bar to show our user how far along our function is. Here is our .ez file:

```YAML
- Layout:
    mode: box
    orientation: vertical
    - Button:
        id: my_button
        text: Start
        auto_scale: true, true
        halign: center
    - Label:
        id: my_progress_label
        text: properties.my_progress
        auto_scale: true, true
        halign: center
    - ProgressBar:
        id: my_progress_bar
        value: properties.my_progress
        border: true
```

Our progress bar and label both bind to a custom property called "my_progress". Even though
"my_progress" will be a usize property, we can bind the text property to it because a String
property can bind to everything. Now we write the code that creates the custom property, our
mock app code, and a callback for the button to start our app:

```RUST
use ez_term::*;
use std::time::Duration;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

// We must register our custom property!
scheduler.new_usize_property("my_progress", 0);

fn mock_app(mut context: ThreadedContext) {

   for x in 1..=5 {
       let my_progress = context.scheduler.get_property_mut("my_progress");
       my_progress.as_usize_mut().set(x*20);
       std::thread::sleep(Duration::from_secs(1)) };
}

let start_button_callback = |context: Context| {

    context.scheduler.schedule_threaded(Box::new(mock_app), None);
    true
};

let new_callback_config = CallbackConfig::from_on_press(Box::new(start_button_callback));
scheduler.update_callback_config("my_button", new_callback_config);

run(root_widget, state_tree, scheduler);
```

As you can see, we update the "my_progress" custom property in our mock app. When we do this,
the progress bar and the label will update automatically too, because we bound their properties
to the custom property. If you imagine that our mock app needed a usize variable to function
anyway, then we saved ourselves some effort by replacing the usize variable with an EzTerm usize
property, and binding it to the UI for automatic updates.

You can access custom properties outside of threads through the scheduler.get_property(name)
and scheduler.get_property_mut(name) methods:

![53_scheduler_custom_prop](https://user-images.githubusercontent.com/40169436/188166134-41d55703-1fd0-45ec-a313-ed1a1395f348.gif)

```RUST
use ez_term::*;
use std::time::Duration;
let (root_widget, mut state_tree, mut scheduler) = load_ui();

scheduler.new_usize_property("my_progress", 0);
let property = scheduler.get_property("my_progress");
let property_mut = scheduler.get_property_mut("my_progress");
property_mut.as_usize_mut().set(10);

run(root_widget, state_tree, scheduler);
```

The following functions are available from the scheduler to create custom properties:

- new_usize_property(name: &str, value: usize)
- new_f64_property(name: &str, value: f64)
- new_string_property(name: &str, value: String)
- new_bool_property(name: &str, value: bool)
- new_color_property(name: &str, value: Color)
- new_layout_mode_property(name: &str, value: LayoutMode)
- new_layout_orientation_property(name: &str, value: LayoutOrientation)
- new_vertical_alignment_property(name: &str, value: VerticalAlignment)
- new_horizontal_alignment_property(name: &str, value: HorizontalAlignment)
- new_vertical_pos_hint_property(name: &str, value: VerticalPosHint)
- new_horizontal_pos_hint_property(name: &str, value: HorizontalPosHint)
- new_size_hint_property(name: &str, value: SizeHint)


# Continue

The general tutorial continues with: [[Modals|Tutorial-Scheduler-Modals]].