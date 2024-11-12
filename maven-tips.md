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