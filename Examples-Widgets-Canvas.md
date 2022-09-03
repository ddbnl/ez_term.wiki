This example will show the two different ways to use a canvas widget. The first way is to
manually fill the widget from code. The second way is to load the content from a text file.


ascii_art.txt:
```
 ______     ______     ______   ______     ______     __    __
/\  ___\   /\___  \   /\__  _\ /\  ___\   /\  == \   /\ "-./  \
\ \  __\   \/_/  /__  \/_/\ \/ \ \  __\   \ \  __<   \ \ \-./\ \
 \ \_____\   /\_____\    \ \_\  \ \_____\  \ \_\ \_\  \ \_\ \ \_\
  \/_____/   \/_____/     \/_/   \/_____/   \/_/ /_/   \/_/  \/_/
```

```YAML
- Layout:
    mode: box
    orientation: vertical

    // This canvas content will be loaded from a text file.
    - Canvas:
        from_file: ./ascii_art.txt
        auto_scale: true, true
        border: true

    // This canvas content will be filled from code (see canvas_example.rs)
    - Canvas:
        id: my_canvas
        size_hint: none, none
        border: true

```

```RUST
use ez_term::*;

fn main () {
    let (root_widget, mut state_tree, mut scheduler) = load_ui();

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

    run(root_widget, state_tree, scheduler);
}
```

![canvas_example](https://user-images.githubusercontent.com/40169436/188275683-8d1fe7ad-8e8f-4c88-8848-b4eda1b23e33.JPG)
