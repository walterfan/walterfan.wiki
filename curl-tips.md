# tips

* post with json
```
curl -X POST https://host/api/v1/commands
   -H 'Content-Type: application/json'
   -H 'Tracking-ID: 2023-02-02_11-12-13'
   -d '{"name":"docker","args":"ps -a"}
```