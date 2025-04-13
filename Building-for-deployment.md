# Frontend
```sh
cd ./frontend/
npm run build
npm run build:electron
``` 
It is important to run both commands in order

The build files are in `./frontend/dist/`
# Backend
```sh
cd ./backend/
./gradlew clean build

# For Windows
gradlew.bat clean build
```
The build files are in `./backend/build` with a `.jar` file being created in `.backend/build/libs/`

Starting the backend
```sh
java -jar #.jar file path/name
```
# Databank
Follow the guide in the setup.<br>
In MariaDB create a Database and a User if not already done
```sql
CREATE DATABASE /*projectname*/;
CREATE USER '/*username*/'@'localhost' IDENTIFIED BY '/*password*/';
/*You need to see what privileges are required. For this project ALL should be acceptable*/
GRANT ALL PRIVILEGES ON /*projectname*/ TO '/*username*/'@'localhost';
FLUSH PRIVILEGES;
```

