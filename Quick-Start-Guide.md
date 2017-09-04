> **DISCLAIMER**: This document is a work in progress. It is being written by [Jeb](https://github.com/joneboyd) with input from [bonzaiferroni](https://github.com/bonzaiferroni). The intention of this guide is to provide all the needed information to download, build, and implement the [bonzAI](https://github.com/bonzaiferroni/bonzAI) bot on official and private [Screeps](http://www.screeps.com) servers. In-depth instructions for each step may be omitted, so please refer to Google for more help. If you need assistance or have feedback, you can also direct message [Jeb](https://screeps.slack.com/messages/@jeb) on Slack.

# Download and build bonzAI
The first steps to using bonzAI on the official or private Screeps servers is to download and build the code. To do this you'll need git, Node.js, npm, and several dependencies installed. You can then build and upload bonzAI to your local computer or official servers by following these steps.

### git, Node.js, and npm
1. Download and install **git** for Windows, Mac OS X, and Linux [here](https://git-scm.com/downloads).
2. Download and install **Node.js** and **npm** for Windows, Mac OS X, and Linux [here](https://nodejs.org/en/download/package-manager).

### bonzAI and dependencies
3. Open a command-line interpreter (e.g. command prompt, terminal).
4. `cd` to where you want to download bonzAI (e.g. /home/user/screeps).
5. `git clone https://github.com/bonzaiferroni/bonzAI.git` to download bonzAI.
6. `cd` to where you downloaded bonzAI (e.g. /home/user/screeps/bonzAI).
7. `npm install` to download the required dependencies.
8. `cp config.sample.json config.json` to create a new config.json file.
9. Open a text editor (e.g. notepad, vim) and edit the new config.json file.

### Build and upload bonzAI
10. `npm uninstall typescript` to uninstall the latest version of TypeScript.
11. `npm install typescript@2.3.1` to install version 2.3.1 of TypeScript.
12. `gulp build` to build and upload bonzAI to the official server.  
13. `gulp copyLocal` to build and store bonzAI on your local computer.

> Some users have reported build issues with the version of TypeScript they may have installed, which is why steps 10-11 have been added to this guide. We're working to fix this issue so those steps aren't needed.

# Using bonzAI on official servers
bonzAI was originally developed as [KCLUB](https://github.com/bonzaiferroni/bonzAI/wiki/A-bonzAI-Story:-Prologue), a collaborative project for and by members of [thunderkittens](http://www.leagueofautomatednations.com/a/thunderkittens). At some point KCLUB became bonzAI and was released publicly, intended to be a fully automated AI bot for use on private servers. It is still used by some members of thunderkittens, will be featured in an upcoming [botarena](https://github.com/bonzaiferroni/bonzAI/wiki/Enter-The-Botarena), and is being used by more players on official servers.