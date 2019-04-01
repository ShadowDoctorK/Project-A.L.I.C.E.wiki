### Event Information
This event is triggered when you kill a wanted target and claim the bounty.

### Event Trigger & Variables
Create a command named "EVENT - Bounty" for the Project A.L.I.C.E plug-in to trigger once the event is processed.

The following variables are populated for use:
  * `Bounty_Victim` The name of the target killed.
  * `Bounty_VictimFaction` The name of the target's faction.
  * `Bounty_Shared` The amount in credits shared with your NPC Crew.
  * `Bounty_Vehicle` The vehicle type. Skimmer or Ship.
  * `Bounty_Reward` The amount in credits rewarded.