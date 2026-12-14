cmake_minimum_required(VERSION 3.16)

project(tank_battle LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(Threads REQUIRED)
find_package(Curses REQUIRED)

add_library(tank_core
    src/common/Protocol.cpp
    src/common/TcpConnection.cpp
    src/game/Map.cpp
    src/game/GameWorld.cpp
)

target_include_directories(tank_core
    PUBLIC
        ${PROJECT_SOURCE_DIR}/include
)

target_link_libraries(tank_core
    PUBLIC
        Threads::Threads
)

if(WIN32)
    target_link_libraries(tank_core
        PUBLIC
            ws2_32
    )
endif()

add_executable(tank_server
    src/server/main.cpp
    src/server/GameServer.cpp
)

target_link_libraries(tank_server
    PRIVATE
        tank_core
)

add_executable(tank_client
    src/client/main.cpp
    src/client/GameClient.cpp
    src/client/Input.cpp
    src/client/Renderer.cpp
)

target_include_directories(tank_client
    PRIVATE
        ${CURSES_INCLUDE_DIRS}
)

target_link_libraries(tank_client
    PRIVATE
        tank_core
        ${CURSES_LIBRARIES}
)