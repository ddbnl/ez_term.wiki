When setting width of height, it is possible to refer to other widgets' properties and even perform maths on them.
For example, you could set the height of 'widget_1' to the height of the parent layout minus the height of 'widget_2'.
That way, 'widget_1' will always be the height that is left over in the parent layout. 

Any mathematical expression using the following symbols is allowed: '+', '-', '*', '/', '(', ')'. In between these operators,
you can use actual numbers (1, 3.14, etc.) and references to other properties. When a referenced property changes, it will 
trigger an update automatically.

First, we'll look at an example of simply binding the height of one widget to another, without using math. If you need to refresh your memory on how to reference properties, we discussed it [[here |Tutorial-EzLang-Property-Binding#Referencing properties]]:


```YAML
- <MyLabel@Label>:
    text: My text
    size_hint: none, none
    border: true

- Layout:
    mode: box
    - MyLabel:
        id: label_1
        size: 10, 7
    - MyLabel:
        width: 10
        height: parent.label_1.height
```

![29_ez_lang_mathsize](https://user-images.githubusercontent.com/40169436/187418049-f517c45d-845a-4335-a091-8279771c35cd.PNG)

Now the second label height will always be bound to the first; if the height of the first widget
were dynamic and was to change, the height of the second widget would be auto-updated.

Now let's use maths to make a label the height of the parent layout minus the height of another
label (i.e. we want a widget to always use the remaining height in a layout):

```YAML
- <MyLabel@Label>:
    text: My text
    size_hint: none, none
    border: true

- Layout:
    mode: box
    orientation: vertical
    border: true
    - MyLabel:
        id: label_1
        size: 10, 3
    - MyLabel:
        width: 10
        height: parent.height - parent.label_1.height
```

![30_ez_lang_mathsize](https://user-images.githubusercontent.com/40169436/187418167-8da369b9-01b7-4d78-a0ec-f4ee5ec228e5.PNG)

Now the label height will always be the remaining height in the layout. 

It is possible to use any arithmetic operator, as well as regular numbers:
```YAML
- <MyLabel@Label>:
    text: My text
    size_hint: none, none
    border: true

- Layout:
    mode: box
    - MyLabel:
        id: label_1
        size: 10, 3
    - MyLabel:
        width: 10
        height: ((parent.height - parent.label_1.height) / 2) - 5
```
![31_ez_lang_mathsize](https://user-images.githubusercontent.com/40169436/187418275-788784d6-5720-4cee-83a4-be1e0b9998fb.PNG)


# Continue

The general tutorial continues with: [[EzLang Manual Sizing|Tutorial-EzLang-Manual-Sizing]].