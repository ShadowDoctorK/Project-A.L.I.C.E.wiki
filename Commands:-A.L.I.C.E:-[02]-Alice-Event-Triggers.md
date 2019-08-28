[Return To Alice Profile & Command List](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Guide:-Alice-Profile-&-Command-List)

# Overview
Alice Event Triggers are events that are derived from game data, but are not directly posted to the game log. This feature allows players to respond to game events in real time by linking custom commands to these events. Linked commands can execute on event detection, or when multiple conditions are met. 

For example, there are no log entries in game that communicate when the user has entered a star-port airlock. To infer this ALICE listens for a docking request to be posted and for the game's music state to change. When both these inputs are true, ALICE can drop the landing gear and switch to your alternate control layout if desired.

### References
* [Index: Events - Overview](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#overview)
* [Index: Events - Custom Alice Generated Events](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#custom-alice-generated-events)


### Table of Contents:

   1. [Command List](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Commands:-A.L.I.C.E:-%5B02%5D-Alice-Event-Triggers#command-list)

# Command List

   * [`EVENT - AliceOnline`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-AliceOnline)
   * [`EVENT - Assault`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Assault)
   * [`EVENT - BlockAirlock`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-BlockAirlock)
   * [`EVENT - BlockLandingPad`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-BlockLandingPad)
   * `EVENT - DisobeyPolice`
   * `EVENT - DumpingDangerous`
   * `EVENT - DumpingNearStation`
   * `EVENT - FireInNoFireZone`
   * `EVENT - FireInStation`
   * `EVENT - FuelCritical`
   * `EVENT - FuelHalfthreshold`
   * `EVENT - FuelLow`
   * `EVENT - IllegalCargo`
   * `EVENT - Interdicting`
   * `EVENT - Masslock`
   * `EVENT - Murder`
   * `EVENT - NoFireZone`
   * `EVENT - Piracy`
   * `EVENT - ShipyardArrived`
   * `EVENT - StationDamage`
   * `EVENT - StationHostile`
   * `EVENT - Tresspass`
   * `EVENT - WrecklessFlying`