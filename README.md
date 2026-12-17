# Germany Route Planner

A C++ desktop application for interactive, graph-based route
planning in Germany, developed using the Qt framework
and Dijkstra's shortest path algorithm.

## Overview

This project was originally developed as part of a university
programming course during the winter semester 2024/2025.

The application allows users to create, visualize and manage
locations on a map of Germany and calculate the shortest
path between selected locations within a weighted graph.

## Features

- Interactive graphical map of Germany
- Creation and removal of locations
- Management of addresses and points of interest (POIs)
- Geographic distance calculation using the Haversine formula
- Automatic connection of neighboring locations
- Shortest path calculation using Dijkstra's algorithm
- Graphical visualization of calculated routes
- Loading and saving location data from and to text files
- Basic automated tests using Qt Test

## Technologies

- C++17
- Qt Widgets
- CMake
- Qt Test
- Git

## Technical Concepts

- Object-oriented programming
- Inheritance and polymorphism
- Weighted undirected graphs
- Adjacency lists
- Graph algorithms
- Geographic coordinate transformation
- Event-driven programming with Qt Signals and Slots
- File handling and data persistence

## Getting Started

### Prerequisites

- C++17-compatible compiler
- Qt 5 or Qt 6 with Widgets and Test modules
- CMake 3.16 or later
- Qt Creator (recommended)

### Build and Run

Clone the repository:

```bash
git clone REPOSITORY_URL
cd germany-route-planner
```

Open `CMakeLists.txt` in Qt Creator, select a compatible
Desktop Kit, build and run the application.

### Example Data

The `data/` directory contains sample location datasets.

To load a dataset, open the application and select
the Load option from the menu.

## Project Background

The original application was developed as a two-person
university project.

I contributed substantially to its implementation and
am currently maintaining and improving this portfolio version.

## Future Improvements

- Optimize the shortest path algorithm
- Improve code structure and maintainability
- Modernize the graphical user interface
- Extend automated test coverage
- Improve error handling
- Improve cross-platform portability

## Project Status

The core application is functional and has been manually
tested. Further improvements are planned.

This project is intended for educational and portfolio
purposes. Route calculations are based on a predefined
graph rather than a real-world road network.
