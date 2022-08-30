The canvas is a widget that you either 'paint' yourself, or that gets its content from a text
file. You can set the content of a canvas programmatically through its "set_content" function, or
load the content from a text file using the EzLang property 'from_file'.

Here are a few cropped examples with screenshots (see 'examples' for the full functional EzLang/code):

### Canvas loaded from file:

```
 ______     ______     ______   ______     ______     __    __
/\  ___\   /\___  \   /\__  _\ /\  ___\   /\  == \   /\ "-./  \
\ \  __\   \/_/  /__  \/_/\ \/ \ \  __\   \ \  __<   \ \ \-./\ \
 \ \_____\   /\_____\    \ \_\  \ \_____\  \ \_\ \_\  \ \_\ \ \_\
  \/_____/   \/_____/     \/_/   \/_____/   \/_/ /_/   \/_/  \/_/
```
```YAML
// This canvas content will be loaded from a text file.
- Canvas:
    from_file: ./ascii_art.txt
    auto_scale: true, true
    border: true
```

![canvas_1](https://user-images.githubusercontent.com/40169436/187252365-8b31295f-d052-45d5-8f31-831af7b1ef1a.PNG)

### Canvas loaded from code
```YAML
// This canvas content will be filled from code (see canvas_example.rs)
- Canvas:
    id: my_canvas
    size_hint: none, none
    border: true
```
```RUST
// We will create a square of 'S' symbols like this:
// ```
// S S S
// S S S
// S S S
// ```
let state = state_tree.get_mut("my_canvas").as_canvas_mut();

// We create a single pixel
let pixel = Pixel::new("S".to_string(), Color::White,
                       Color::Black);

// We create a row of three pixels
let row = vec!(pixel.clone(); 3);

// We create a pixelmap of three rows (we now have a square)
let content = vec!(row.clone(); 3);

state.set_contents(content);
```

![canvas_2](https://user-images.githubusercontent.com/40169436/187252392-64e7b732-ac4a-45f6-b491-9e13e4549741.PNG)

This covers our widget overview. Next we'll look at how to bind properties to other properties in EzLang.


# Continue

The general tutorial continues with: [[EzLang Property Binding|Tutorial-EzLang-Property-Binding]].