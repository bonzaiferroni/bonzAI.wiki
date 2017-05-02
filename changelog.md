# Upcoming changes
These changes are currently being tested/developed in the `testing` branch.

* For the sake of better organization and, all paver functions (previously found in `Mission`) will be consolidated in a new mission, `PathMission`. Missions that require a road to their destination can instantiate it and add it to the operation at the initMission() phase. See `MiningMission`, `GeologyMission`, `UpgradeMission` for examples. 
* Refactor invader defense in Source Keeper rooms. Trappers (the creeps who kill Source Keepers) will assist in invader defense.
* Room visuals

# changelog master

The following have been tested and committed to the master branch.

### 2.1.0 (2017-03-04)

* Many core changes, including new creep wrapper class. See [this write-up](https://github.com/bonzaiferroni/bonzAI/wiki/bonzAI-refactored) for more details.

# changelog testing

The following are proposed changes currently being tested (testing branch).

**2.1.2** (2017-04-23 )

* `empire` is now imported from Empire.ts to avoid a circular reference with imports. `bundle: false` option should now work when compiling code (untested).
* Added Scheduler.ts as a way to schedule tasks (alternative to `Game.time % 1000` type of checks)

**2.1.1** (2017-04-22)

* Several major bugs fixed in `RaidOperation`