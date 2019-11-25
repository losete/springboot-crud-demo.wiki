# Plugins used
In this wiki page the main plugins added and their behaviour are shown

## Checkstyle
This plugin is used for checking if the code style follows the directives of Google about code style. 

It is associated to validate phase, using "check" goal. 

For using it independently, the following command has to be executed: 
```
mvn checkstyle:check
```

## Spotbugs
This plugin is used for checking if the code does not have any type of bugs.

For now, two types of bugs are excluded:

- SPRING_CSRF_UNRESTRICTED_REQUEST_MAPPING
- ENTITY_MASS_ASSIGNMENT

This plugin is associated with verify phase, using "check" goal, but you can execute it with the following command:
```
mvn spotbugs:check
```

## Sortpom
This plugin is used for checking if the pom code style follows the directives of the desired code style, defined on `src/main/config/pom_stylesheet.xml` file. 

It is associated to validate phase, using "verify" goal. 

For using it independently, the following command has to be executed: 
```
mvn sortpom:verify
```

## JaCoCo plugin
This plugin is used for checking the coverage percent of the tests. After executing it, it will generate some reports on target/site/jacoco, that can be seen in the index.html file.

![jacoco-image](images/jacoco.png)

It is associated to test phase, using "report" goal. 

For using it independently, the following command has to be executed: 
```
mvn jacoco:report
```
