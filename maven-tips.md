# Tips

## 1️⃣ What Is Maven?

**Maven = Build Tool + Dependency Management + Lifecycle Management**

One-sentence summary:

> **Maven uses convention over configuration to make Java builds reproducible and automatable.**

---

## 2️⃣ Core Maven Concepts (Must Know)

### 2.1 Coordinates (GAV)

Each Maven artifact is uniquely identified by:

```text
groupId:artifactId:version
```

Example:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
  <version>3.2.0</version>
</dependency>
```

---

### 2.2 Standard Project Structure (Strong Convention)

```text
project
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   └── resources
    └── test
        ├── java
        └── resources
```

📌 **Do not fight Maven by changing directory layout** unless you really know what you’re doing.

---

## 3️⃣ Maven Lifecycles (Most Important)

### 3.1 The Three Lifecycles

| Lifecycle | Purpose       |
| --------- | ------------- |
| clean     | Cleanup       |
| default   | Build         |
| site      | Documentation |

---

### 3.2 Common Phases (default lifecycle)

```text
validate
compile
test
package
verify
install
deploy
```

👉 **Key rule:**

> **Running a phase automatically runs all previous phases.**

Example:

```bash
mvn package
```

Actually executes:

```text
compile → test → package
```

---

### 3.3 Common Commands Cheat Sheet

| Command       | Description           |
| ------------- | --------------------- |
| `mvn clean`   | Delete `target`       |
| `mvn compile` | Compile source        |
| `mvn test`    | Run unit tests        |
| `mvn package` | Package artifact      |
| `mvn install` | Install to local repo |
| `mvn deploy`  | Deploy to remote repo |

---

## 4️⃣ Skipping Tests (Real-World Essential)

### 4.1 Skip Test Execution (Recommended)

```bash
mvn package -DskipTests
```

* ✅ Tests are compiled
* ❌ Tests are not executed

---

### 4.2 Skip Tests Completely (Not Recommended)

```bash
mvn package -Dmaven.test.skip=true
```

* ❌ Tests not compiled
* ❌ Tests not executed

⚠️ Faster, but may hide test compilation errors.

---

## 5️⃣ pom.xml Structure Overview

```xml
<project>
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>demo</artifactId>
  <version>1.0.0</version>
  <packaging>jar</packaging>

  <properties>
    <java.version>17</java.version>
  </properties>

  <dependencies>
    <!-- dependencies -->
  </dependencies>

  <build>
    <plugins>
      <!-- plugins -->
    </plugins>
  </build>

  <profiles>
    <!-- environment profiles -->
  </profiles>
</project>
```

---

## 6️⃣ Dependency Management (Very Important)

### 6.1 Transitive Dependencies

```text
A → B → C
```

If you depend on A, B and C are included automatically.

Conflict resolution rules:

1. **Nearest dependency wins**
2. **First declared wins**

---

### 6.2 dependencyManagement (Best Practice)

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-api</artifactId>
      <version>2.0.9</version>
    </dependency>
  </dependencies>
</dependencyManagement>
```

In child modules, **omit version**:

```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-api</artifactId>
</dependency>
```

📌 This is exactly how **Spring Boot BOM** works.

---

## 7️⃣ Plugins (Where the Real Work Happens)

Maven itself does very little — **plugins do everything**.

### 7.1 Common Plugins

| Plugin                   | Purpose               |
| ------------------------ | --------------------- |
| maven-compiler-plugin    | Java compilation      |
| maven-surefire-plugin    | Unit tests            |
| maven-failsafe-plugin    | Integration tests     |
| maven-jar-plugin         | JAR packaging         |
| maven-shade-plugin       | Fat JAR               |
| spring-boot-maven-plugin | Spring Boot packaging |

---

### 7.2 Java Version Configuration (Must Have)

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <configuration>
    <source>17</source>
    <target>17</target>
  </configuration>
</plugin>
```

---

## 8️⃣ Multi-Module Projects (Enterprise Standard)

### 8.1 Parent POM

```xml
<packaging>pom</packaging>

<modules>
  <module>common</module>
  <module>service</module>
</modules>
```

### 8.2 Child Module

```xml
<parent>
  <groupId>com.example</groupId>
  <artifactId>parent</artifactId>
  <version>1.0.0</version>
</parent>
```

📌 Centralizes versions, plugins, and dependency management.

---

## 9️⃣ Profiles (Environment Switching)

```xml
<profiles>
  <profile>
    <id>prod</id>
    <properties>
      <env>prod</env>
    </properties>
  </profile>
</profiles>
```

Usage:

```bash
mvn package -Pprod
```

---

## 🔟 Local Repository & Mirrors

### 10.1 Local Repository

Default location:

```text
~/.m2/repository
```

---

### 10.2 Configure Mirror (Speed / Private Repo)

```xml
<mirrors>
  <mirror>
    <id>aliyun</id>
    <url>https://maven.aliyun.com/repository/public</url>
    <mirrorOf>*</mirrorOf>
  </mirror>
</mirrors>
```

📍 File: `~/.m2/settings.xml`

---

## 🔍 Troubleshooting Commands

```bash
mvn -X package          # Debug output
mvn -U package          # Force update dependencies
mvn dependency:tree     # View dependency tree
```

---

## 🎯 Maven Philosophy (Veteran Summary)

* Don’t fight Maven
* Follow the standard directory layout
* Control versions with `dependencyManagement`
* Use profiles for environment differences
* **Plugins are Maven’s true power**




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