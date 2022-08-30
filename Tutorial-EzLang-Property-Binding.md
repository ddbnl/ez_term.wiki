### Binds

It is possible to bind one property to another in EzLang, as long as the properties are of the
same type (you can find the type of each property in the Reference section). The exception is the String
type property (for example the 'text' property of a label): you can bind any type of property
to a String property, as every property can be converted to a String. 

By binding one property to another, you ensure that they will always be in sync, as updates are called automatically
when the property bound to changes.

Here is an example of binding the width of one widget to another:

```YAML
- Layout:
    mode: box
    orientation: vertical
    border: true
    - Label:
        id: longer_label
        text: Long label text
        auto_scale: true, true
        border: true
    - Label:
        text: Short text
        auto_scale_height: true
        size_hint_x: none
        width: parent.longer_label.width
        border: true
```
![42_ez_lang_bindprop](https://user-images.githubusercontent.com/40169436/187415851-38b2287e-03f2-421b-a8ef-2eecf8bb18f1.PNG)


As you can see, to bind one property to another, simply refer to that property instead of providing a value.

### Referencing properties

The syntax to reference properties is either a full or relative path to the property you want to bind to.
To provide an absolute path start with "root.", e.g.:
```YAML
width: root.layout_1.layout_2.label_1.width
```

To provide a relative path there are two possibilities: "self" or "parent". "self" refers to the
widget itself; it can be used to bind one property of a widget to another. E.g. to bind the
width of a widget to its height:
```YAML
width: self.height
```

"parent" refers to the parent layout and can be used recursively, so "parent.parent" is also
valid. This is an easy way to refer to another widget in the same layout:
```YAML
width: parent.other_label.width
```

There is one other piece of syntax: "property". This can be used to refer to custom properties
that you have created with the scheduler. We will discuss these in the Scheduler section. 
We'll just note for now that we can refer to custom properties from EzLang in the
following format:
```YAML
width: properties.my_custom_property
```

So far we have only used numerical (usize) properties in our examples, but any property can be
bound:
```YAML
- Layout:
    mode: box
    orientation: vertical
    border: true
    - Label:
        id: longer_label
        text: Long label text
        auto_scale: true, true
        halign: center
        border: true
    - Label:
        text: Short text
        size_hint_x: none
        width: parent.longer_label.width
        halign: parent.longer_label.halign
        auto_scale_height: parent.longer_label.auto_scale_height
        border: true
```
![43_ez_lang_bindprop](https://user-images.githubusercontent.com/40169436/187415896-7272957b-33f9-4be2-8cfc-ccb4a43faf34.PNG)

### Property type overview

Finally, here is an overview of the property types used by EzTerm (the type of each property can be found in the reference section):

- usize
- f64
- String
- bool
- Color
- LayoutMode
- LayoutOrientation
- VerticalAlignment
- HorizontalAlignment
- VerticalPosHint
- HorizontalPosHint
- SizeHint


Next, we'll look at how to size widgets and layouts.

# Continue

The general tutorial continues with: [[EzLang Sizing|Tutorial-EzLang-Sizing]].