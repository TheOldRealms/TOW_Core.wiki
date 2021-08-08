A CampaignBehavior is a script that controls some aspect of the game on the Campaign map. 
It can be anything, ranging from applying the effects of dialogues or engagements to controlling the AI for individual parties.
The menu systems and prompts are usually controlled separately from [#missing reference]().

CampaingBehaviors are usually implemented by [registering](https://github.com/WarhammerTheOldWorld/TOW_Core/wiki/Campaign-Behavior-Base#registering-for-ticks)
listener methods for certain types of CampaignEvents and filtering to react on specific objects that appear in those event streams.



# Registering Behaviors
Campaign behaviors should derive from the CampaignBehaviorBase class.

````c#
public class YourNewCampaignBehavior : CampaignBehaviorBase
````

And be registered in SubModule class from the [SubModule.cs](https://github.com/WarhammerTheOldWorld/TOW_Core/blob/development/CSharpSourceCode/SubModule.cs) file.

````c#
public class SubModule : MBSubModuleBase
{
    ...
    protected override void OnGameStart(Game game, IGameStarter gameStarterObject)
    {
        ...
        CampaignGameStarter starter = gameStarterObject as CampaignGameStarter;
        starter.AddBehavior(new YourNewBehaviour());
        ...
    }
    ...
}
````



# Listening to campaign events

The CampaignEvents class is the static source object for registering listeners in a CampaignBehavior.
It is used inside the RegisterEvents method which is part of the CampaignBehaviorBase abstraction.

Here is an example for adding a listener that listens to daily ticks on settlements.

````c#
public class YourNewCampaignBehavior : CampaignBehaviorBase {

    public override void RegisterEvents()
    {
       CampaignEvents.DailyTickSettlementEvent.AddNonSerializedListener(this, DailyTickSettlement);
    }
    
    private void DailyTickSettlement(Settlement settlement)
    {
    // Your code for doing something involving a settlement.
    }
}
````

Note that a specific settlement is never specified in the example above.
This means that you will be listening to ticks on all settlements in the game.
If you need the specify the behavior for a specific settlement or type of settlements, filter for them inside the method.
This is necessary for all CampaignEvents.

Look into the CampaignEvents class by TaleWorlds to see the different events available for registration.
All of them have different inputs which need to be available in the implementing method.