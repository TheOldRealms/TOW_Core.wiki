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
1. Method marked with attribute got to be static (otherwise you won't see the command in console)
2. Method got to take List<string> as argument, even if you don't need arguments in your case (game will crash on load if method won't have parameters)
3. Method got to return string for some console output (otherwise you won't see the command in console)
4. If your command is not supposed to work outside of game campaing, add this to the beginning of method (without this it is possible to crash game from menu):
```c#
if (!CampaignCheats.CheckCheatUsage(ref CampaignCheats.ErrorType))
                return CampaignCheats.ErrorType;
```
### Recomendations
1. It's better not to spoil methods of classes of your feature by unnecessary signatures for console comands(if it is even possible),better add separate class to wrap needed methods in static methods with console command attributes.

**That's all. Don't forget you are wonderful ;D**