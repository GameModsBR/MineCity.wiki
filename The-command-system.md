The commands system were created to be easily customizable by the server owners, to achieve that we've split the system in 3 parts:

 1. **Command Groups**: Can hold commands, can also hold and be parent of other groups.
 2. **Command Definition**: Defines the command description, aliases and the parent groups.
 3. **Command Function**: The java code that actually execute the command, it also describes the arguments used by the command through annotation.

**Groups** and **command definitions** are defined in **commands.xml** and can be rearranged or modified as desired, the only thing that should not change is the command definition id as it's used to link the *command definition* to *command function* and functions are not changeable.

## Customizing the commands.xml
This is the basic file structured, the file must look like this:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<minecity-commands modified="false" add-missing="true">
    <groups>
       <!-- Group tags goes here -->
    </groups>
    <commands>
       <!-- Command tags goes here -->
    </commands>
</minecity-commands>
```

### `<minecity-commands>` parameters
If you are modify the file, change the `modified="false"` to `modified="true"` otherwise the file can be completely overridden at anytime.

If you want to completely remove a command, you need to change `add-missing="true"` to `add-missing="true"` otherwise the removed command will be added back at anytime. It will also stop new commands implemented on future versions to be added to the file automatically.

### `<group>` definition
An example of fully defined group tag:
```xml
<group id="mcid" cmd="minecity,mc">
    <desc>All MineCity commands</desc>
</group>
<group id="city" parent=",mcid" cmd="city,town,c,t">
    <desc>All city related commands</desc>
</group>
```
#### `id` parameter
Defines the internal group id, it will not be visible to players, it's used merely to build the parental relationship with commands and other groups. Use only simple characters to avoid issues, never use comma or spaces.

#### `cmd` parameter
Defines how the group will be exposed, this is what the players will have to type to access the group, **do not use spaces**. You can define as many names as you want by separating them with comma but the first value will be the primary name, other values will be considered aliases and will be visible only when the player attempts to auto-complete them.

#### `parent` parameter
It's optional, empty or omitted values means that the group does not have parent and will be registered as a root command (/city and /minecity in this example). You can specify as many parents you want by separating them with comma. Take a note that they city's parent's parameter begins with comma, that defines the city group parent of *none* and `mcid`. Also note that the values are **group ids** and **not** command ids nor the values defined on `cmd` parameter. **Do not create parental loops! It's wrong and will crash the server!**, an example of parental loop: GroupA is child of GroupA. An other: GroupA is child of GroupB which is child of GroupA.

### `<desc>` tag
A simple informative text that will be displayed on help commands.