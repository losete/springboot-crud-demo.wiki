The main goal of this project is executing the [mvn spring-boot:run](https://docs.spring.io/spring-boot/docs/current/maven-plugin/run-mojo.html), which executes the Maven default lifecycle until test phase. So, we will have the following phases: 

- Validate
- Compile
- Test
- spring-boot:run
- Package
- Verify
- Install
- Deploy
- Benchmark

In adittion, there will be a post phase for all related to uploading artifacts.

# Validate phase

In this phase, checkstyle tests will be executed.

- Input: repository.
- Output: 
  - Validation tests passed: it will continue with compile phase. 
  - Not passed: failure in the lifecycle, going directly to post phase. It will only upload checkstyle report artifacts.

# Compile phase

In this phase, all the resources will be compiled.

- Input: repository.
- Output: 
  - Correct compilation: it will continue with test phase.
  - Failed compilation: it will provoke a failure status and go directly to post phase. 


# Test phase

In this phase, all tests will be executed.

- Input: compiled resources.
- Output: 
  - Correct test compilation: it will continue with spring-boot:run and package phases.
  - Failed test compilation: failure in the lifecycle, going directly to post phase. It will upload all artifacts generated.


# Spring-boot:run phase



# Package phase



# Verify phase



# Install phase



# Benchmark phase

In this phase, benchmark tests will be executed. As this could be a really slow phase, is being executed with a timeout. 

- Input: project already compiled.
- Output: 
  - Benchmarks have not caused a timeout: continue with the next phase.
  - Benchmarks have caused a timeout: another pipeline will be executing for archiving all the artifacts.

# Deploy phase



# Post phase

