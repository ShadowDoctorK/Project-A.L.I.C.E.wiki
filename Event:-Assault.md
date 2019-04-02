[Return To Event Index](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events)

### Event Information
**[Alice Event]** This event is triggered when you attack another player or station where it is illegal to do so.

### Event Trigger & Variables
Create a command named "EVENT - Assault" for the Project A.L.I.C.E plug-in to trigger once the event is processed.

The following variables are populated for use:
  * `Assault_Violation` The severity of the violation, Major or Minor charge.
  * `Assault_Victim` The name of the Victim.
  * `Assault_Faction` The faction issuing the charge.
  * `Assault_Charge` The charge type, Fine or Bounty.
  * `Assault_Amount` The amount in credit being charged.