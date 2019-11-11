The main goal of this project is executing the [mvn spring-boot:run](https://docs.spring.io/spring-boot/docs/current/maven-plugin/run-mojo.html), which executes the Maven default lifecycle until test phase. So, we will have the following phases: 

- Validade
- Compile
- Test
- spring-boot:run
- Verify
- Install
- Deploy
- Benchmark

In adittion, there will be a post phase for all related to uploading artifacts.

# Validate phase

- In: repository.
- Out: 
  - Validation tests passed: it will continue with compile phase.
  - Not passed: failure in the lifecycle, going directly to post phase. It will only upload checkstyle report artifacts.

# Compile phase



# Test phase



# Spring-boot:run phase



# Verify phase



# Install phase



# Benchmark phase



# Deploy phase



# Post phase

