# FAQ

## How to parse json

```
nlohmann::json json_data = nlohmann::json::parse(json_str);
std::string track_id_ = json_data["track_id"].get<std::string>();
```

# Reference
* https://github.com/nlohmann/json