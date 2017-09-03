> **DISCLAIMER**: This document is a work in progress. It is being written by [Jeb](https://github.com/joneboyd) with input from [bonzaiferroni](https://github.com/bonzaiferroni). The intention of this guide is to provide all the needed information to download, build, and implement the [bonzAI](https://github.com/bonzaiferroni/bonzAI) bot on official and private [Screeps](http://www.screeps.com) servers. In-depth instructions for each step may be omitted, so please refer to Google for more help. If you have any feedback or need assistance, you can also ask [Jeb](https://screeps.slack.com/messages/@jeb) on Slack.

# Download and build bonzAI
The first steps to using bonzAI on the official or private Screeps servers is to download and build the code. To do this you'll need git, Node.js, npm, and several dependencies installed. You can then build and upload bonzAI to your local computer or official servers by following these steps.

### git, Node.js, and npm
1. Download and install **git** for Windows, Mac OS X, and Linux [here](https://git-scm.com/downloads).
2. Download and install **Node.js** and **npm** for Windows, Mac OS X, and Linux [here](https://nodejs.org/en/download/package-manager).

### bonzAI and dependencies
3. Open a command-line interpreter called **command prompt** in Windows or **terminal** in Mac OS X and Linux.
4. Change directory (usually `cd`) to where you want to download bonzAI and its dependencies (e.g. `/home/user/screeps`).
5. Clone the bonzAI code by typing `git clone https://github.com/bonzaiferroni/bonzAI.git`.
6. Rename the `config.sample.json` to `config.json` and open it in your favorite text editor (i.e. `Notepad`, `TextEdit`, `vim`).
7. 