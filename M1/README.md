# Milestone 1: FIFO and SJF

This folder contains two standalone C++ scheduling demonstrations:

- `FIFO_ALGORITHM.cpp` selects ready jobs in input order.
- `SJF_Scheduler_ALGORITHM.cpp` selects the ready job with the shortest total duration.

Both policies are non-preemptive. The examples use built-in workloads and print simulated execution and turnaround information.

## Build and run

Run from the repository root:

```sh
g++ -std=c++17 M1/FIFO_ALGORITHM.cpp -o /tmp/fifo-scheduler
/tmp/fifo-scheduler
```

The SJF source currently uses `INT_MAX` without including `<climits>`. To compile it without changing the source, supply that header explicitly:

```sh
g++ -std=c++17 -include climits M1/SJF_Scheduler_ALGORITHM.cpp -o /tmp/sjf-scheduler
/tmp/sjf-scheduler
```

These are coursework-style examples, not production schedulers or a shared automated test suite.
