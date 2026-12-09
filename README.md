# OS Playground

![OS Playground: CPU scheduling, process lifecycle and Producer-Consumer](docs/hero.jpg)

**An interactive visual simulator for operating system concepts: CPU scheduling, the process lifecycle and the Producer-Consumer problem.**

New Mansoura University · Supervisor: Dr. Rasha Orban · Teaching Assistant: Eng. Manar Ashraf

**Watch the demo video and see everything in one place:** https://yousef220.github.io/os-playground/


| Team member |
|---|
| Yousef Mohamed Elsayed |
| Hany Galal Abdelsalam |
| Mohammad Hassan Al Mowaffi |

Operating systems do their work invisibly and over time: which process gets the CPU, how a process moves between states, how two programs share a buffer. Static diagrams only show a single moment. OS Playground lets you enter your own data, press a button and watch it happen, step by step.

It is a single HTML file. It runs in any modern browser, works fully offline and needs no installation, no server and no libraries.

## Quick start

1. Download `os-playground.html`.
2. Double-click it. It opens in Chrome, Edge, Firefox or Safari (phones work too).
3. Use the three tabs at the top.

That is all. There is nothing to build or install.

## What is inside

### 1. CPU Scheduling

Enter processes in a table, pick an algorithm and watch an animated Gantt chart and the ready queue.

| Column | Meaning |
|---|---|
| PID | Process number |
| Arrival | Time the process arrives |
| Burst | CPU time the process needs |
| Priority | 1 is the highest priority |

Buttons: **+ Add process**, **✕** (remove), **Random set**, **Example**, **SJF example**, **RR example (q=4)**.

Algorithms: FCFS, SJF (non-preemptive), SRTF (preemptive SJF), Priority (non-preemptive), Priority (preemptive), Round Robin with an adjustable **Quantum**.

Controls: **▶ Animate** builds the Gantt chart one time unit at a time (the **Speed** slider changes the pace), **Show full result** draws the finished chart at once.

Results shown for every run:

| Metric | Meaning |
|---|---|
| Avg waiting | Average of (turnaround − burst) |
| Avg turnaround | Average of (finish − arrival) |
| Avg response | Average of (first time on the CPU − arrival) |
| CPU utilization | Busy time divided by total time |
| Context switches | Times the CPU moved from one process to a different one |

**Compare** runs all six algorithms on the same processes and shows them side by side. The lowest average waiting time is highlighted in green.

### 2. Process Lifecycle

A state diagram with five states: **New, Ready, Running, Waiting (I/O), Terminated**.

* **Next step** advances the system by one time unit. **Auto play** runs it continuously. **+ New process** adds a process. **Reset** starts over. **Time slice** sets how long a process may run before it is preempted.
* The **PCB** panel shows the Process Control Block of the running process: PID, state, program counter, registers, remaining burst and slice left.
* The **Event log** records every transition, and the counter shows how many **context switches** happened. A context switch saves the old process's PCB and loads the new one.

### 3. Producer-Consumer

A producer and a consumer share a bounded buffer.

* **Buffer size** sets the number of slots. **Producer speed** and **Consumer speed** set how fast each side works.
* **Start / Pause**, **Step** and **Reset** control the run.
* A full buffer blocks the producer. An empty buffer blocks the consumer. The `in` and `out` markers show the next write and read slot.
* **Unsafe mode (race condition)** lets both sides update the shared counter without protection. Some updates are lost, the counter stops matching the real number of items, and a warning appears.

## Files in this package

| File | What it is |
|---|---|
| `os-playground.html` | The application (open this) |
| `README.md` | This file |
| `OS-Playground-Technical-Report.pdf` | Design, algorithms, implementation and test results |
| `OS-Playground-Presentation.pptx` | Slides for the exhibition |

## Technology

HTML, CSS and plain JavaScript in one file. No frameworks, no external requests.

## Verification

The scheduling engine was checked against hand-calculated results. For example, four processes with bursts 6, 8, 7 and 3 arriving together give an average waiting time of 7 under SJF. Round Robin with quantum 4 on bursts 24, 3 and 3 gives an average waiting time of 5.67. See the technical report for the full table.

## Team

Yousef Mohamed Elsayed · Hany Galal Abdelsalam · Mohammad Hassan Al Mowaffi
Supervisor: Dr. Rasha Orban · Teaching Assistant: Eng. Manar Ashraf · New Mansoura University
