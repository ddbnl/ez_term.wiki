In this examples we'll use mock SQL records to programmatically create widgets.
We will create a layout template that can display an SQL record. Then we'll
iterate over SQL records from code and create widgets for them. We'll also create a Layout that
can display multiple sql record widgets. 

```YAML
- Layout:
    mode: box
    orientation: vertical
    border: true
    - Label:
        text: Retrieved SQL records:
        auto_scale: true, true
        halign: center
        padding_bottom: 1
    // This is the layout we will spawn widgets inside of
    - Layout:
        id: sql_records_layout
        mode: box
        orientation: vertical
        scroll_y: true

// This is the template we will spawn from code
- <SqlRecord@Layout>:
    mode: box
    orientation: horizontal
    auto_scale_height: true
    - Label:
        id: record_id
        auto_scale_height: true
        size_hint_x: 1
    - Label:
        id: record_name
        auto_scale_height: true
        size_hint_x: 1
    - Label:
        id: record_date
        auto_scale_height: true
        size_hint_x: 1
```

We now have a main UI that can hold our records. We also have a Layout template that can be
spawned to display a record. Let's now go to the code:

```RUST
fn main() {
    use ez_term::*;
    use std::collections::HashMap;

    let (root_widget, mut state_tree, mut scheduler) = load_ui();

    // Let's create some mock SQL records to spawn widgets from
    let mut sql_records = Vec::new();
    for x in 1..=100 {
        let mut sql_record = HashMap::new();
        sql_record.insert("id", format!("{}", x));
        sql_record.insert("name", format!("Record {}", x));
        sql_record.insert("date", format!("{}-{}-2022", (x / 31) + 1, x % 31 + 1));
        sql_records.push(sql_record);
    }

    // Now we'll iterate over the records and spawn a template for each one
    let template_name = "SqlRecord";
    let parent_id = "sql_records_layout";
    for (i, sql_record) in sql_records.iter().enumerate() {

        let new_id = format!("record_{}", i);

        let (new_widget, mut new_states) =
                scheduler.prepare_create_widget(template_name, &new_id, parent_id, &mut state_tree);

        // We will modify the widget state of each label to reflect the SQL record
        new_states.get_mut("record_id").as_label_mut().set_text(sql_record.get("id").unwrap().to_string());
        new_states.get_mut("record_name").as_label_mut().set_text(sql_record.get("name").unwrap().to_string());
        new_states.get_mut("record_date").as_label_mut().set_text(sql_record.get("date").unwrap().to_string());

        scheduler.create_widget(new_widget, new_states, &mut state_tree);

    }
    run(root_widget, state_tree, scheduler);
}
```

![60_create_widgets](https://user-images.githubusercontent.com/40169436/188238137-f23d84af-ae78-47e3-98bc-3be76c8b9021.gif)