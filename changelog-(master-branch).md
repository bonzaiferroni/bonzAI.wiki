# changelog (master branch)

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