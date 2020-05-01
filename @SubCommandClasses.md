This annotation has the purpose to allow multiple layers of subcommands on annotated commands. This annotation will register the specified command classes as subcommands for the annotated command class.

As explained on the [[@ACommand]] page, a CommandClass can contain subcommands and main level commands. When you annotate a class with the @SubCommandClasses annotation you need to specify the classes which will be registered as subcommands of the annotated class.
Here an example:

We have 2 classes
```java
@ACommand(names = "test")
class TestCommands implements CommandClass {
  @ACommand(names = "sub1")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("Command1");
    System.out.println(argument1);
  }

  @ACommand(names = "sub2")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("Command2");
    System.out.println(argument1);
  }
}
```
```java
@ACommand(names = "other")
class OtherCommands implements CommandClass {
  @ACommand(names = "another")
  public boolean test(@Default("Missing Value!") @Named("argument1") String argument1) {
    System.out.println("Command1");
    System.out.println(argument1);
  }
}
```
If you add the `@SubCommandClasses` annotation to the TestCommands class containing the OtherCommands class, like this:
```java
@ACommand(names = "test")
@SubCommandClasses(OtherCommands.class)
class TestCommands implements CommandClass {
```
You will add the `other` subcommand to the test command, also, all the subcommands of the `other` command will be added, so you could execute something like this:
`test other another <arg1>`.

Also, you can remove the `@ACommand` from the OtherCommands class and allow the `another` subcommand to be a subcommand of the `test` command