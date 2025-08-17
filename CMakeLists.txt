cmake_minimum_required(VERSION 3.16)
project(coderabbit_cpp_demo LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Library
add_library(kv STATIC
    src/lru_cache.cpp
)
target_include_directories(kv PUBLIC include)

# CLI app
add_executable(shortcli app/main.cpp)
target_link_libraries(shortcli PRIVATE kv)

# Tests (simple custom runner)
add_executable(tests tests/test_lru.cpp)
target_link_libraries(tests PRIVATE kv)

enable_testing()
add_test(NAME lru_tests COMMAND tests)
