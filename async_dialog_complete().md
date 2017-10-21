## A function that returns true if OK is clicked

**Syntax**
> async_dialog_complete()

**Returns:** Boolean

---
### Description

blegh

---
### Example:

```gml
msg = get_integer_async("Level?", 1);

//In Async Dialogs Event
if (async_dialog_complete()) {
    room_goto(ds_map_find_value(async_load, "value"));
}
```

This gives a dialog box to the user and stores the ds\_map into msg. When the dialog box is closed, the Async Dialogs event is triggered. If OK was clicked, get the value from the ds\_map.

---
### GML Equivalent:

These are how you can set up what this function without using the function.
*(This is from the GameMaker: Studio 1.4.x documentation.)*

```gml
var i_d = ds_map_find_value(async_load, "id");
if i_d == msg
   {
   if ds_map_find_value(async_load, "status")
      {
          room_goto(ds_map_find_value(async_load, "value"));
      }
   }
```