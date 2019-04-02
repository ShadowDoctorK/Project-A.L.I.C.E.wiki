[Return To Event Index](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events)

### Event Information
**[Game Event]** This event is triggered when you load into the game.

### Event Trigger & Variables
Create a command named "EVENT - Commander" for the Project A.L.I.C.E plug-in to trigger once the event is processed.

The following variables are populated for use:
  * `Commander_Name` The name of the commander.
  * `Commander_ID` The commanders Frontier ID.

### Journal Entry Example

`{ "timestamp":"2019-03-30T23:14:46Z", "event":"Commander", "FID":"F0000000", "Name":"Shadow Doctor K" }`