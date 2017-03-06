First off, apologies for the lack of proper versioning practices (update: I've started a [changelog](https://github.com/bonzaiferroni/bonzAI/wiki/changelog) to better track changes to the master branch). For the last couple months all my work on bonzAI has been in a branch labeled 'refactoring' where I experimented with a few core changes/overhauls. Here is a general overview of what is different:

### `Agent` class
Previously, the majority of creep behavior was defined in functions that were added to the `Creep` prototype. This practice creates a bit of overhead with typescript workflow, as it is necessary to define each type modification in the `custom.d.ts` file. To make things a little smoother I introduced the Agent class and moved all the prototype functions there. It acts as a mission-aware wrapper for your creeps, and I've found it nicer to work with. As such, `mission.headCount()` now returns an array of Agent objects rather than Creep objects.

### `Guru` class
For better encapsulation, missions are generally unaware of other missions belonging to the same operation. The downside is that some data is relevant to more than one mission, and it would be handy to have a way to share this data and provide a means of coordination where it is useful. To fill this gap, I've created a `Guru` base class and a few classes that extend it. 
For example, `DefenseGuru` (which keeps track of invaders) is instantiated in `ControllerOperation`'s init phase and passed through the constructor to any Mission that can find that data useful. For example, `DefenseMission` uses it to send defender creeps at player invaders and `MasonMission` will eventually use it to give wall-builders unique behavior during attacks. Similarly, I've written a `RaidGuru` class that is used by several mission types.

### Breaking up the `Empire` 
Empire started out as just a tiny class that managed trading between my rooms and served as a catch-all for inter-room management. As you can imagine, it grew messy quickly. For the sake of better organization, I've created classes:

* **Diplomat** - Keep track of friends/allies/enemies
* **WorldMap** - Room data and functions for working with room data
* **TradeNetwork** (extended as BonzaiNetwork) - All resource balancing between your rooms (and trade partner rooms)
* **MarketTrader** - All functions related to market trading

I tried to keep these very loosely coupled in case anyone is interested in reusing/extending the code, and I also find the code just ends up being better when I focus on that. They are completely agnostic of Empire and Operation and everything else.

In addition, `Empire` is no longer referenced in every Operation/Mission and there is a new top-level singleton object that is globally available, `empire`.

### Lesser changes

I've overhauled the following:

* **Remote spawning** - Operations can now be aware of multiple rooms that than can spawn from and will spawn from an alternative room if the closest room's spawn is over-used. See `Operation.initRemoteSpawn()`
* **Fleeing** - Creep flee behavior is much improved, they now generate a flee path and follow that path while it is still the best path. They can flee outside of a room if they need to (while avoiding fleeing into dangerous rooms held by hostile players)
* **`RadarMission` functionality now in `WorldMap`** - To reduce redundancy in Observer use, I've coordinated all remote room scanning needs in `WorldMap`
* **Overhauled resource balancing between rooms** - Previously I used a function called `tradeMonkey()` to try and pair surpluses and shortages. I am still doing this general idea but I've simplified the algorithm and improved the efficiency. There should be a lot less energy wasted in non-optimal resource balancing. This code can be found in `TradeNetwork`.
* **Phasing out swap-mining** It has been a while since I used swap-mining functionality and so I've removed a lot of code that is relevant just for the sake of simplification. I might bring this back, it is a good energy sink. The devs talked about nerfing the ability to abandon/claim rooms, so I haven't focused on it.

# Legacy version still available
Because the previous state of the code-base was pretty reliable/stable, I saved it in a branch labeled `version1` in case anyone needs it. I have no idea how to do proper versioning, tips are welcome!

# Final thoughts
I hope this code is useful. I've heard from people who are using the code for various things or finding it helpful in some way and this always makes my day. If you do use the code on the MMO server, I really recommending going through and modifying it where you see fit or just doing an autopsy and taking out the parts you like to use in your own code. There are folks who (understandably) hold less restraint when it comes to attacking players that they think haven't earned their standing by using an existing AI like mine or TooAngel's. The auto-layout pattern has become very recognizable!