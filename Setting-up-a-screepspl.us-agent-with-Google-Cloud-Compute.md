1. Create an instance with google cloud compute, least expensive machine will work. I used `micro` with a Debian boot disk. I used all the default settings.
2. Once your machine is ready to use, start an SSH session. I just used the browser window. (VM instances -> Remote Access -> SSH -> Open in browser window)
3. Install git
```
sudo apt-get install -y git
```
4. Install nodejs
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```
5. Clone the screepspl.us agent
```
git clone https://github.com/ScreepsPlus/node-agent.git
```
6. Navigate to `node-agent` folder and install 
```
npm install
```
7. Log in to screepspl.us and get your token, make a copy of `config.js.sample` and use nano to edit `config.js`
```
cp config.js.sample config.js
nano config.js
```
8. Add a startup-script so that your VM will run your app while you are not logged in. Go back to the cloud compute interface and `edit` your VM. Scroll down to `custom metadata` and add a new entry. In the left field put `startup-script` and in the right field paste the following:
```
#! /bin/bash
screen -d -m -S screeps node node-agent/app.js
```
9. Complete the instructions at https://screepspl.us/agent to set up your screeps codebase.
10. Support this excellent service and its author with patreon! https://www.patreon.com/ags131
