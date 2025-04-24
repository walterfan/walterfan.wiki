# FAQ

## How to print sql

change config of application-xxx.yml

```
mybatis:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```