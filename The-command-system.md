The commands system were created to be easily customizable by the server owners, to achieve that we've split the system in 3 parts:

 1. **Command Groups**: Can hold commands, can also hold and be parent of other groups.
 2. **Command Definition**: Defines the command description, aliases and the parent groups.
 3. **Command Function**: The java code that actually execute the command, it also describes the arguments used by the command through annotation.

**Groups** and **command definitions** are defined in **commands.xml** and can be rearranged or modified as desired, the only thing that should not change is the command definition id as it's used to link the *command definition* to *command function* and functions are not changeable.