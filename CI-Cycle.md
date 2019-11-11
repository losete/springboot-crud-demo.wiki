The main goal of this project is executing the [mvn spring-boot:run](https://docs.spring.io/spring-boot/docs/current/maven-plugin/run-mojo.html), which executes the Maven default lifecycle until test phase. So, we will have the following phases: 

- Validade
- Compile
- Test
- spring-boot:run

In adittion, there will be a post phase for all related to uploading artifacts.

