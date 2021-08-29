Talewords got attribute to mark methods with fitting signature usable from console:
`[TaleWorlds.Library.CommandLineFunctionality.CommandLineFunction(string name, string groupname)]`

Usage is prety simple so lets look at the example:

````c#
public class MyConsoleCommands
{
        [CommandLineFunctionality.CommandLineArgumentFunction("name_of_command", "command_category")]
        public static string SomeConsoleMethod(List<string> consoleArguments)
        {
            DoSomethingWith(consoleArguments);

            var consoleOutput = "Hello world!";
            return consoleOutput;
        }
}
````
