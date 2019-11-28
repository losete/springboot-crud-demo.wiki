# Running the project

The project provides a `docker-compose` script that runs a mysql container. This container must be initialized with a
password for root user in order to allow the application to interact with it. One way to initialize it is declare a
environment variable that is used in docker-compose script

```
export MYSQL_DB_PASSWORD="rootpass"
```
It is also necessary to specify the IP where the database is launched. For that, assuming that we have it on localhost, we will run the following command:
```
export MYSQL_DB_IP = localhost
```
This environment variable is used in `<project-root>/springboot-crud-demo/src/main/resources/application.properties`, so
the deploy doesn't require more variables.

The database must be initialiced before the application. Should run the docker-compose, sited on `<project-root>/dist/docker`
```
docker-compose up
```


```
mvn spring-boot:run
```

You can modify the default mysql port, but if you do you must update this port on the `application.properties`.

By default, this application is accesible at http://localhost:8080

Benchmarks also can be executed. For that, you have to execute the package phase
```
mvn package
```
and then execute the following command:
```
java -jar benchmarks/target/benchmarks.jar
```