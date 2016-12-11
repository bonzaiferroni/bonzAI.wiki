I wrote this framework to make it easy to implement new creep behavior. Most of the time, it is as simple as writing a new mission and adding it to an operation. Here is a quick overview of how to think of "missions" and "operations".

* **Missions** are where the majority of your game logic will go: creep behavior, tower behavior, terminal behavior, etc.. These define the processes that you want your creeps to carry out.
* **Operations** are just a collection of missions. They may do some logic of their own (auto-layout currently happens at the operation level), but mostly they are just a way to organize/spawn missions.

## Writing your first mission: harvesting energy

Whenever I want to implement a new game mechanic, I start with writing the creep behavior that I want to support in the mission. After that, working your way backwards to initialize the mission and add it to the operation is a simple matter.

Because your mission extends the abstract class Mission, most IDEs have an option to automatically implement required members, which works really well as a sort of template for getting started. In the gif below I go through the whole process of preparing the file, including writing the constructor.

![creating a new mission template](https://github.com/bonzaiferroni/screepswiki/blob/master/gifs/t00-newFile.gif)

You can pass any information that you want into a mission constructor, but the one required parameter is the Operation that is instantiating it. I'll show you what this looks like in Operation later on. You are also passing the name of the mission into the constructor for Mission. Since all your operations are exposed to global, you can access your mission object through the console with the following command: `opName.missions.harvest`

If you are curious how Mission continues with you instantiation, you can find it [here](https://github.com/bonzaiferroni/bonzAI/blob/master/src/Mission.ts#L26).

### Finding/spawning your creeps with headCount()

If you implemented all your required members like in the gif above, you will now see your phase functions: initMission, roleCall, missionActions, and finalizeMission. They get called every tick in the order you see here. Lets ignore initMission for now and go directly on to roleCall. 

All the logic for spawning creeps is encapsulated in headCount(), which is almost always called in the _**roleCall**_ phase. In the Screeps official tutorial code, you found your creeps by filtering Game.creeps. When the length of the array returned was less than your desired count, it spawned another one. Our headCount() basically does the same thing, but in a more CPU-friendly way. If you'd like a look under the hood, you can find the function [here](https://github.com/bonzaiferroni/bonzAI/blob/master/src/Mission.ts#L79).

Here is what we are about to write:

```typescript
import {Mission} from "./Mission";
import {Operation} from "./Operation";
export class HarvestMission extends Mission {

    // define your role-array
    harvesters: Creep[];

    constructor(operation: Operation) {
        super(operation, "harvest");
    }

    initMission() {
    }

    roleCall() {
        // find and spawn creeps for your role
        this.harvesters = this.headCount("harvester", () => this.workerBody(1, 1, 1), 1);
    }

    missionActions() {
    }

    finalizeMission() {
    }

    invalidateMissionCache() {
    }
}
```

Lets start out with spawning some creeps to harvest our energy. First we want to create the class member that will hold the array, which we will call `harvesters` and make it of type `Creep[]`.

Next we use headCount to find/spawn our creeps in the roleCall function. Because we are using typescript, the function signature can be easily displayed in your IDE, but lets look at it here too: 
```typescript
protected headCount(roleName: string, getBody: () => string[], max: number, options?: HeadCountOptions): Creep[] 
```

This signature tells us that we want to start by passing in the name of our role, the body, and the number we need. One thing that might be unexpected is the use of the [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) with the `getBody` variable. This allows us to only run the code necessary to build the body when we actually need it (when we are spawning a new creep). This saves us just a little bit of CPU per mission, which really adds up when you start to have hundreds of missions running at the same time.

Although they are beyond the scope of this tutorial, here is some of the other features of headCount:

* If you have more than one spawn in the room, headCount will automatically make use of every spawn available. 
* Define which boosts your creeps will need (HeadCountOptions)
* Pre-spawn your creeps so that they are ready to go when a currently-spawned creep times out
* Travel waypoints before getting to work

Because we are using typescript, we don't have to remember all the arguments required and what order they go in, just let your IDE tell you what goes next:

![typescript features in the IDE](https://github.com/bonzaiferroni/screepswiki/blob/master/gifs/t01-headCount.gif)