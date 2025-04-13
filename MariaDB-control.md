# Linux
In Linux you use `sudo systemct1 _ mariadb` to control your DB.
```sh
sudo systemct1 status mariadb
sudo systemct1 start mariadb
sudo systemct1 stop mariadb
sudo systemct1 restart mariadb
sudo systemct1 enable mariadb # Setting this will start the db whenever the system starts
```
To change the settings
```sh
sudo mysql_secure_installation
```
# Windows
In Windows you use `net _ MariaDB` or `sc _ MariaDB`
```sh
# The sc commands
sc start MariaDB
sc stop MariaDB
sc query MariaDB # Gets the status of the db

# The net commands
net start MariaDB
net stop MariaDB
```

# Using MariaDB
