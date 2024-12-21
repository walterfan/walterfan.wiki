## concepts

![image](https://github.com/user-attachments/assets/4c1eccce-dd23-47bc-8070-839059ddcc9d)

## Gradle and Maven

Gradle | Maven
------ | ------
`./gradlew clean` | `./mvnw clean`
`./gradlew build` | `./mvnw install`
`./gradlew test` | `./mvnw test`
`./gradlew bootJar` | `./mvnw spring-boot:repackage`
`./gradlew bootRun` | `./mvnw spring-boot:run`
`./gradlew bootBuildImage` | `./mvnw spring-boot:build-image -DskipTests`


## FAQ
### gradle download slow

进入到自己工程目录下的wrapper文件夹。

2.编辑gradle-wrapper文件

```
使用
mirrors.cloud.tencent.com/gradle
来代替原来的
services.gradle.org/distributions
```
如：distributionUrl=https://mirrors.cloud.tencent.com/gradle/gradle-6.7.1-all.zip

* 华为云源：https://mirrors.huaweicloud.com/repository/maven/
* 阿里云源：https://maven.aliyun.com/repository/public/

## Reference
* https://docs.gradle.org/8.5/userguide/about_manual.html