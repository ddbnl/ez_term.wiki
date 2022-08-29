The text input is essentially an interactive Label. The user can select the input through mouse or
keyboard, and then type content into it. Selecting the widget will spawn a cursor that the user
can control with the left/right buttons. Backspace and delete will remove content as expected.
If the text of the input grows larger than the widget, the view will automatically move with
the cursor.

Here are a few cropped examples with screenshots (see 'examples' for the full functional EzLang/code):


### Regular input
```YAML
// This is a regular text input. It can be selected by mouse or keyboard and typed into.
- TextInput:
    id: regular_input
    text: Regular input
    padding_bottom: 1
    size_hint_x: 0.5
```

![text_input_1](https://user-images.githubusercontent.com/40169436/187175774-76a3eda1-0c58-4563-988e-403dbacf24ef.gif)

### Limited input
```YAML
// This input has a maximum length, which when reached blocks the user from typing more text
- TextInput:
    id: limited_input
    text: Limited input
    max_length: 20
    padding_bottom: 1
    size_hint_x: 0.5
```

![text_input_2](https://user-images.githubusercontent.com/40169436/187175803-463c575f-bcc0-4fa6-ae0a-a7a5a45df46a.gif)

### Disabled input
```YAML
// This input is disabled, it cannot be used.
- TextInput:
   id: disabled_input
   text: Disabled input
   disabled: true
   padding_bottom: 1
   size_hint_x: 0.5
```

![text_input_3](https://user-images.githubusercontent.com/40169436/187175846-8093e7f2-2235-41ba-95e0-5a364d9ff3ea.gif)

### Input with callbacks
```YAML
// This input has two callbacks bound to it; the 'on_value_change' callback changes the label below it to mirror
// the new text. The 'on_keyboard_enter' callback adds "CONFIRMED" to the label below it when the user presses
// enter.
- Layout:
    mode: box
    orientation: vertical
    size_hint_y: none
    height: parent.height - parent.regular_input.height - parent.limited_input.height - parent.disabled_input.height
    - TextInput:
        id: my_input
        text:
        size_hint_x: 0.5
    - Label:
        id: my_label
        size_hint_x: 0.5
        size_hint_y: none
        height: parent.height - parent.my_input.height

```
```RUST
    // First we write the mirroring on_value_change callback
    let change_label_callback = |context: Context| {

        let input_state = context.state_tree.get_mut("my_input")
            .as_text_input_mut();
        let text = input_state.get_text();
        let label_state = context.state_tree.get_mut("my_label").as_label_mut();
        label_state.set_text(text);
        label_state.update(context.scheduler);
        false
    };
    let callback_config =
        CallbackConfig::from_on_value_change(Box::new(change_label_callback));
    scheduler.update_callback_config("my_input", callback_config);

    // Now we write the confirming on_keyboard_enter callback
    let confirm_label_callback = |context: Context| {

        let input_state = context.state_tree.get_mut("my_input")
            .as_text_input_mut();
        let text = format!("{} CONFIRMED!", input_state.get_text());
        let label_state = context.state_tree.get_mut("my_label").as_label_mut();
        label_state.set_text(text);
        label_state.update(context.scheduler);
        false
    };
    let callback_config =
        CallbackConfig::from_on_keyboard_enter(Box::new(confirm_label_callback));
    scheduler.update_callback_config("my_input", callback_config);
```
![text_input_4](https://user-images.githubusercontent.com/40169436/187175879-ecd9c3bc-932b-41fb-9029-bbe4ca707abc.gif)

# Continue

The general tutorial continues with: [[EzLang Button|Tutorial-EzLang-Button]].