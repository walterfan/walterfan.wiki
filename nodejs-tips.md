# General Tips
## Installation

* use nvm to install nodejs and npm

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
nvm ls-remote
nvm install 16.15.1
node -v
npm -v
```

## Run nodejs app as backend
```
sudo npm install pm2 -g
pm2 --name test-app start npm -- start
```