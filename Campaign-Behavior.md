#WIP

A CampaignBehavior is a script that controls some aspect of the game on the Campaign map. 
It can be anything ranging from enacting the results of discussions or engagements with settlements, to AI for controlling individual parties decisions.
The menu systems and prompts are usually controlled separately from [#missing reference]().

It is usually implemented by [registering](https://github.com/WarhammerTheOldWorld/TOW_Core/wiki/Campaign-Behavior-Base#registering-for-ticks)
listener methods for certain types of events and filtering to react on specific objects that appear in those event streams.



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

The CampaignEvents class is usually the basis for registering listeners to CampaignEvents.
It is usually done inside the RegisterEvents method which is part of the CampaignBehaviorBase.
The AddBehavior override method from SubModule .

Here is an example for adding a listener that listens to daily ticks on a settlements.

````c#
public class YourNewCampaignBehavior : CampaignBehaviorBase {

    public override void RegisterEvents()
    {
    CampaignEvents.DailyTickSettlementEvent.AddNonSerializedListener(this, DailyTickSettlement);
    }
    
    private void DailyTickSettlement(Settlement settlement)
    {
    // Your code for doing something with a settlement.
    }
}
````
See the TaleWorlds class CampaignEvents to see the different events available for registration.
All of them have different inputs which need to be available in the implementing method.

Note that a specific settlement is never specified in the example above.
This means that you will be listening to ticks on all settlements in the game.
If you need the specify the behavior for a specific settlement or type of settlements, filter for them inside the method.
This is necessary for all CampaignEvents.

