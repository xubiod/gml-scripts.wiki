## Stops an alarm.

**Syntax**
> alarm_dispose_all()

**Returns:** Nothing

---
### Description

This function sets all alarms of this instance to -1, which stops the alarms from counting down. This is a way to say that the Alarm Event is ignored.

---
### Example:

```gml
alarm_dispose_all();
```

Stops all alarms in this instance.

---
### GML Equivalent:

You can not use the function by doing this (not what's used) *(not guaranteed to work)*:
```gml
for (_p = 0; _p <= 11; _p++) {
    alarm_set(_p, -1);
    //or
    //alarm[_p] = -1;
}
```