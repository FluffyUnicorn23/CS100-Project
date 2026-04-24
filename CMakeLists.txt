# CMAKE_MINIMUM_REQUIRED(VERSION 3.0)


# ADD_EXECUTABLE(chess_game
#     chess/main.cpp
# )

cmake_minimum_required(VERSION 3.14)
project(HighlandersChess)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

# Game executable
add_executable(chess_game
    chess/main.cpp
)

# GoogleTest
FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
)

FetchContent_MakeAvailable(googletest)

enable_testing()

# Test executable
add_executable(runTests
    tests/chess_tests.cpp
)

target_link_libraries(runTests GTest::gtest_main)

include(GoogleTest)
gtest_discover_tests(runTests)