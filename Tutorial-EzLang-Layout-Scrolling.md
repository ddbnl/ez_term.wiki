Scrolling is *not* a dedicated layout mode. Instead, it is a property that can be enabled for
Box, Stack, Table and Float layouts. If vertical scrolling is enabled and the content height
is bigger than the layout height, a vertical scrolling bar will be created automatically. The
same is true if horizontal scrolling is enabled and the width of the content is larger than the
width of the layout. The user can scroll by hovering the layout and using the scroll wheel,
clicking the scrollbar, dragging the scrollbar, or selecting the layout and pressing left/right
arrow or page-up/page-down (for horizontal- and vertical scrolling respectively).

Scrolling can be enabled with the following properties:
```YAML
- Layout:
    scroll_x: true
```
```YAML
- Layout:
    scroll_y: true
```

Keep in mind that when you enable scrolling for an axis, that axis is then essentially infinite
size (because the user can just keep scrolling to reveal more content). This means that you
cannot use relative sizes for a scrolled axis. For example, if you enable vertical scrolling,
you cannot use 'size_hint_y" for widgets in that layout, because "size_hint_y" means you define
the height of a widget relative to the height of the layout, and when scrolling the height is
infinite.

Here is an example of scrolling a large amount of text in a label:
```YAML
- Layout:
    mode: box
    scroll_y: true
    selection_order: 1
    - Label:
        auto_scale_height: true
        from_file: ./lorem_ipsum.txt
```

![20_ez_lang_scrolling](https://user-images.githubusercontent.com/40169436/187157416-2ed6e0cd-67b8-4ce3-9abf-152ea32d3b8a.gif)

Note we enable auto_scale_height for the label. We want the label to be as big as it needs to be
to display all the text. No matter how large it will grow, we can view the content by scrolling.
Note also we gave the layout a selection_order; this is because when scrolling, a layout can be selected
(and scrolled with PageUp/PageDown and/or left/right arrow).

# Continue

The general tutorial continues with: [[EzLang Layout views|Tutorial-EzLang-Layout-Views]].