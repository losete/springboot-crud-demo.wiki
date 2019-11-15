# Plugins used
In this wiki page the main plugins added and their behaviour are shown

## Checkstyle
This plugin is used for checking if the code style follows the directives of Google about code style. 

It is associated to validate phase, using a "check" goal. 

For using it independently, the following command has to be executed: 
```
mvn checkstyle:check
```

## Spotbugs
This plugin is used for checking if the code does not have any type of bugs.

For now, two types of bugs are excluded:

- SPRING_CSRF_UNRESTRICTED_REQUEST_MAPPING
- ENTITY_MASS_ASSIGNMENT

This plugin is associated with verify phase, using a "check" goal, but you can execute it with the following command:
```
mvn spotbugs:check
```