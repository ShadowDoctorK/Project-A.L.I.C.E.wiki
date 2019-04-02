[Return To Event Index](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events)

### Event Information
**[Game Event]** This event is triggered when placing a NPC crew member on "Active Duty" (On Ship) or "On Shore Leave" (Off Ship).

### Event Trigger & Variables
Create a command named "EVENT - CrewAssign" for the Project A.L.I.C.E plug-in to trigger once the event is processed.

The following variables are populated for use:
  * `CrewAssign_Name` The crew members name.
  * `CrewAssign_ID` The crew members ID.
  * `CrewAssign_DutyStatus` The crew members status.

### Journal Entry Example

`{ "timestamp":"2018-10-26T10:17:05Z", "event":"CrewAssign", "Name":"Mackenzie Witt", "CrewID":257296352, "Role":"OnShoreLeave" }`