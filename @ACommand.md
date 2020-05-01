The `@ACommand` annotation is used to define the command data for a specific method or class which represents a Command.
This annotation it's used to create the CommandData and the Command instances for the internal command.

The @ACommand annotation has the next fields with the same usage as the CommandData and Command equivalents:
* **Names**[String[] names()]: All the names for the command(the first one is used as the main name)
* **Description**[String desc()]: Description for the command
* **Permission**[String permission()]: The permission required for the command
* **Permission Message**[String permissionMessage()]: The message shown to the sender when it doesn't has permissions to execute this command

This annotation can be used in two places in a method to define the method as an individual command, and on a class to define the class as a command and all the commands registered on the class as subcommands of that command. Here an example
```java
@ACommand(names = "command")
class TestCommands implements CommandClass {
  @ACommand(names = "sub1")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("SubCommand 1");
    System.out.println(argument1);
    
    return true;
  }

  @ACommand(names = "sub2")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("SubCommand 2");
    System.out.println(argument1);
    
    return true;
  }
}
```
In this example you can use the subcommand 1 with the arguments `command sub1` or the subcommand 2 with the arguments `command sub2`. Also, you can define the behaviour of the main command creating a subcommand without name, like this: 
```java
@ACommand(names = "command")
class TestCommands implements CommandClass {
  @ACommand(names = "")
  public boolean main() {
    System.out.println("Main Command");
    
    return true;
  }

  @ACommand(names = "sub1")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("SubCommand 1");
    System.out.println(argument1);
    
    return true;
  }
```
But, if you define the main command you have to not define any argument otherwise it will be needed to execute the subcommands. As an example, the past example allows the following arguments `command` or `command sub1 <arg1>`
This example allows the arguments `command <arg1>` or `command <arg1> sub1`
```java
@ACommand(names = "command")
class TestCommands implements CommandClass {
  @ACommand(names = "")
  public boolean main(@Named("argument1") String argument1) {
    System.out.println("Main Command");
    
    return true;
  }

  @ACommand(names = "sub1")
  public boolean test() {
    System.out.println("SubCommand 1");
    System.out.println();
    
    return true;
  }
```
