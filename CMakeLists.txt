cmake_minimum_required(VERSION 3.20)
project(cpprunner
    VERSION 0.1.0
    DESCRIPTION "Fast async C++ HTTP web server framework"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Export compile commands for IDEs
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# CMake 3.30+ uses config mode for Boost by default (CMP0167)
if(POLICY CMP0167)
    cmake_policy(SET CMP0167 NEW)
endif()

# --- Dependencies ---
find_package(Boost REQUIRED COMPONENTS system)
find_package(nlohmann_json QUIET)

# --- Library: cpprunner_lib ---
file(GLOB_RECURSE LIB_SOURCES CONFIGURE_DEPENDS src/*.cpp)
# Exclude main.cpp from the library sources
list(FILTER LIB_SOURCES EXCLUDE REGEX ".*main\\.cpp$")

add_library(cpprunner_lib STATIC ${LIB_SOURCES})

target_include_directories(cpprunner_lib
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

target_link_libraries(cpprunner_lib
    PUBLIC
        Boost::system
)

if(nlohmann_json_FOUND)
    target_link_libraries(cpprunner_lib PUBLIC nlohmann_json::nlohmann_json)
endif()

target_compile_options(cpprunner_lib PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
    $<$<CXX_COMPILER_ID:MSVC>:/W4>
)

# --- Executable: cpprunner ---
add_executable(cpprunner src/main.cpp)

target_include_directories(cpprunner
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(cpprunner PRIVATE cpprunner_lib)

target_compile_options(cpprunner PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
    $<$<CXX_COMPILER_ID:MSVC>:/W4>
)

# --- Examples ---
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/examples/CMakeLists.txt)
    add_subdirectory(examples EXCLUDE_FROM_ALL)
endif()

# --- Tests ---
option(CPPRUNNER_BUILD_TESTS "Build tests" OFF)
if(CPPRUNNER_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
