# Round Robin Scheduler

A standalone C++ demonstration of Round Robin scheduling with ten built-in jobs and a fixed time quantum of two ticks. All jobs arrive at time zero. The program reports each time slice and calculates turnaround and response times.

## Build and run

Run from the repository root:

```sh
g++ -std=c++17 "M3 Round Robin/main.cpp" -o /tmp/round-robin
/tmp/round-robin
```

The workload and quantum are defined in the source. Arrival-time handling, I/O blocking, priorities, and configurable workloads are not implemented. Results describe this fixed simulation only.
