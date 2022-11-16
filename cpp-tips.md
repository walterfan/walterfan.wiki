# C++ 14

https://en.cppreference.com/w/cpp/utility/tuple/get

# C++ 17
## std::get

```

template< class T, class... Types >
constexpr T& get( std::variant<Types...>& v );

template< class T, class... Types >
constexpr T&& get( std::variant<Types...>&& v );

template< class T, class... Types >
constexpr const T& get( const std::variant<Types...>& v );

template< class T, class... Types >
constexpr const T&& get( const std::variant<Types...>&& v );
```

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