# Frontend
## Requirements
To install the project and to develop in it you need to have the following prepared
- nodejs (currently in use is 23.11.0)
- npm (currently in use is 10.9.2)

It is recommended to use [nvm](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/)
```sh
nvm install 23
```

## Setting up
```sh
cd frontend/
npm install
```
## Starting dev environment
In order to view changes in the Electron Window
```sh
npm run dev:all
```
In order to view changes in the browser
```sh
npm run dev
```
Other commands are in frontend/package.json under "scripts". Press the "▷Debug" text and select what to execute.<br><br><br>

# Backend
You need to have Java 21 installed
```sh
./gradlew bootRun
```

# Database
Setting up a local database depends on the targeted operating system.
## Windows
This guide only describes how to start the db. The guide does not explain how to add different users other then root.
1. Download the [.msi MariaDB file](https://mariadb.org/download/?t=mariadb&p=mariadb&r=11.7.2&os=windows&cpu=x86_64&pkg=msi&mirror=hs-esslingen)
2. Execute the .msi file
3. Execute the following
```sh
# File Path As an example, depends on the set configuration:
cd 'C:\Program Files\MariaDB 11.7\bin'
npm install mariadb
# Login in to the db
.\mysql -u root -p
```
## Linux
```sh
apt update
sudo apt install mariadb-server
sudo mysql_secure_installation
```
## macOS
Don't.


