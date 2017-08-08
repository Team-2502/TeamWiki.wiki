1. Create a program that uses posts a Boolean indicating whether or not a certain keyboard button is pressed to NetworkTables. Post it to a separate table named something descriptive

2. Make a new button in a similar fashion to the `JoystickButton`s that we have plenty of 

i.e

```
private static final Button A_KEYBOARD_BUTTON = new NetworkButton("TableName", "FieldName");
private static final Button B_KEYBOARD_BUTTON = new NetworkButton(InstanceOfTablename, "FieldName");
``` 

where `FieldName` is the `key` parameter in `InstanceOfTablename.getBoolean(key, false)`

3. Attach a command to it like normal.   