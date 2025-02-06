# Tips

## how-to-disable-maven-blocking-external-http-repositories 
refer to https://stackoverflow.com/questions/67001968/how-to-disable-maven-blocking-external-http-repositories  
add a dummy mirror      
```
        <mirror>
               <id>maven-default-http-blocker</id>
               <mirrorOf>dummy</mirrorOf>
               <name>Dummy mirror to override default blocking mirror that blocks http</name>
               <url>http://0.0.0.0/</url>
         </mirror>
```

## usage

* Generate a new Spring Boot project:

```
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=bloomfilter-demo \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```

* update dependencies using:
```
mvn dependency:resolve
```

* Compile and Run the Project:

```
mvn compile
```
To run the Spring Boot application:
```
mvn spring-boot:run
```

* Packaging the Application:
To package it as a JAR file:
```
mvn package
```
The JAR file will be created in the target directory, and you can run it with:
```
java -jar target/bloomfilter-demo-0.0.1-SNAPSHOT.jar
```

* run one class

```
mvn exec:java -Dexec.mainClass=com.example.MyMainClass
```

* run test case

```
mvn test -Dtest=CalculatorTest
mvn test -Dtest=MyTestClass#myTestMethod
mvn test -Dtest=TestClass1,TestClass2
mvn test -Dtest=MyTestClass#testMethod1+testMethod2
```