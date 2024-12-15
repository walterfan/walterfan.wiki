## Overview
```
mvn clean verify -Djvm.options=-verbose:class
```

## guild
 * https://spring.io/guides/gs/maven/


## maven tips
 * Create a micro service quickly
```
mvn archetype:generate -DgroupId=com.github.walterfan -DartifactId=kanban -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

 * Download source code:
```
  mvn dependency:resolve -Dclassifier=sources
```

 * Download javadoc:
```
  mvn dependency:resolve -Dclassifier=javadoc
``` 

 * skip a testcase
```
mvn clean install -Dmaven.test.skip=true
```

 * only execute one test case
```
mvn -P integration -pl integration clean test -Dtest=XxxTestClass#XxxTestCae

mvn -pl integration clean verify  -Dtest=XxxTestClass#XxxTestCae

mvn -P integration -pl integration clean test > test.log 2>&1

}}}

 * create a simple project
{{{
mvn archetype:generate -DgroupId=com.github.walterfan -DartifactId=hello-cache -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

}}}

