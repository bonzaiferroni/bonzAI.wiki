RaidOperation is the primary tool for raiding.

# Quick look at changes from previous versions

* Breach flags have been phased out, replaced by target flags.
* Attack flags designate which room(s) you want to attack: `opName_attack_0`
* Fallback flags work the same but now require an index that corresponds to attack room: `opName_fallback_0`
* Target flags work the same but also require an additional index. Think of these as two dimensional arrays where the first dimension is the attack room index and the second is the structure index: `opName_targets_0_0`

# Configuration
To start a RaidOperation, place a flag that follows this pattern: `raid_opName`. This flag should be placed in the room that will spawn your creeps. You will see messages in your console with instructions on how to get it started. There are two modes for setting up raid parameters, `automatic` and `manual`.

### `automatic` configuration
`automatic` is the default behavior. To get this started just specify which room you want to attack by placing a flag in that room that follows this pattern `opName_attack_0`. You can place more than one attack flag in multiple rooms as long as you use a unique index, eg: `opName_attack_1`

At the moment, automatic configuration is very basic, it sets up a RaidMission with the following properties:
* type: "Brawler"
* boostLevel: `BoostLevel.Boosted` (integer value 2) - This is standard party and requires boosts in your spawning room
* maxSquads: 1

### `manual` configuration
`manual` mode can be activated by the follow console command `opName.memory.manual = true`. In this mode, you'll get different console alerts guiding you through the process.

Walkthrough

1. Check ahead of time to make sure you have all the catalyzed boosts: 1k XUH2O, 1k XLHO2, 1k XZHO2, 1k XGHO2
2. Place a flag `raid_myRaid` in the room you want to spawn the creeps 
3. Place a flag `myRaid_attack_0` in the room you want to attack (should be within observer range and have a valid path that doesn't take you through other hostile rooms)
4. Watch console for issues