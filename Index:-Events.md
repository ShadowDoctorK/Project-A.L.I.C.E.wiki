# Overview
Currently Project A.L.I.C.E runs on two platforms, Voice Macro and Voice Attack. They both are populated with variables from the plug-in for players to use in building their own commands. All the data populated in the platforms are sent as text variables. The following index and instructions will help you use those variables.

# Events

### References:
   * [Profile Category: A.L.I.C.E: [02] Alice Event Triggers](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Commands:-A.L.I.C.E:-%5B02%5D-Alice-Event-Triggers)
   * [Profile Category: A.L.I.C.E: [03] Game Event Triggers](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Commands:-A.L.I.C.E:-%5B03%5D-Game-Event-Triggers)

### Table of Contents:

   1. [Platform's & Variable Formats](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#platforms--variable-formats)
   2. [Event Index](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#event-index)
      * [Custom A.L.I.C.E Generated Events](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#custom-alice-generated-events)
      * [Standard Game Generated Events](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#standard-game-generated-events)

# Platform's & Variable Formats

### Voice Macro
When using the variables outlined in the event's wiki page you will have to add "**_g**" to the end of each variable in Voice Macro. This indicates that the variable is a global variable which may be used across all profiles. 

Example: `LoadGame_Commander` would be written `LoadGame_Commander_g`

Fortunately Voice Macro has the ability for you to search profile variables. Event Variable Macros like the one below have been added to map out the variables populated by the plugin. Anywhere there is a green entry field in Voice Macro you will be able to use the Global Variable menu or the Variable Search menu to browse a list of variables while building commands.

`**NOT ALL VARIABLE MACROS ARE CURRENTLY IN THE PROFILE... THERE ARE A LOT OF THEM AND THEY ARE BEING ADDED GRADUALLY.**`

![](https://i.ibb.co/myXvTf5/Variables-Loadout.png)

### Voice Attack
All of the variables may be used as written in the event's wiki page. Unfortunately Voice Attack does not have a variable feature like Voice Macro does as explained above. This means you will have to type in all the variables you wish to use. 

# Event Index

`**THIS AREA IS UNDER CONSTRUCTION. NEW EVENTS ARE BEING ADDED GRADUALLY.**`

### Custom A.L.I.C.E Generated Events
  * [AliceOnline](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-AliceOnline)
  * [Assault](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Assault)
  * [BlockAirlock](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-BlockAirlock)
  * [BlockLandingPad](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-BlockLandingPad)

### Standard Game Generated Events
  * [Bounty](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Bounty)
  * [Commander](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Commander)
  * [CollectCargo](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CollectCargo)
  * [CommitCrime](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CommitCrime)
  * [CommunityGoal](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CommunityGoal)
  * [CrewAssign](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CrewAssign)
  * [CrewFire](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CrewFire)
  * [CrewHire](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CrewHire)
  * [Docked](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Docked)
  * [DockingTimeout](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-DockingTimeout)
  * [LoadGame](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-LoadGame)
  * [ReceiveText](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-ReceiveText)
  * [StartJump](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-StartJump)