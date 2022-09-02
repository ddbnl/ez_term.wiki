EzTerm UIs come with some global built-in bindings, which allow the user to navigate the UI.
There are:

- **Keyboard escape key:**

Exits the process.


- **Keyboard up key:**

Selects the previous widget according to the 'selection_order' properties of widgets. So if a
widget with order 4 is selected and a widget with order 3 exists, 3 will be selected next.


- **Keyboard down key:**

Selects the next widget according to the 'selection_order' properties of widgets. So if a
widget with order 4 is selected and a widget with order 5 exists, 5 will be selected next.


- **Keyboard enter key:**

Calls the on_keyboard_enter callback on the currently selected widget (if any). Certain widgets
have a standard implementation for this callback; for example, checkboxes toggle on/off.


- **Keyboard right key:**

If a horizontal scroll bar is selected, this scrolls to the right. If a tab header is selected,
this selects the tab header to the right.


- **Keyboard left key:**

If a horizontal scroll bar is selected, this scrolls to the left. If a tab header is selected,
this selects the tab header to the left.


- **Keyboard PageUp key:**

If a vertical scroll bar is selected, this scrolls to up.


- **Keyboard PageDown key:**

If a vertical scroll bar is selected, this scrolls to down.


- **Keyboard CTRL+V key:**

Pasts content into the terminal.


- **Mouse scroll up:**

If a layout has a vertical scrollbar, this will scroll it up.
If a layout has a horizontal scrollbar, this will scroll it left.


- **Mouse scroll down:**

If a layout has a vertical scrollbar, this will scroll it down.
If a layout has a horizontal scrollbar, this will scroll it right.


- **Mouse drag:**

Layout scrollbars can be dragged up/down/left/right. Modals can by default be dragged around the
screen. Sliders can be dragged left/right.


- **Mouse hover:**

Mouse hovering selectable widgets (except text inputs) will select them, to make it clear to the
user that something can be interacted with.


- **Mouse left click:**

All interactive widgets implement an on_left_mouse_click callback with default behavior.


# Continue

The general tutorial continues with: [[Performance|Tutorial-Performance]].