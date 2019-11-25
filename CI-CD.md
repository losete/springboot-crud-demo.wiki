# CI Lifecycle

The main goal of this project is executing the [mvn spring-boot:run](https://docs.spring.io/spring-boot/docs/current/maven-plugin/run-mojo.html), which executes the Maven default lifecycle until test phase. So, we will have the following phases: 

- Setup phase
- Validate
- Compile
- Test
- spring-boot:run
- spotbugs
- Benchmark

In adittion, there will be a post phase for all related to uploading artifacts.


## Development pipeline 

### Setup phase

In this phase, different tasks have to be accomplished:

- Installing mysql (or using a MySQL docker image) and configuring it, which includes creating springbootdb database and configuring root user. 
- Creating the src/resources/application.properties for filling it with the desired information. In our case, we will fill it as follows (the url could change if we use a MySQL docker image):
```
spring.datasource.url=jdbc:mysql://localhost:3306/springbootdb
spring.datasource.username=root
spring.datasource.password=${MYSQL_DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
```

Accomplishing this tasks, inputs and outputs will be:

- Input: non-configured repository.
- Output: configured workspace. 

### Validate phase

In this phase, checkstyle tests (checkstyle and sortpom) will be executed.

- Input: workspace configured.
- Output: 
  - Validation tests passed: it will continue with compile phase. 
  - Not passed: failure in the lifecycle, going directly to post phase. It will only upload checkstyle report artifacts.

### Compile phase

In this phase, all the resources will be compiled.

- Input: workspace configured.
- Output: 
  - Correct compilation: it will continue with test phase.
  - Failed compilation: it will provoke a failure status and go directly to post phase. 

### Test phase

In this phase, all tests will be executed.

- Input: workspace with compiled resources.
- Output: 
  - Correct test compilation: it will continue with Testing Pipeline phase.
  - Failed test compilation: failure in the lifecycle, going directly to post phase. It will upload all artifacts generated.

### Execute Testing Pipeline

In this phase, the testing pipeline is executed if we are in master.

- Input: workspace with tested resources.
- Output: 
  - Correct: it will throe the Testing Pipeline.
  - Failed: failure in the lifecycle, going directly to post phase. It will upload all artifacts generated.

### Post phase

In post phase, actions after the main lifecycle are executed. There are three differentiated phases:

- Always: 
  - Send reports via email.
- Success: 
  - Automatic merge. 
- Failure: 
  - Upload artifacts

## Testing pipeline

This pipeline is only executed in master branch. It will be scheduled, for example, for being executed once per day.

### Spotbugs phase

In this phase, spotbug tests will be passed.  

- Input: workspace after test phase.
- Output: 
  - Bugs found: it will continue the lifecycle, storing all bugs in a file for archiving it later. 
  - No bugs found: continue with next phase.

### Benchmark phase

In this phase, benchmark tests will be executed. As this could be a really slow phase, is being executed with a timeout. 

- Input: workspace after test phase.
- Output: 
  - Benchmarks have not caused a timeout: continue with the next phase.
  - Benchmarks have caused a timeout: store artifacts and provoking a failure.

### Spring-boot:run phase

This phase is going to execute our project, creating and endpoint http://localhost:8080.

- Input: resources after Spotbugs phase.

### Post phase

In post phase, actions after the main lifecycle are executed. There are two differentiated phases:

- Always: 
  - Send reports via email.
- Failure: 
  - Upload artifacts