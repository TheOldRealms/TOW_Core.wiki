Talewords got attribute to mark methods with fitting signature usable from console:
`[TaleWorlds.Library.CommandLineFunctionality.CommandLineFunction(string name, string groupname)]`

Usage is prety simple so lets look at the example:

```c#
public class MyConsoleCommands
{
        //Funny part is <category> is the first part of console call and <command_name> is the second part =D
        [CommandLineFunctionality.CommandLineArgumentFunction("command_name", "category")]
        public static string SomeConsoleMethod(List<string> consoleArguments)
        {
            DoSomethingWith(consoleArguments);

            var consoleOutput = "Hello world!";
            return consoleOutput;
        }
}
```
To call this command in game press "Alt + `" and type "category.command_name" arguments got to be separeted by "space" if they are necessary. 

### Important: 
1. Method marked with attribute got to be static (otherwise you won't see it in console)
