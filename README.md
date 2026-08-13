A Java version of Conway's Game of Life which renders in real time using LWJGL (OpenGL). It utilizes a double buffered grid system; the simulation also allows for different initial configurations through polymorphic pattern insertions.

---

## Features

* **Real-Time OpenGL Rendering**: This program generates the game of life simulation grid at interactive frame rates using LWJGL along with a custom Graphics2D wrapper.
* **Multiple Seed Patterns**: The program supports multiple types of seed patterns, including Glider, Acorn, Blinker, Block, and Pulsar. Each pattern is implemented as a concrete subclass of the abstract `Pattern` class.
* **Double Buffered Grid Updates**: When updating the grid, the simulator first calculates the values of the next generation into a second buffer. After calculations finish, the grid references are swapped so neighbor counting stays consistent.
* **Standard Conway Rules**: Implements standard Conway rules (underpopulation, overpopulation, reproduction, and survival) along with boundary checks.
* **Test Suite**: Contains a test suite written using JUnit to verify simulator correctness and pattern validity.

---

## Architecture

The architecture used in this project is as follows:

```
┌──────────────────┐
│ ConwaysLife.java │ (Main Loop + OpenGL Rendering)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  LifeSimulator   │ (Grid State / Neighbor Counting / Double Buffer Update)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Pattern (ABC)  │ (Abstract Base Class)
└────────┬─────────┘
         │
 ┌───────┴────────┐
 │ • PatternGlider │
 │ • PatternAcorn  │
 │ • PatternBlinker│
 │ • PatternBlock  │
 │ • PatternPulsar │
 └────────────────┘
```

### Major Design Decisions Made
* **`Pattern` (Abstract Class)**: Defines the required interface for all seed patterns (`getSizeX()`, `getSizeY()`, `getCell(x, y)`).
* **`LifeSimulator`**: Handles grid state management, applying Conway rules on each tick, and placing seed patterns with bounds checking.
* **`ConwaysLife`**: Main entry point for LWJGL window creation, running the render loop, and processing user keyboard events (ESC key closes).

---

## Running the Simulation

### Pre-Requisites
* Java 11+ installed
* LWJGL Libraries included in `lib/` and `lwjgl-lib/`

### Building & Running
```bash
# Compile source files including custom graphics and utility packages
javac -cp "lib/*:lwjgl-lib/*" -d out src/*.java src/edu/usu/*/*.java

# Run simulation
java -cp "out:lib/*:lwjgl-lib/*" ConwaysLife
```

*Press **ESC** to quit.*
