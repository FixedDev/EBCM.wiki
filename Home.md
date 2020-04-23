This page will only explain the basic usage of the api, more detailed usage for them will be explained on the other wiki pages.

# Concepts
The command manager is composed of 2 parts, the builder api and the parametric api.

The parametric api is just an extension to the builder api, so actually the parametric api are just converters to the builder api. 
The concepts needed to interact with the api are the next:
 * `CommandPart` Like the name says, a part of the command parameters, like an argument, a flag, or an injected value
 * `CommandAction` The action to execute when the command is called
 * `Command Builder` A class that can create using the specified data a new command instance
 * `CommandData` Contains the data of the command like the name, the aliases and the description
 * `Command` A class that has the execution data of the command, `CommandParts`, the permission to check, and the `CommandAction` 
 * `CommandManager` Stores the registered commands and has methods to dispatch a command based on the arguments provided
# Usage
## Common
There's a common thing that you need to do for the 2 types of commands.
Initialize a CommandManager instance!
Here's how you do it
```java
CommandManager manager = new SimpleCommandManager(); // There are more constructors for this but, they're for other things
```
This automatically creates all the needed objects and gives you a ready to work instance, but, for more complex scenarios like using the wrapper for bukkit, or registering ParameterProvider's you need to create the objects manually, like this.
```java
Authorizer authorizer = new BukkitAuthorizer();
ParameterProviderRegistry providerRegistry = ParameterProviderRegistry.createRegistry();
Messager messager = new BukkitMessager();

CommandManager commandManager = new SimpleCommandManager(authorizer, messager, providerRegistry);

```
## Builder Api
First thing to do is to create a CommandData Builder instance for our command(isn't needed to actually create the CommandData instance)
Also, you can add more things like the aliases
```java
CommandData.Builder dataBuilder = CommandData.builder("yourcommand");
```
To create a basic command you need to use the ImmutableCommand.Builder class or the MutableCommand.Builder class and the CommandData.Builder that we created before, here an example
```java
Command command = ImmutableCommand.builder(dataBuilder).build();
```
Ok, so, we created a command, but it does nothing!
Now, we need to add a behaviour for the command, for that we need to create a CommandAction
```java
// I will use lambdas
CommandAction action = (parameters) -> System.out.println("YourCommand executed!");
```
After having a CommandAction you need to set it on the command, and that's done using the builder
```java
Command command = ImmutableCommand.builder(dataBuilder).setAction(action).build();
```
Hey! It doesn't has accept argument!

Well, now you need to define the arguments that the command will accept, and that's done with a `CommandPart`
```java
CommandPart part = ArgumentPart.builder("test", String.class).build();
```
That was easy isn't it?
Now, how do you make the command accept that part? Defining it when building the command
```java
Command command = ImmutableCommand.builder(dataBuilder)
                                    .setAction(action)
                                    .addPart(part)
                                    .build();
```
And how you use that argument? Well the CommandAction provides a way to access those parts and the bound value
```java
CommandAction action = (parameters) -> {
   List<CommandPart> parts = context.getParts("test");
   Optional<String> value = context.getValue(parts.get(0));
      
   System.out.println("MyCommand executed with arg " + value.orElse("Missing value!"));                                     
};
```

And you register it using the `registerCommand(Command)` method of the CommandManager
```java
commandManager.registerCommand(command);
```