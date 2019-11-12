# Running the project

As having the password in a configuration file is not sure, it has to be sent through an environment variable. In order to do so, the following command has to be executed:
```
export MYSQL_DB_PASSWORD="rootpass"
```
For changing it, you have to change it on docker-compose file.

This project is configured with MySQL in a database. In order to execute it, you will have to follow these steps:
```
docker-compose up
mvn spring-boot:run
```
The database is launched at 3308 port, allowing the user to have another MySQL instance on 3306 port.