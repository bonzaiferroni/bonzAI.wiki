For operations that use the same SpawnGroup, `operation.priority` determines which operation will have its creeps spawned first.

Within operations, spawn order for each missions is determined by the order in which they are added to the operation. Take the following `initOperation()` function:

```
initOperation() {

  // creeps for upgrading controller, these will spawn first as they appear sooner in the function
  let boostUpgraders = this.flag.room.controller.level < 8;
  this.addMission(new UpgradeMission(this, boostUpgraders)); 

  // these will only begin to spawn after the creeps in UpgradeMission are fully spawned
  this.addMission(new PaverMission(this)); 
  
}
```
