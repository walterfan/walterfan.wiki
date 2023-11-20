# tips

* post with json
```
curl -X POST https://host/api/v1/commands
   -H 'Content-Type: application/json'
   -H 'Tracking-Id: 2023-02-02_11-12-13'
   -d '{"name":"docker","args":"ps -a"}
```

* post example
```
curl --location 'http://127.0.0.1:5000/api/v1/commands' \
--header 'Content-Type: application/json' \
--header 'Tracking-Id: 2023-02-02_11-12-13' \
--data '{
"name":"docker",
"args": "ps -a",
"verify_code": "gTHGXkZ55J"
}'
```