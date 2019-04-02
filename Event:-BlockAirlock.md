[Return To Event Index](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events)

### Event Information
**[Alice Event]** This event is triggered when you are blocking the Airlock of a station. It has three stages, Warning, Minor Charge, and Major Charge. Warning is the first stage where you are warned to move. Shortly after the warning you will be fined (Minor Charge) for continuing to block the Airlock. Finally you will be fired upon and the station will turn hostile towards you (Major Charge).

### Event Trigger & Variables
Create a command named "EVENT - BlockAirlock" for the Project A.L.I.C.E plug-in to trigger once the event is processed.

The following variables are populated for use:
  * `BlockAirlock_Violation` The severity of the violation, Warning, Minor or Major charge.
  * `BlockAirlock_Station` The name of the Station.
  * `BlockAirlock_Faction` The faction issuing the charge.
  * `BlockAirlock_Charge` The charge type, Fine or Bounty.
  * `BlockAirlock_Amount` The amount in credit being charged.