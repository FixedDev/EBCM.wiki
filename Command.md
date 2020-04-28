# CommandData
The data for a command(CommandData) only has the next 3 fields: 
* **Name**[setName(String)]: The main name for the command, it's the name to identify internally the command
* **Aliases**[setAliases(List)]: A list of other names which refer to the exact same command 
* **Description**[setDescription(String)]: A description for the command. Actually not used by the wrappers, but can be implemented in a future version

The only required field to create a CommandData is the main name of the command.

You can create a `CommandData.Builder` in the next way
```java
CommandData.Builder dataBuilder = CommandData.builder("yourcommand");
```
And to create an actual `CommandData` instance(not required by the `Command.Builder`)
```java
CommandData data = dataBuilder.build();
```

# Command
There are 2 types of command. The `ImmutableCommand` and the `MutableCommand`, and you can create them in the same way, so, the only one that I will be explaining is the `ImmutableCommand`.

The only required object to create a `ImmutableCommand.Builder` is a `CommandData.Builder`, after having an instance of a Command Builder you can set the next fields:
* **Permission**[setPermission(String)]: The permission required to execute the command, not used if empty
* **Permission Message**[setPermissionMessage(String)]: The message that the command sender receives if it doesn't has the permission required to execute the command
* **Action**[setAction(Action)]: The action to execute when the command is called
* **Parts**[addPart(CommandPart), setCommandParts(List)]: The arguments/parameters of the command
Now, you can create a `ImmutableCommand.Builder` instance in the next way
```java
// You need a command data instance to do it
ImmutableCommand.Builder commandBuilder = ImmutableCommand.builder(commandData);
```
On that class you can set all the previous described fields and after you have them set you create your command instance like this:
```java
// You need a command data instance to do it
Command command = commandBuilder.build();
```