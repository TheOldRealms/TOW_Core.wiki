#WIP

A CampaignBehavior is a script that control some aspect of the world on the Campaign map.
It is usually implemented by [registering](https://github.com/WarhammerTheOldWorld/TOW_Core/wiki/Campaign-Behavior-Base#registering-for-ticks) listener methods for certain types of events and filtering to react on specific subsets of those event streams.

# Registering Behaviors

# CampaignEvents

The _CampaignEvents_ class is the basis for registering all events.
It is usually done inside the RegisterEvents

### Registering for ticks
