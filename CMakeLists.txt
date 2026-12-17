cmake_minimum_required(VERSION 3.16)

project(GermanyRoutePlanner VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Widgets Test)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Widgets Test)

add_executable(GermanyRoutePlanner
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui

    graph.cpp
    graph.h

    adresse.cpp
    adresse.h

    ort.cpp
    ort.h

    myort.cpp
    myort.h

    poi.cpp
    poi.h

    test_navi.cpp
    test_navi.h

   map_Germany.qrc
)

target_link_libraries(GermanyRoutePlanner PRIVATE
    Qt${QT_VERSION_MAJOR}::Widgets
    Qt${QT_VERSION_MAJOR}::Test
)
