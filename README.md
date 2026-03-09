# OS CPU Scheduler Simulator

A modular, discrete-event C++ simulator demonstrating fundamental Operating System CPU scheduling algorithms. The project evaluates how different policies manage simulated process workloads, demonstrating algorithmic trade-offs between Turnaround Time, Response Time, and Fairness.

## Project Overview

This repository implements scheduling algorithms progression block-by-block. By simulating process control blocks (Jobs with Arrival Times, Durations, and Remaining Times), it exposes edge cases like the **Convoy Effect**, **Late Arrival Starvation**, and **Context Switching** overheads inherent in traditional OS architectures.

## Architecture

```text
  [ Workload Generator ]
           |
           v
    ( 10 Simulated Jobs )
           |
           v
+------------------------+      +------------------------+
|   Dispatcher (Loop)    | ---> |    Policy Modules      |
|  (Tracks Time Ticks)   | <--- | (FIFO, SJF, STCF, RR)  |
+------------------------+      +------------------------+
           |
           v
[ Metrics & Analytics Engine ]
```

## Scheduling Algorithms Implemented

The repository is split into distinct algorithm milestones:

1. **M1: FIFO & SJF**
   - **First-In, First-Out (FIFO)**: The simplest algorithm. Operates strictly sequentially but suffers drastically from the Convoy Effect.
   - **Shortest Job First (SJF)**: Optimizes Turnaround Time by prioritizing short jobs, but acts non-preemptively, failing when short jobs arrive late.

2. **M2: STCF (Shortest Time-to-Completion First)**
   - Introduces **Preemption**. Dynamically re-evaluates the "remaining time" of all active jobs on every CPU tick. Safely halts heavy processes to insert newly arrived quick tasks, solving SJF's weaknesses.

3. **M3: Round Robin**
   - Focuses strictly on optimizing **Response Time**. Introduces a `Time Quantum` (time slice), rapidly context-switching between active processes sequentially to ensure maximum system interactivity.

4. **Proportional-Share (Lottery Scheduling)**
   - Employs a probabilistic, ticket-based approach ensuring complete fairness over time. Processes are granted CPU execution probabilistically relative to their allocated ticket weight, completely bypassing traditional absolute-priority bottlenecks.

## Features

- **Modular Policy Injection**: Capable of hot-swapping routing logic via function pointers.
- **Analytics & Metrics Engine**: Tracks and averages execution statistics (Turnaround Time, Response Time) down to the individual CPU clock tick.
- **Edge-Case Workload Simulators**: Hard-coded trap sequences intended specifically to break simpler algorithms (e.g., Late Arrival Trap).

## Technologies Used

- **Language**: C++
- **Build System**: CMake

## Installation & Usage

Clone the repository and compile using a standard C++ compiler (e.g., `g++` or `CMake`).

```bash
git clone https://github.com/Mido191020/os-scheduler.git
cd os-scheduler
```

To run a specific algorithm test, compile its respective `main.cpp`. For example, running the STCF Preemption simulator:

```bash
cd M2_STCF
g++ STCF_ALGORITHM.cpp -o stcf
./stcf
```
