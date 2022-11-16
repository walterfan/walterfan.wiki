
## std::holds_alternative 

```
template< class T, class... Types >
constexpr bool holds_alternative( const std::variant<Types...>& v ) noexcept;
(since C++17)
```

Checks if the variant v holds the alternative T. The call is ill-formed if T does not appear exactly once in Types...

### Parameters
* v	-	variant to examine
### Return value
* true if the variant currently holds the alternative T, false otherwise.