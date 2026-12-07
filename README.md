# Ex4 — Recursive Problem Solving

A menu-driven C program featuring five classic problem-solving exercises. Each task uses recursion (and, where needed, backtracking) to find or validate a result.

This is the fourth exercise for the Introduction to Computer Science course at Bar-Ilan University.

## Exercises

| Menu option | Exercise | What it does |
| --- | --- | --- |
| 1 | Robot Paths | Counts the paths from a grid coordinate back to the origin. |
| 2 | The Human Pyramid | Calculates the total weight supported by each person in a five-level pyramid. |
| 3 | Parenthesis Validation | Checks whether `()`, `[]`, `{}`, and `<>` are correctly balanced in an input line. |
| 4 | Queens Battle | Searches for a valid queen placement on a color-coded board. |
| 5 | Crossword Generator | Fills horizontal and vertical slots from a word list, respecting letter intersections. |

Choose **6** from the menu to exit.

## Requirements

- CMake 3.29 or newer
- A C compiler with C11 support

## Build and run

From the project directory, configure and build with CMake:

```powershell
cmake -S . -B build
cmake --build build
```

Run the resulting executable. With a single-configuration CMake generator:

```powershell
.\build\ex4.exe
```

With a multi-configuration generator, the executable is usually under `build\Debug\ex4.exe` (or the configuration you built).

The program is interactive: select an exercise from the menu, then enter the requested values when prompted.

## Sample data

The [`basic_tests`](basic_tests) directory contains sample inputs and expected outputs, organized by exercise. To run the combined sample input from the project directory:

```powershell
.\build\ex4.exe < .\basic_tests\input\full_input.txt
```

Compare the output with [`basic_tests/output/full_output.txt`](basic_tests/output/full_output.txt). If you are using a multi-configuration generator, update the executable path to match your build configuration.

## Project files

- [`ex4.c`](ex4.c) — program implementation
- [`CMakeLists.txt`](CMakeLists.txt) — CMake build configuration
- [`basic_tests/`](basic_tests) — sample input and expected output files
