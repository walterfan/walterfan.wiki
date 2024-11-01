## Get call stack

```
#include <exception>
#include <execinfo.h>
#include <sstream>

std::string get_stack_trace() {
    void *array[10];
    size_t size;
    char **strings;
    size_t i;

    size = backtrace(array, 10);
    strings = backtrace_symbols(array, size);
    std::ostringstream oss;
    oss << "Stack trace:" << std::endl;
    for (i = 0; i < size; i++) {
        oss << strings[i] << std::endl;
    }

    free(strings);
    return oss.str();
}

```

## Cross Compile

```
apt-get install build-essential 
mkdir /usr/local/ARM-toolchain
cd /usr/local/ARM-toolchain 
wget https://releases.linaro.org/components/toolchain/binaries/latest-5/aarch64-linux-gnu/gcclinaro-5.5.0-2017.10-x86_64_aarch64-linux-gnu.tar.xz 
tar –xvf gcc-linaro-5.5.0-2017.10-x86_64_aarch64-linux-gnu.tar.xz 
#vim /etc/bash.bashrc  
export PATH=/usr/local/ARM-toolchain/gcc-linaro-5.5.0-2017.10-x86_64_aarch64-linuxgnu/bin:${PATH}
source /etc/bash.bashrc
aarch64-linux-gnu-gcc  -v 

```


## C++ 14

https://en.cppreference.com/w/cpp/utility/tuple/get

## C++ 17
### std::get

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

### std::holds_alternative 

```
template< class T, class... Types >
constexpr bool holds_alternative( const std::variant<Types...>& v ) noexcept;
(since C++17)
```

Checks if the variant v holds the alternative T. The call is ill-formed if T does not appear exactly once in Types...

#### Parameters
* v	-	variant to examine
### Return value
* true if the variant currently holds the alternative T, false otherwise.