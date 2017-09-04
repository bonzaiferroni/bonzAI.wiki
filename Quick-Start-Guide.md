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
    {
      "user": {
        "email": "your@emailaddress.com",
        "password": "yourpassword123"
      },
      "localPath": "../screeps/bonzAI/temp",
      "defaultTarget": "dev",
      "targets": {
        "dev": {
          "branch": "default",
          "bundle": true,
          "lint": false,
          "lintRequired": false
    },
    "prod": {
      "branch": "default",
      "bundle": true,
      "lint": false,
      "lintRequired": false
    }
  }
}
?