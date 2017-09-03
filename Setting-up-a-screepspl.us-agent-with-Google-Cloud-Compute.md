1. Create an instance with google cloud compute, least expensive machine will work. I used `micro` with a Debian boot disk. I used all the default settings.
2. Once your machine is ready to use, start an SSH session. I just used the browser window. (VM instances -> Remote Access -> SSH -> Open in browser window)
3. Install git
```
sudo apt-get install -y git
```
4. Install npm
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```