# cpprunner

A fast, async C++ HTTP/1.1 web server framework built on Boost.Asio and Boost.Beast.

## Features

- Async I/O with Boost.Asio thread pool
- HTTP/1.1 request parsing and response building
- Express-style routing with path parameters and wildcards
- Middleware pipeline support
- Static file serving
- JSON support via nlohmann/json

## Requirements

- CMake 3.20+
- C++17-compatible compiler (GCC 9+, Clang 10+, MSVC 2019+)
- Boost 1.74+ (Asio, Beast, System)
- nlohmann/json (optional, auto-detected)

## Building

```bash
# Configure
cmake -B build

# Build
cmake --build build

# Run
./build/cpprunner
```

### With vcpkg (recommended)

```bash
# Install dependencies via vcpkg
vcpkg install

# Configure with vcpkg toolchain
cmake -B build -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake

# Build
cmake --build build
```

### Build options

| Option | Default | Description |
|--------|---------|-------------|
| `CPPRUNNER_BUILD_TESTS` | `OFF` | Build unit and integration tests |

```bash
cmake -B build -DCPPRUNNER_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build
```

## Quick Start

```cpp
#include <cpprunner/server.hpp>
#include <cpprunner/router.hpp>

int main() {
    cpprunner::Router router;

    router.GET("/", [](auto& req, auto& res) {
        res.text("Hello, World!");
    });

    router.GET("/json", [](auto& req, auto& res) {
        res.json({{"status", "ok"}, {"message", "fast!"}});
    });

    router.GET("/users/:id", [](auto& req, auto& res) {
        res.json({{"id", req.params["id"]}});
    });

    cpprunner::Server server("0.0.0.0", 8080, /*threads=*/4);
    server.use(cpprunner::Logger());
    server.use(router);
    server.start();

    return 0;
}
```

## Project Structure

```
cpprunner/
├── CMakeLists.txt          # Root build configuration
├── vcpkg.json              # vcpkg dependency manifest
├── include/
│   └── cpprunner/          # Public headers
├── src/                    # Implementation files
│   └── main.cpp            # Minimal entry point
├── examples/               # Example applications
│   └── hello_world/
└── tests/                  # Unit and integration tests
```

## License

MIT
