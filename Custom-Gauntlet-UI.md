This article assumes you have a solid understand of how the CampaignBehaviorBase class works.  Please refer to the article on Campaign Behavior if you are unfamiliar with that topic.

There are several different components to creating an Gauntlet UI. The first part is a custom class that extends ViewModel.  This part handles a lot of the internal logic of the UI and is part of the C# code (You can think of this as analogous to the javascript in a webpage).  The second part is the GUI prefab which handles a lot of the formatting.  This part is written in xml and is found in Mount & Blade II Bannerlord\Modules\MyModule\GUI\Prefabs (You can think of this as analogous to the html/css in a webpage).  The third and somewhat optional part is a class extending CampaignBehaviorBase to handle the more in depth logic for the actions performed in the UI and how that affects the game as a whole.

# Campaign Behavior
To start off I am going to make a new Campaign Behavior class and add an instance of it to my submodule class and override the two methods inherited from CampaignBehaviorBase.  I am also going to create a custom class extending ViewModel, but for now nothing more needs to be done with that class

````cs
public class CustomUnitsVM : ViewModel { }
````

In my custom campaign behavior class I added the following 3 fields

````cs
private static GauntletLayer layer;
private static GauntletMovie gauntletMovie;
private static CustomUnitsVM customUnitVM;
````