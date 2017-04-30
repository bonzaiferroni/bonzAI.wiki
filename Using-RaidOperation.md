RaidOperation is the primary tool for raiding.

# Quick look
* To start a RaidOperation, place a flag that follows this pattern: `raid_opName`. This flag should be placed in the room that will spawn your creeps
* You will see messages in your console with instructions on how to get it started. There are two modes for setting up raid parameters, `automatic` and `manual`.
 * `automatic` is the default behavior. To get this started just specify which room you want to attack by placing a flag in that room that follows this pattern `opName_attack_0`. You can place more than one attack flag in multiple rooms as long as you use a unique index, eg: `opName_attack_1`
 * `manual` mode can be activated by the follow console command `opName.memory.manual`