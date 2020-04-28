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