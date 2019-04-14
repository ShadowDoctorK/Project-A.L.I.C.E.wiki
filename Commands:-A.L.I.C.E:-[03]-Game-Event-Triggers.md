[Return To Alice Profile & Command List](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Guide:-Alice-Profile-&-Command-List)

# Overview
Game Event Triggers are ALICE commands that are linked directly to a game event in the log. These events include things like Kill Warrant Scans, FSD jumps, or Discovered Objects. Users may link custom commands to these events, or chain them together to create an ALICE event.

For Example, a user may program ALICE to read off the bounty value of a wanted ship. ALICE reads this information directly off the in game log when she sees it. In this case ALICE is responding directly to a single game log entry, and will do this for each new bounty entry that appears.

### References
* [Index: Events - Overview](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#overview)
* [Index: Events - Standard Game Generated Events](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Index:-Events#standard-game-generated-events)

### Table of Contents:

   1. [Command List](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Commands:-A.L.I.C.E:-%5B03%5D-Game-Event-Triggers#command-list)

# Command List

   * `EVENT - ApproachBody`
   * `EVENT - ApproachSettlement`
   * [`EVENT - Bounty`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Bounty)
   * `EVENT - BuyAmmo`
   * `EVENT - BuyDrones`
   * `EVENT - BuyExplorationData`
   * `EVENT - Cargo`
   * `EVENT - CargoDepot`
   * `EVENT - CollectCargo`
   * [`EVENT - Commander`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Commander)
   * [`EVENT - CommitCrime`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CommitCrime)
   * [`EVENT - CommunityGoal`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CommunityGoal)
   * `EVENT - CommunityGoalJoin`
   * [`EVENT - CrewAssign`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CrewAssign)
   * [`EVENT - CrewFire`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CrewFire)
   * [`EVENT - CrewHire`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-CrewHire)
   * `EVENT - DataScanned`
   * `EVENT - Died`
   * `EVENT - DiscoveryScan`
   * [`EVENT - Docked`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-Docked)
   * `EVENT - DockFighter`
   * `EVENT - DockingCancelled`
   * `EVENT - DockingDenied`
   * `EVENT - DockingGranted`
   * `EVENT - DockingRequested`
   * [`EVENT - DockingTimeout`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-DockingTimeout)
   * `EVENT - DockSRV`
   * `EVENT - EjectCargo`
   * `EVENT - EngineerCraft`
   * `EVENT - EscapeInterdiction`
   * `EVENT - FactionKillBond`
   * `EVENT - FetchRemoteModule`
   * `EVENT - FighterDestroyed`
   * `EVENT - FighterRebuilt`
   * `EVENT - Fileheader`
   * `EVENT - Friends`
   * `EVENT - FSDJump`
   * `EVENT - FuelScoop`
   * `EVENT - HeatDamage`
   * `EVENT - HeatWarning`
   * `EVENT - HullDamage`
   * `EVENT - Interdicted`
   * `EVENT - Interdiction`
   * `EVENT - LaunchDrone`
   * `EVENT - LaunchFighter`
   * `EVENT - LaunchSRV`
   * `EVENT - LeaveBody`
   * `EVENT - Liftoff`
   * [`EVENT - LoadGame`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-LoadGame)
   * `EVENT - Loadout`
   * `EVENT - Location`
   * `EVENT - Market`
   * `EVENT - MarketSell`
   * `EVENT - MaterialCollected`
   * `EVENT - Materials`
   * `EVENT - MaterialTrade`
   * `EVENT - MiningRefined`
   * `EVENT - Missions`
   * `EVENT - ModuleBuy`
   * `EVENT - ModuleInfo`
   * `EVENT - ModuleRetrieve`
   * `EVENT - ModuleSell`
   * `EVENT - ModuleSellRemote`
   * `EVENT - ModuleStore`
   * `EVENT - Music`
   * `EVENT - NavBeaconScan`
   * `EVENT - NpcCrewPaidWage`
   * `EVENT - Outfitting`
   * `EVENT - Powerplay`
   * `EVENT - Progress`
   * `EVENT - PVPKill`
   * `EVENT - Rank`
   * `EVENT - ReceiveText`
   * [`EVENT - ReceiveText`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-ReceiveText)
   * `EVENT - RedeemVoucher`
   * `EVENT - RefuelAll`
   * `EVENT - Repair`
   * `EVENT - RepairAll`
   * `EVENT - RepairDrone`
   * `EVENT - Reputation`
   * `EVENT - RestockVehicle`
   * `EVENT - Scanned`
   * `EVENT - SellDrones`
   * `EVENT - SellExplorationData`
   * `EVENT - SendText`
   * `EVENT - SetUserShipName`
   * `EVENT - ShipTargeted`
   * `EVENT - Shipyard`
   * `EVENT - ShipyardBuy`
   * `EVENT - ShipyardNew`
   * `EVENT - ShipyardSwap`
   * `EVENT - ShipyardTransfer`
   * `EVENT - Shutdown`
   * `EVENT - SRVDestroyed`
   * [`EVENT - StartJump`](https://github.com/ShadowDoctorK/Project-A.L.I.C.E/wiki/Event:-StartJump)
   * `EVENT - Statistics`
   * `EVENT - StoredModules`
   * `EVENT - StoredShips`
   * `EVENT - SupercruiseEntry`
   * `EVENT - SupercruiseExit`
   * `EVENT - Synthesis`
   * `EVENT - Touchdown`
   * `EVENT - UnderAttack`
   * `EVENT - Undocked`
   * `EVENT - VehicleSwitch`
   * `EVENT - WingAdd`
   * `EVENT - WingInvite`
   * `EVENT - WingJoin`
   * `EVENT - WingLeave`
   * `EVENT - CodexEntry`
   * `EVENT - MarketBuy`
   * `EVENT - MassModuleStore`
   * `EVENT - MissionAccepted`
   * `EVENT - MissionCompleted`
   * `EVENT - PowerplaySalary`
   * `EVENT - EngineerProgress`
   * `EVENT - FSDTarget`
   * `EVENT - FSSAllBodiesFound`
   * `EVENT - FSSDiscoveryScan`
   * `EVENT - FSSSignalDiscovered`
   * `EVENT - JetConeBoost`
   * `EVENT - ModuleSwap`
   * `EVENT - MultiSellExplorationData`
   * `EVENT - PayFines`
   * `EVENT - Promotion`
   * `EVENT - ReservoirReplenished`
   * `EVENT - Resurrect`
   * `EVENT - SAAScanComplete`
   * `EVENT - Scan`
   * `EVENT - ShieldState`
   * `EVENT - SquadronStartup`