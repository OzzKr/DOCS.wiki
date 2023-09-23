# Install NodeJS

[node version manager official Github](https://github.com/nvm-sh/nvm)

Ref:
[NodeJS on wsl](https://docs.microsoft.com/es-es/windows/dev-environment/javascript/nodejs-on-wsl)

update & upgrade linux distro
`sudo apt update && sudo apt upgrade -y`

## Install Node Version Manager

Instalar curl
`sudo apt install curl`

Instalar nvm (2023-sep-22)
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash`

## Install NODE

list all version available to install
`nvm ls-remote`

install latest LTS node version
`nvm install --lts`

## Check Versions

* Check nvm version
`nvm -v`

* list all node version installed
`nvm ls`

* check default node version
`node -v`

* npm
`npm -v`

* npx version
`npx -v`

* check node path
`which node`

* get npm path
`which npm`

## Switch Node version

* change to latest installed node version
`nvm use node`

* change to latest LTS node version
`nvm use --lts`

* use specific node version
`nvm use v8.2.1.`

## Upgrade nvm manually

```bash
(
  cd "$NVM_DIR"
  git fetch --tags origin
  git checkout `git describe --abbrev=0 --tags --match "v[0-9]*" $(git rev-list --tags --max-count=1)`
) && \. "$NVM_DIR/nvm.sh"
```

## Create test react app

```bash
npx create-react-app test

cd test

npm start

http://localhost:3000/
```
