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
9. Press `i` to change to insert mode, update the file with your token and remove the line that defines it as a sample file. Press `esc` to exit insert mode. Enter the command `:wq` to save and exit. `:q!` will exit without saving.
10. Tell node to continue running in another thread after you've logged out
```
screen -d -m -S screeps node node-agent/app.js
```
11. Complete the instructions at https://screepspl.us/agent to set up your screeps codebase.
12. Support this excellent service and its author with patreon! https://www.patreon.com/ags131
