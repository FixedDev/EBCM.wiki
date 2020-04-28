Creating an AnnotatedCommand is easy but, you need to create a new object to create them
```java
ParametricCommandBuilder builder = new ReflectionParametricCommandBuilder();
```
It only has 2 methods: `fromClass` and `fromMethod`. You will need the method `fromClass` almost everytime that you use this command manager.
The first method accepts an instance of an instance of an interface called `CommandClass` which doesn't has any method, it's just a marking interface, there you can add your commands and they will be converted to normal commands when the method is run.
Here an example of how to create a command with the `CommandClass`
```java
class TestCommand implements CommandClass {
  @ACommand(names = "yourcommand")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println(argument1);
  }
}
```
When you have your instance of CommandClass created, you can use the `ParametricCommandBuilder` to convert it
```java
List<Command> commands = builder.fromClass(new TestCommand());
```
Wait, you may ask. Why does the method return a list of commands?
Well, that's because on the same CommandClass you can have multiple commands and even subcommands 
```java
class TestCommands implements CommandClass {
  @ACommand(names = "command1")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("Command1");
    System.out.println(argument1);
  }

  @ACommand(names = "command2")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("Command2");
    System.out.println(argument1);
  }
}
```
Now, how you register that List of commands returned? Well, like any other command, they're not special instances so you can register them easily
```java
commandManager.registerCommands(commands);
```
Also, you see that ugly `@Named` annotation? Well, using java8 `-parameters` compiler flag you can get rid of it!