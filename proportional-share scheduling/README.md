# Proportional-Share Scheduling

This folder contains a simple lottery scheduler example. The program defines three jobs with different ticket counts and randomly selects a runnable job for one-tick time slices, then reports response and turnaround times.

## Build and run

Run from the repository root:

```sh
g++ -std=c++17 "proportional-share scheduling/lottery.cpp" -o /tmp/lottery-scheduler
/tmp/lottery-scheduler
```

The workload and random seed are generated in the program, so results vary. The folder's design notes discuss possible extensions such as stride scheduling and virtual runtime; those features are not implemented here. The separate root-level lottery skeleton is also incomplete.
