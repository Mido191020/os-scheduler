# CPU Scheduling Simulations

A collection of C++ exercises covering CPU scheduling policies. Standalone implementations are organized by topic: FIFO/SJF, STCF, Round Robin, and proportional-share lottery scheduling.

## Important status note

The root `main.cpp` is an unfinished lottery-scheduling exercise with TODO sections. The root CMake target builds this file, but it does not provide a complete scheduler. The subdirectory programs are independent examples and must be compiled separately.

## Build the root target

Requires CMake 3.27 or newer and a C++17 compiler.

```sh
cmake -S . -B build
cmake --build build
```

## Build a standalone example

For example, build the FIFO and SJF examples from the repository root:

```sh
g++ -std=c++17 M1/FIFO_ALGORITHM.cpp -o /tmp/fifo-scheduler
g++ -std=c++17 M1/SJF_Scheduler_ALGORITHM.cpp -o /tmp/sjf-scheduler
```

Other individual source files are under `M2_STCF/`, `M3 Round Robin/`, and `proportional-share scheduling/`. These simulations use fixed workloads and do not currently have a shared test runner.
