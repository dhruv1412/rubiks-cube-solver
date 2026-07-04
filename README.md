# Rubik's Cube Solver

A C++ project that scans a physical Rubik's Cube through a webcam and solves it using **IDA\*** search guided by a precomputed **corner pattern database**. Alongside the solver, the repository also contains three different in-memory cube representations and four different search algorithms, all built behind shared interfaces so they can be swapped in and compared against one another.

![C++](https://img.shields.io/badge/C%2B%2B-14-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?logo=cmake&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv&logoColor=white)

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Solving Algorithms](#solving-algorithms)
- [Pattern Database](#pattern-database)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Build](#build)
  - [Run](#run)
- [Cube Notation](#cube-notation)
- [Notes & Limitations](#notes--limitations)
- [Possible Next Steps](#possible-next-steps)
- [Contributors](#contributors)
- [License](#license)

## Overview

The end-to-end pipeline looks like this:

```
Webcam feed → per-face color scan (OpenCV) → digital cube state → IDA* search (pattern-database heuristic) → move sequence
```

`CubeScanner` reads each face of a physical cube through a webcam and classifies the 9 sticker colors per face. That state is loaded into a `RubiksCube` object, which `IDAstarSolver` then solves using IDA* (Iterative Deepening A*) search, using a precomputed corner pattern database as an admissible heuristic so the search stays fast even on a fully scrambled cube. The result is printed as a sequence of standard cube moves (`R`, `U'`, `F2`, ...).

Beyond the solver itself, the codebase doubles as a comparison exercise: three different cube data structures (a 3D array, a flat 1D array, and a bit-packed board) and four different search algorithms (DFS, BFS, IDDFS, IDA*), all implementing the same interfaces so any model can be paired with any solver. In total it's around 2,700 lines of C++.

## Features
- **Three interchangeable cube representations** — `RubiksCube3dArray`, `RubiksCube1dArray`, and `RubiksCubeBitboard` — all implementing the same abstract `RubiksCube` interface, making it possible to benchmark them against each other.
- **Four search algorithms** — DFS, BFS, IDDFS, and IDA* — showing the progression from brute-force search to a heuristic-guided one.
- **A corner pattern database** used as an admissible IDA* heuristic, generated once via breadth-first search and persisted to disk so it never needs to be rebuilt at runtime.
- **Live webcam cube scanning** with OpenCV — captures each face, classifies its 9 sticker colors by HSV thresholding, previews the result, and lets you rescan a face before committing it.
- **Standard cube notation** (`U`, `U'`, `U2`, `D`, `D'`, `D2`, ...) for solution output, so a solution can be applied directly to a real cube.

## Project Structure

```
rubiks-cube-solver/
├── main.cpp                              # Entry point: scan → solve → print moves
├── CMakeLists.txt                        # Build config (C++14 + OpenCV)
├── bits/
│   └── stdc++.h                          # Portable stand-in for GCC's <bits/stdc++.h>
├── Model/
│   ├── RubiksCube.h / RubiksCube.cpp     # Abstract cube interface shared by all representations
│   ├── RubiksCube3dArray.cpp             # Cube state as char[6][3][3]
│   ├── RubiksCube1dArray.cpp             # Cube state as a flat char[54]
│   └── RubiksCubeBitboard.cpp            # Cube state packed into uint64_t[6] (fastest of the three)
├── Solver/
│   ├── DFSSolver.h                       # Depth-limited depth-first search
│   ├── BFSSolver.h                       # Breadth-first search (optimal, memory-heavy)
│   ├── IDDFSSolver.h                     # Iterative deepening DFS (optimal, memory-light)
│   └── IDAstarSolver.h                   # IDA* guided by the corner pattern database
├── PatternDatabases/
│   ├── PatternDatabase.h / .cpp          # Generic move-count table backed by a NibbleArray
│   ├── CornerPatternDatabase.h / .cpp    # Indexes corner permutation + orientation
│   ├── CornerDBMaker.h / .cpp            # Builds the corner database via BFS and writes it to disk
│   ├── PermutationIndexer.h              # O(n) Lehmer-code permutation ranking
│   ├── NibbleArray.h / .cpp              # 4-bit-per-entry packed array
│   └── math.h / .cpp                     # factorial / nPk / nCk helpers
├── Databases/
│   └── cornerDepth5V1.txt                # Precomputed corner pattern database (~48 MB)
└── Scanner/
    └── CubeScanner.h / .cpp              # Webcam capture + HSV color classification (OpenCV)
```

> `Model/PatternDatabase/PatternDatabase.h` is an earlier, superseded scaffold (a stub `getEstimate()` that always returns 0) — it isn't part of the build. The real implementation lives in `PatternDatabases/`.

## Solving Algorithms

| Solver | Approach | Optimal? | Practical limit |
|---|---|---|---|
| `DFSSolver` | Depth-limited depth-first search | No | Only succeeds if a solution exists within the fixed depth limit |
| `BFSSolver` | Brute-force breadth-first search over all 18 moves | Yes | Explores every state layer by layer — memory and time blow up beyond a light shuffle (~6–7 moves) |
| `IDDFSSolver` | Repeated depth-limited DFS with an increasing depth bound | Yes | Avoids BFS's memory cost, but re-explores shallow states on every iteration |
| `IDAstarSolver` | Best-first search over a priority queue, bounded by an iteratively raised `f = depth + heuristic` threshold | Yes (with an admissible heuristic) | Uses the corner pattern database as its heuristic — the only one of the four fast enough for an arbitrarily scrambled cube |

All four solvers work with any of the three cube representations, since they're templated on the cube type and its hash function (e.g. `IDAstarSolver<RubiksCubeBitboard, HashBitboard>`).

## Pattern Database

`IDAstarSolver` relies on a **corner pattern database**: a precomputed table giving the exact minimum number of moves needed to solve just the 8 corner pieces (ignoring edges) from any reachable arrangement. Because solving the corners alone can never take more moves than solving the whole cube, this number is a safe lower bound — an *admissible heuristic* — that lets IDA* prune the search dramatically compared to an uninformed search.

How it's built and used:
- `CornerDBMaker::bfsAndStore()` runs a breadth-first search outward from the solved state, recording the move count for every corner configuration it reaches.
- `CornerPatternDatabase::getDatabaseIndex()` maps a cube's corner permutation (ranked in O(n) via the Lehmer-code-based `PermutationIndexer`) and corner orientation (encoded as a base-3 number) into a single array index.
- Move counts are stored 4 bits at a time in a `NibbleArray`, halving memory versus one byte per entry.
- The finished table is serialized with `PatternDatabase::toFile()` and shipped in the repo at `Databases/cornerDepth5V1.txt`, so it only has to be generated once.

## Getting Started

### Prerequisites
- A C++14-capable compiler — the project's CMake configuration points at OpenCV's prebuilt Windows binaries with the `vc16` (MSVC) runtime, and the hardcoded paths in the repo reference a CLion project on Windows
- CMake 3.20+
- [OpenCV](https://opencv.org/) (used by `CubeScanner`)
- A webcam, if you want to use the live cube scanner

### Build
1. Clone the repo:
   ```bash
   git clone https://github.com/dhruv1412/rubiks-cube-solver.git
   cd rubiks-cube-solver
   ```
2. Point CMake at your own OpenCV install. In `CMakeLists.txt`, update:
   ```cmake
   set(OpenCV_DIR "D:/opencv/build")
   set(OpenCV_RUNTIME "vc16")
   ```
   to match where OpenCV is installed on your machine. On Linux/macOS you can typically drop the `OpenCV_RUNTIME` line entirely and just point `OpenCV_DIR` at the folder containing `OpenCVConfig.cmake`.
3. Configure and build:
   ```bash
   mkdir build && cd build
   cmake ..
   cmake --build .
   ```

### Run
Before your first run:
- **Database path** — `main.cpp` currently points at a hardcoded absolute path:
  ```cpp
  string fileName = "C:\\Users\\Pranav\\CLionProjects\\rubiks-cube-solver\\Databases\\cornerDepth5V1.txt";
  ```
  Update this to point at `Databases/cornerDepth5V1.txt` in your own copy of the repo, then rebuild.
- **Camera index** — `CubeScanner scanner(0);` opens camera `0` (your system's default webcam); change the index if you need a different one.

Run the built executable. A window opens showing the webcam feed with a 3×3 grid overlay — align one face of the cube inside it:

| Key | Action |
|---|---|
| `SPACE` | Capture the currently aligned face |
| `N` | Accept the scan and move to the next face |
| `R` | Re-scan the current face |

The scan order is fixed by the code (the `RubiksCube::FACE` enum) and must be followed exactly: **Up → Left → Front → Right → Back → Down**. Keep the cube in a fixed orientation in your hands throughout, since "left," "right," and "back" are all relative to whichever face you scan first as "up."

Once the last face is confirmed, the solution prints to the console, followed by the solved cube in planar layout:
```
R U R' F2 L' U2 B D' ...

Rubik's Cube:

       W W W 
       W W W 
       W W W 

G G G  R R R  B B B  O O O 
G G G  R R R  B B B  O O O 
G G G  R R R  B B B  O O O 

       Y Y Y 
       Y Y Y 
       Y Y Y 
```

## Cube Notation

| Move | Meaning |
|---|---|
| `U` / `U'` / `U2` | Turn the Up face clockwise / counter-clockwise / 180° |
| `D` / `D'` / `D2` | Turn the Down face clockwise / counter-clockwise / 180° |
| `L` / `L'` / `L2` | Turn the Left face clockwise / counter-clockwise / 180° |
| `R` / `R'` / `R2` | Turn the Right face clockwise / counter-clockwise / 180° |
| `F` / `F'` / `F2` | Turn the Front face clockwise / counter-clockwise / 180° |
| `B` / `B'` / `B2` | Turn the Back face clockwise / counter-clockwise / 180° |

(`'` = counter-clockwise/"prime", `2` = turn the face twice / 180°.) These 18 moves are what every solver in this repo searches over.

## Notes & Limitations
- Both the OpenCV path (`CMakeLists.txt`) and the database path (`main.cpp`) are absolute paths from the original development machines and need to be edited for your own setup (covered under [Build](#build) and [Run](#run)).
- Only a **corner** pattern database is used for the IDA* heuristic — there's no edge pattern database yet, so the heuristic isn't as tight as it could be.
- `CornerDBMaker`'s BFS stops at depth 8 (`if (curr_depth == 9) break;`), so it may not assign an exact value to every reachable corner configuration — very deeply scrambled corners could hit an unpopulated entry in the table.
- `bits/stdc++.h` here is a small custom header, not GCC's real one — it just bundles the standard headers the project uses, so the code also builds on compilers (MSVC, Clang) that don't ship the original.
- Plain DFS and BFS are only practical for lightly scrambled cubes, since the search space grows 18x with every additional move; IDDFS and IDA* scale further, and IDA* with the pattern database is the only one of the four fast enough for an arbitrarily scrambled cube.
- No license file is currently included.

## Possible Next Steps
- Add an edge pattern database alongside the corner one to tighten the IDA* heuristic and shorten solve times.
- Move the OpenCV and database paths into CMake cache variables or a small config file so the project builds without manual edits.
- Add a CLI option to choose the cube representation/solver instead of editing `main.cpp` and recompiling.
- Add automated tests around the move logic (`isSolved`, `move`/`invert` round-trips) across all three cube representations.

## License
No license file is currently included in this repository, so all rights are reserved by default. Consider adding an open-source license (e.g. MIT) if you'd like others to reuse or contribute to this code.
