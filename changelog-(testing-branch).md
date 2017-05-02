# Upcoming changes
These changes are currently being tested/developed in the `testing` branch.

* For the sake of better organization and, all paver functions (previously found in `Mission`) will be consolidated in a new mission, `PathMission`. Missions that require a road to their destination can instantiate it and add it to the operation at the initMission() phase. See `MiningMission`, `GeologyMission`, `UpgradeMission` for examples. 
* Refactor invader defense in Source Keeper rooms. Trappers (the creeps who kill Source Keepers) will assist in invader defense. (not yet functional)
* Room visuals (not yet functional, except for Traveler visuals)