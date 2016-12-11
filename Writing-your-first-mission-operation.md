I wrote this framework to make it easy to implement new creep behavior. Most of the time, it is as simple as writing a new mission and adding it to an operation. Here is a quick overview of how to think of "missions" and "operations".

* **Missions** are where the majority of your game logic will go: creep behavior, tower behavior, terminal behavior, etc.. These define the processes that you want your creeps to carry out.
* **Operations** are just a collection of missions. They may do some logic of their own (auto-layout currently happens at the operation level), but mostly they are just a way to organize/spawn missions.

## Writing your first mission: harvesting energy

Whenever I want to implement a new game mechanic, I start with writing the creep behavior that I want to support in the mission. After that, working your way backwards to initialize the mission and add it to the operation is a simple matter.

Because your mission extends the abstract class Mission, most IDEs have an option to automatically implement required members, which works really well as a sort of template for getting started. In the gif below I go through the whole process of preparing the file, including writing the constructor.

![creating a new mission template](https://github.com/bonzaiferroni/screepswiki/blob/master/gifs/t00-newFile.gif)