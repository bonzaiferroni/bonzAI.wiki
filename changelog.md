# Upcoming changes (currently being tested)

* For the sake of better organization and, all paver functions (previously found in `Mission`) will be consolidated in a new mission, `PathMission`. Missions that require a road to their destination can instantiate it and add it to the operation at the initMission() phase. See `MiningMission`, `GeologyMission`, `UpgradeMission` for examples. 

# changelog

### 2017-03-04

* Many core changes, including new creep wrapper class. See [this write-up](https://github.com/bonzaiferroni/bonzAI/wiki/bonzAI-refactored) for more details.

