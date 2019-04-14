[Return To Event Index](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events)

### Event Information
**[Game Event]** This event is triggered when the player terminates the contract of an NPC crew member in the Crew Lounge menu.

### Event Trigger & Variables
Create a command named "EVENT - CrewFire" for the Project A.L.I.C.E plug-in to trigger once the event is processed.

The following variables are populated for use:
  * `CrewFire_Name` The crew members name.
  * `CrewFire_ID` The crew members ID.

### Journal Entry Example

`{ "timestamp":"2018-11-20T22:01:00Z", "event":"CrewFire", "Name":"Donald Redieric" }`