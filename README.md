# Advanced Operating Systems - Short Study Notes

This README is a compact revision guide for key Advanced Operating Systems topics. It is designed for quick study before exams, while still keeping the explanations clear enough for MSc-level understanding.

## 1. Introduction to Operating Systems

### What is an operating system?

An **Operating System (OS)** is system software that controls computer hardware and provides services for application programs and users. It sits between the user/application and the physical machine.

### Why an operating system is needed

Without an OS:

- Users would need to control hardware directly.
- Programs would compete for CPU, memory, and devices without coordination.
- File storage, input/output, and networking would be difficult to manage.

The OS makes computer systems usable, efficient, and safer.

### OS as a resource manager

The OS manages limited resources such as:

- CPU time
- Main memory
- I/O devices
- Secondary storage
- Network connections

Its job is to decide **who gets what resource, when, and for how long**.

### OS as an interface between user/application and hardware

Applications do not usually access hardware directly. They request services from the OS through:

- system calls
- libraries
- command interpreters
- graphical interfaces

This gives abstraction. For example, a program reads a file using a file API instead of handling disk sectors itself.

### Main responsibilities of an OS

- Process management
- Memory management
- Device and I/O management
- File system management
- Network management
- Security and protection
- User interaction and system interface

### Main OS managers

| Manager | Main Responsibility | Example |
| ------- | ------------------- | ------- |
| Processor Manager | Allocates CPU time, schedules processes, handles context switching | Choosing which process runs next |
| Memory Manager | Tracks memory use, allocates/deallocates RAM, supports virtual memory | Loading a process into memory |
| Device Manager | Controls I/O devices and coordinates access to them | Managing keyboard, printer, or disk access |
| File Manager | Creates, stores, organizes, and protects files/directories | Saving a document in a folder |
| Network Manager | Manages communication over networks and shared resources | Sending data through TCP/IP |
| User Interface | Allows users to interact with the system | Shell, terminal, or desktop GUI |

### Types of operating systems

#### Batch systems

- Jobs are collected and executed in batches.
- There is little or no direct user interaction during execution.
- Good for large repetitive jobs.

Example: Payroll processing.

#### Interactive systems

- Users interact with the system while programs are running.
- Quick response is important.
- Common in desktops and general-purpose servers.

Example: Editing a file while listening to music.

#### Real-time systems

- Correctness depends on both logical result and timing.
- The system must respond within strict deadlines.
- Often used in embedded and control systems.

Example: Airbag control or industrial robot control.

#### Hybrid systems

- Combine features of multiple system types.
- A system may support interactive users while also handling batch jobs or time-critical tasks.

Example: A modern server running background analytics and live user requests.

### Comparison of system types

| Feature | Batch | Interactive | Real-time | Hybrid |
| ------- | ----- | ----------- | --------- | ------ |
| User interaction | Very low | High | Usually limited | Mixed |
| Response requirement | Not immediate | Fast | Deadline-based | Depends on component |
| Main goal | Throughput | User responsiveness | Predictable timing | Flexibility |
| Common use | Payroll, reports | PCs, workstations | Medical/control systems | Modern enterprise systems |

### Important system concepts

#### Multiprogramming

- Several programs are kept in memory at the same time.
- When one process waits for I/O, the CPU can run another process.
- This improves CPU utilization.

#### Time-sharing / multitasking

- CPU time is divided into small slices among users or processes.
- Gives the impression that many tasks run at once.
- Improves responsiveness in interactive systems.

#### Multiprocessing

- A system has two or more CPUs/cores.
- Processes can run truly in parallel.
- Improves throughput and reliability.

#### Virtual memory

- Gives each process the illusion of having a large, continuous memory space.
- Uses disk space to extend apparent main memory.
- Allows execution of programs larger than physical RAM.

#### Swapping

- A process can be moved temporarily from main memory to secondary storage and brought back later.
- Helps free RAM for other processes.
- Swapping is slower than RAM access, so too much swapping hurts performance.

## 2. Process Management - Process Concepts

### Program vs Process

| Program | Process |
| ------- | ------- |
| Passive set of instructions stored on disk | Active execution of a program |
| Static | Dynamic |
| Has code only | Has code, state, memory, and resources |

### Process as a program in execution

A **process** is a program that is currently running. It includes:

- program code
- current activity
- memory space
- CPU register values
- open files and other resources

### Why modern computers support multiple processes

Modern systems run many processes because they need to:

- keep the CPU busy
- serve multiple users or applications
- overlap computation with I/O
- provide responsiveness
- isolate applications for safety

### Process lifecycle

Processes move through different states as they are created, scheduled, wait for events, and finish.

### Process states

- **New**: The process is being created.
- **Ready**: The process is in memory and waiting for CPU time.
- **Running**: The CPU is executing the process.
- **Waiting**: The process is waiting for an event such as I/O completion.
- **Terminated**: The process has finished or has been stopped.

### Text-based process state diagram

```text
New -> Ready -> Running -> Terminated
Ready <-> Running
Running -> Waiting
Waiting -> Ready
```

A clearer view with labels:

```text
New --admitted--> Ready --scheduler dispatch--> Running --exit--> Terminated
Running --I/O or event wait--> Waiting --I/O or event completion--> Ready
Running --interrupt / preemption--> Ready
```

### State transitions

- **admitted**: The OS accepts a newly created process into the ready queue.
- **scheduler dispatch**: The CPU scheduler chooses a ready process to run.
- **interrupt**: The running process is forced off the CPU, usually because of preemption or a higher-priority event.
- **I/O or event wait**: The process cannot continue until input/output or some event completes.
- **I/O or event completion**: The waiting process becomes ready again.
- **exit**: The process finishes execution and leaves the system.

### Process Control Block (PCB)

#### Definition

A **Process Control Block (PCB)** is a data structure maintained by the OS for each process.

#### Why PCB is needed

The OS needs a PCB so it can:

- track each process correctly
- stop and restart processes
- perform scheduling
- manage resources safely

#### Information stored in a PCB

- **Process state**: new, ready, running, waiting, terminated
- **Program counter**: address of the next instruction to execute
- **CPU registers**: current register contents
- **CPU scheduling information**: priority, queue pointers, scheduling parameters
- **Memory-management information**: base/limit registers, page tables, segment tables
- **Accounting information**: CPU usage, process ID, owner, time limits
- **I/O status information**: open files, allocated devices, pending I/O

#### Real-world analogy for PCB

Think of the PCB like a **student record file** in a university office. The student still exists whether or not they are currently in class, and the office can use the record to know identity, status, history, and what should happen next. In the same way, the OS uses the PCB to manage a process even when the process is not currently running.

### Context switching

#### What it is

A **context switch** happens when the CPU stops running one process or thread and starts running another.

#### Why it is necessary

Context switching is needed for:

- multitasking
- time-sharing
- preemptive scheduling
- switching when a process blocks for I/O

#### What happens during a context switch

- Save the current process state into its PCB.
- Load the next process state from its PCB.
- Update memory and scheduling information.
- Resume execution of the new process.

#### Cost of context switching

Context switching adds overhead because the CPU spends time switching instead of doing useful work.

Costs include:

- saving/loading registers
- scheduler activity
- cache disruption
- memory translation effects

Too many context switches reduce performance.

## 3. Threads

### What is a thread?

A **thread** is the basic unit of CPU utilization inside a process. A process may contain one thread or many threads.

### Thread as a basic unit of CPU utilization

Each thread has its own:

- Thread ID
- Program Counter
- Register Set
- Stack

Threads within the same process share many resources.

### Shared resources among threads

Threads of the same process typically share:

- Code section
- Data section
- Open files
- Signals and other OS resources

### Process vs Thread

| Feature | Process | Thread |
| ------- | ------- | ------ |
| Definition | Independent executing program instance | Execution path inside a process |
| Address space | Separate | Shared within same process |
| Resource ownership | Owns resources | Uses process resources |
| Communication | More expensive | Easier within same process |
| Context switch cost | Higher | Lower |
| Failure impact | Usually isolated | A bad thread may affect whole process |

### Single-threaded process

- Has one execution path.
- Does one main task at a time.
- Simpler, but less responsive for mixed workloads.

### Multithreaded process

- Has multiple execution paths inside one process.
- Allows concurrent activities within the same application.
- Improves responsiveness and resource usage.

### Practical example

A word processor can use:

- one thread for typing response
- one thread for spelling and grammar checking
- one thread for displaying graphics

This allows the application to remain responsive while doing background work.

### Benefits of multithreading

#### Responsiveness

- One thread can continue interacting with the user while another waits or performs background work.

#### Resource sharing

- Threads share the same address space and resources, so sharing data is easier than between separate processes.

#### Economy

- Creating and switching threads is usually cheaper than creating and switching full processes.

#### Scalability

- Multiple threads can run in parallel on multicore systems.

### Types of threads

#### User threads

- Managed by a user-level thread library.
- The kernel may not know about each thread.
- Fast to create and manage.

#### Kernel threads

- Managed directly by the operating system kernel.
- The kernel schedules them.
- Better integration with blocking I/O and multiprocessors.

### User Threads vs Kernel Threads

| Feature | User Threads | Kernel Threads |
| ------- | ------------ | -------------- |
| Managed by | User library | Operating system kernel |
| Speed | Faster to create/switch | Slower than user threads |
| Kernel awareness | Kernel may not know each thread | Kernel knows each thread |
| Blocking effect | One blocking system call may block whole process in many-to-one systems | Blocking usually affects only the calling thread |
| Parallelism on multicore | Limited in many-to-one | Supported |

### Thread models

#### Many-to-One model

- Many user threads are mapped to one kernel thread.
- Thread management is fast.
- But if one thread blocks in the kernel, all threads may block.
- No true parallelism on multiple cores.

#### One-to-One model

- Each user thread maps to one kernel thread.
- Better concurrency and parallelism.
- Higher overhead due to more kernel involvement.

#### Many-to-Many model

- Many user threads are multiplexed over a smaller or equal number of kernel threads.
- Tries to balance flexibility and efficiency.

## 4. Process Scheduling

### What is CPU scheduling?

**CPU scheduling** is the OS activity of selecting one process from the ready queue and assigning the CPU to it.

### Why scheduling is important in multiprogrammed systems

In multiprogramming, several processes are ready to run. Scheduling is needed to:

- keep the CPU busy
- improve throughput
- reduce waiting
- improve response for interactive tasks
- share CPU fairly

### CPU burst and I/O burst

- **CPU burst**: Time during which a process uses the CPU.
- **I/O burst**: Time during which a process waits for I/O.

Many processes alternate between CPU bursts and I/O bursts.

### CPU-I/O burst cycle

```text
CPU burst -> I/O burst -> CPU burst -> I/O burst -> ...
```

CPU-bound processes have longer CPU bursts. I/O-bound processes have frequent I/O bursts.

### Short-term scheduler / CPU scheduler

- Selects a process from the ready queue.
- Runs very frequently.
- Must be efficient because it affects system performance directly.

### Ready queue

- Collection of processes that are in main memory and ready to execute.
- The scheduler selects from this queue.

### Dispatcher

The **dispatcher** gives control of the CPU to the selected process. It handles:

- context switching
- switching to user mode
- jumping to the correct instruction

The time needed by the dispatcher is called **dispatch latency**.

### When CPU scheduling decisions happen

1. **Running -> Waiting**  
   The process requests I/O or waits for an event.

2. **Running -> Ready**  
   The process is preempted.

3. **Waiting -> Ready**  
   The process finishes waiting and becomes ready.

4. **Process terminates**  
   The CPU becomes free for another process.

### Preemptive scheduling

- The OS can take the CPU away from a running process.
- Improves responsiveness.
- Needed for time-sharing systems.
- Requires careful handling of shared data.

### Non-preemptive scheduling

- Once a process gets the CPU, it keeps it until it finishes, blocks, or yields.
- Simpler to implement.
- Can cause poor response for short jobs.

### Preemptive vs Non-preemptive scheduling

| Feature | Preemptive | Non-preemptive |
| ------- | ---------- | -------------- |
| CPU can be taken away | Yes | No |
| Response time | Usually better | Usually worse for interactive jobs |
| Complexity | Higher | Lower |
| Overhead | More context switches | Fewer context switches |
| Example | Round Robin | FCFS |

### Scheduling criteria

- **CPU utilization**: Percentage of time the CPU is busy
- **Throughput**: Number of completed processes per unit time
- **Turnaround time**: Total time from arrival to completion
- **Waiting time**: Total time spent waiting in the ready queue
- **Response time**: Time from arrival until first CPU service

### Important formulas

- **Completion Time (CT)** = Time at which process finishes execution
- **Turnaround Time (TAT)** = `CT - AT`
- **Waiting Time (WT)** = `TAT - BT`
- **Response Time (RT)** = `First CPU Start Time - AT`
- **Average Waiting Time** = `Total WT / Number of Processes`
- **Average Turnaround Time** = `Total TAT / Number of Processes`

## 5. Scheduling Algorithms

### 5.1 FCFS - First Come First Serve

#### Meaning

Processes are served in the order they arrive.

#### How it works

- The ready queue acts like a normal queue.
- The first arriving process gets the CPU first.

#### Nature

- Non-preemptive

#### Advantages

- Very simple
- Easy to implement
- Fair in order of arrival

#### Disadvantages

- Short processes may wait behind long ones
- Poor average waiting time in many cases
- Not good for interactive systems

#### Convoy effect

The **convoy effect** happens when a long CPU-bound process holds the CPU, causing many short I/O-bound processes to wait behind it.

#### Example

Processes:

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 1 |

Gantt Chart:

```text
|   P1   |  P2  | P3 |
0        5      8    9
```

Calculation:

| Process | AT | BT | CT | TAT = CT - AT | WT = TAT - BT |
| ------- | -- | -- | -- | ------------- | ------------- |
| P1 | 0 | 5 | 5 | 5 | 0 |
| P2 | 1 | 3 | 8 | 7 | 4 |
| P3 | 2 | 1 | 9 | 7 | 6 |

- **Average WT** = `(0 + 4 + 6) / 3 = 3.33`
- **Average TAT** = `(5 + 7 + 7) / 3 = 6.33`

### 5.2 SJF - Shortest Job First

#### Meaning

The process with the smallest next CPU burst is selected first.

#### Key idea

- Chooses the shortest job among ready processes
- Can be **non-preemptive** or **preemptive**

#### Two versions

- **Non-preemptive SJF**: Once selected, the process keeps the CPU until it finishes or blocks.
- **Preemptive SJF / Shortest Remaining Time First (SRTF)**: If a new process arrives with a smaller remaining time, it preempts the current one.

#### Advantages

- Can minimize average waiting time

#### Disadvantages

- The next CPU burst is hard to know exactly
- Long processes may suffer starvation

#### Example (Non-preemptive SJF)

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1 | 0 | 6 |
| P2 | 0 | 2 |
| P3 | 0 | 8 |
| P4 | 0 | 3 |

Gantt Chart:

```text
| P2 |  P4  |    P1    |     P3     |
0    2      5         11           19
```

Short note: In **SRTF**, the same idea is used, but a newly arrived shorter job can interrupt the running process.

### 5.3 Priority Scheduling

#### Meaning

Each process is assigned a priority. The CPU is given to the process with the highest priority.

Note: Some systems use **lower number = higher priority**, while others use the opposite. Always check the question.

#### Nature

- Can be preemptive
- Can be non-preemptive

#### Problem: starvation

Low-priority processes may wait for a very long time if higher-priority jobs keep arriving.

#### Solution: aging

**Aging** gradually increases the priority of waiting processes so they do not wait forever.

#### Example

Assume smaller number means higher priority.

| Process | Arrival Time | Burst Time | Priority |
| ------- | ------------ | ---------- | -------- |
| P1 | 0 | 4 | 3 |
| P2 | 0 | 3 | 1 |
| P3 | 0 | 2 | 2 |

Gantt Chart:

```text
|  P2  | P3 |   P1   |
0      3    5        9
```

### 5.4 Round Robin Scheduling

#### Meaning

Each process gets the CPU for a fixed **time quantum** or **time slice**.

#### How it works

- Processes are stored in FIFO order.
- A process runs for at most one quantum.
- If it does not finish, it is moved to the end of the ready queue.

#### Nature

- Preemptive

#### Effect of time quantum

- **Very small quantum**: Better response, but many context switches
- **Very large quantum**: Becomes similar to FCFS

#### Main issue

- Context-switching overhead can become large if the quantum is too small

#### Example

Time Quantum = `2`

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1 | 0 | 5 |
| P2 | 0 | 3 |
| P3 | 0 | 1 |

Gantt Chart:

```text
| P1 | P2 | P3 | P1 | P2 | P1 |
0    2    4    5    7    8    9
```

### 5.5 Multilevel Queue Scheduling

#### Meaning

The ready queue is divided into multiple queues based on process type.

#### Key idea

Processes are permanently assigned to different queues, such as:

- foreground / interactive processes
- background / batch processes

Each queue can use a different scheduling policy.

Example:

- Interactive queue uses **Round Robin**
- Batch queue uses **FCFS**

The system also needs a rule for deciding which queue gets CPU time, such as:

- fixed priority between queues
- time slice among queues

## 6. Process Synchronization

### What is process synchronization?

**Process synchronization** is the coordination of concurrent processes or threads so they access shared data safely and in the correct order.

### Why synchronization is needed

Without synchronization:

- shared data can become inconsistent
- process results may depend on timing
- errors may appear rarely and be hard to reproduce

### Cooperating processes

Processes are called **cooperating** when they can affect or be affected by other processes. They often share:

- data
- files
- buffers
- devices

### Shared data and data inconsistency

If two or more processes update shared data at the same time without control, the final result may be wrong.

### Concurrent execution

Concurrent execution means multiple processes or threads make progress during overlapping time periods. This may happen through:

- actual parallelism on multiple cores
- interleaving on a single CPU

### Producer-Consumer problem

- The **producer** creates data and places it into a buffer.
- The **consumer** removes data from the buffer.
- The buffer has limited size.
- The producer must wait if the buffer is full.
- The consumer must wait if the buffer is empty.

This is a classic synchronization problem because both sides share the same buffer.

### Race condition

A **race condition** occurs when the outcome of execution depends on the exact timing of concurrent operations.

#### Example with `count++` and `count--`

Suppose `count = 5`.

Two threads execute at the same time:

- Thread A does `count++`
- Thread B does `count--`

These operations are not single-step operations. They usually involve:

1. Read `count`
2. Modify the value
3. Write it back

If both threads read `5` before either writes back, the final result may become `4` or `6` instead of the correct `5`.

### Critical section problem

#### Critical section

The **critical section** is the part of a program where shared data or shared resources are accessed.

#### Entry section

Code that asks permission to enter the critical section.

#### Exit section

Code that releases the critical section.

#### Remainder section

All other code that does not access the shared resource.

```text
do {
    entry section
    critical section
    exit section
    remainder section
} while (true);
```

### Requirements of a correct critical-section solution

#### 1. Mutual Exclusion

Only one process/thread can be in the critical section at a time.

#### 2. Progress

If no one is in the critical section and some processes want to enter, the selection of the next one should not be postponed forever.

#### 3. Bounded Waiting

After a process requests entry, there must be a limit on how many times others can enter before it gets its turn.

### Synchronization solutions

#### Peterson's solution

- Classic software solution for two processes
- Uses shared variables and busy waiting
- Important for theory
- Not ideal for modern practical systems

#### Test-and-Set

- Hardware-supported atomic instruction
- Used to build locks
- Ensures only one process acquires the lock at a time

#### Locks / Mutex

- A **lock** or **mutex** protects a critical section.
- A thread must acquire it before entering and release it after leaving.

#### Semaphores

##### What is a semaphore?

A **semaphore** is an integer-based synchronization tool accessed only through atomic operations.

##### `wait()` operation

- Decreases the semaphore value
- If resource is not available, the caller waits

##### `signal()` operation

- Increases the semaphore value
- Wakes a waiting process if needed

##### Binary semaphore

- Value is usually `0` or `1`
- Similar to a mutex

##### Counting semaphore

- Value can be any non-negative integer
- Used when several identical resources are available

##### Simple pseudo-code

```text
wait(mutex)
critical section
signal(mutex)
```

### Classic synchronization problems

#### Bounded Buffer Problem

- Producer and consumer share a finite buffer
- Need synchronization to avoid overflow and underflow

#### Readers-Writers Problem

- Many readers can read together
- Writers need exclusive access
- The challenge is balancing correctness and fairness

#### Dining Philosophers Problem

- Philosophers share chopsticks/forks
- Each needs two to eat
- Poor control can cause deadlock or starvation

## 7. Deadlocks

### What is a deadlock?

A **deadlock** is a situation in which a set of blocked processes each waits for a resource held by another process in the same set, so none of them can proceed.

### Resource request, use, and release cycle

Typical resource usage follows this pattern:

1. Request resource
2. Use resource
3. Release resource

Problems arise when processes hold some resources while waiting for others.

### Types of resources

#### Physical resources

- CPU cycles
- Memory
- Printers
- Storage devices

#### Logical resources

- Files
- Semaphores
- Mutex locks
- Database locks

### Four necessary deadlock conditions

| Condition | Meaning | Example |
| --------- | ------- | ------- |
| Mutual Exclusion | At least one resource is non-shareable | Only one process can use a printer at a time |
| Hold and Wait | A process holds one resource while waiting for another | A process holds a file lock and requests a printer |
| No Preemption | Resources cannot be taken away forcibly | A lock is released only by the holder |
| Circular Wait | A circular chain of waiting exists | P1 waits for P2, P2 waits for P3, P3 waits for P1 |

If even one of these conditions is prevented, deadlock cannot occur.

### Resource Allocation Graph (RAG)

A RAG is a directed graph used to represent resource allocation and requests.

- **Process node**: usually shown as a circle
- **Resource node**: usually shown as a square
- **Request edge**: from process to resource
- **Assignment edge**: from resource to process

Simple idea:

```text
P1 -> R1   means P1 is requesting R1
R1 -> P2   means R1 is allocated to P2
```

### Meaning of a cycle

- If the graph has **no cycle**, there is **no deadlock**.
- If the graph has a **cycle** and each resource has **one instance**, **deadlock exists**.
- If the graph has a **cycle** and some resources have **multiple instances**, **deadlock may exist**, but not always.

### Deadlock handling methods

1. Ignore the problem
2. Deadlock prevention
3. Deadlock avoidance
4. Deadlock detection and recovery

### 1. Ignore the problem

- Also called the **ostrich approach**
- Assume deadlock is rare and the cost of handling it is not worth it
- Sometimes used in general-purpose systems

### 2. Deadlock prevention

The idea is to break at least one of the four necessary conditions.

Examples:

- make resources shareable where possible
- require all resources to be requested at once
- allow preemption in some cases
- impose a strict order on resource requests

### 3. Deadlock avoidance

- The system makes allocation decisions carefully
- It avoids entering an **unsafe state**
- It needs advance information about maximum future demand

#### Banker's Algorithm idea

Banker's Algorithm checks whether granting a request keeps the system in a **safe state**.

Main concepts:

- **Available**: currently free resources
- **Allocation**: resources already given to each process
- **Max**: maximum resources each process may request
- **Need**: `Max - Allocation`
- **Safe sequence**: an order in which all processes can finish
- **Safe state**: at least one safe sequence exists
- **Unsafe state**: no safe sequence is guaranteed

Avoidance does not mean the system is currently deadlocked. It means the system refuses allocations that could lead to danger later.

### 4. Deadlock detection

- The system allows deadlock to occur if it happens
- It then runs a detection algorithm to find deadlocked processes

### Recovery from deadlock

#### Process termination

- Abort all deadlocked processes, or
- Abort them one by one until the cycle breaks

#### Resource preemption

- Temporarily take resources from some processes
- Give them to others to break the deadlock

#### Rollback

- Return one or more processes to an earlier safe state and restart them

#### Victim selection

When choosing which process to stop or roll back, the system may consider:

- priority
- amount of work done
- number of resources held
- cost of restarting

#### Starvation risk

If the same process is repeatedly selected as the victim, it may starve.

## 8. Important Exam Formulas

| Term | Formula |
| ---- | ------- |
| CT | Finish time of process |
| TAT | `CT - AT` |
| WT | `TAT - BT` |
| RT | `First Start Time - AT` |
| Average WT | `Total WT / Number of Processes` |
| Average TAT | `Total TAT / Number of Processes` |

### Short forms

- **AT** = Arrival Time
- **BT** = Burst Time
- **CT** = Completion Time
- **TAT** = Turnaround Time
- **WT** = Waiting Time
- **RT** = Response Time

## 9. How to Solve Scheduling Problems

### Step-by-step method

1. Write the process table with AT, BT, and Priority if given.
2. Identify the scheduling algorithm.
3. Decide whether it is preemptive or non-preemptive.
4. Draw the Gantt chart carefully.
5. Find Completion Time for each process.
6. Calculate Turnaround Time using `CT - AT`.
7. Calculate Waiting Time using `TAT - BT`.
8. Calculate Response Time if required.
9. Calculate averages.
10. Check whether CPU idle time exists.

### Common mistakes

- Forgetting arrival time
- Confusing waiting time and turnaround time
- Wrongly handling preemption
- Ignoring CPU idle time
- Using the wrong priority order
- Forgetting to move a Round Robin process to the end of the queue

## 10. Quick Revision Tables

### OS Managers

| Manager | Responsibility |
| ------- | -------------- |
| Processor Manager | Decides CPU allocation and process execution order |
| Memory Manager | Allocates and tracks memory usage |
| Device Manager | Controls I/O devices and access |
| File Manager | Organizes files and directories |
| Network Manager | Manages communication and network resources |
| User Interface | Provides user interaction with the system |

### Process States

| State | Meaning |
| ----- | ------- |
| New | Process is being created |
| Ready | Waiting for CPU |
| Running | Currently executing |
| Waiting | Waiting for event or I/O |
| Terminated | Execution finished |

### Scheduling Algorithms

| Algorithm | Preemptive? | Main Idea | Advantage | Disadvantage |
| --------- | ----------- | --------- | --------- | ------------ |
| FCFS | No | Serve in arrival order | Simple | Convoy effect, high waiting time |
| SJF | Can be both | Run shortest job first | Low average waiting time | Burst time hard to predict, starvation |
| Priority | Can be both | Run highest-priority job first | Flexible control | Starvation possible |
| Round Robin | Yes | Give each process a time quantum | Good response time | Context-switch overhead |
| Multilevel Queue | Depends on queue policy | Separate queues by process type | Supports mixed workloads | Less flexible between queues |

### Synchronization Terms

| Term | Meaning |
| ---- | ------- |
| Race Condition | Result depends on execution timing |
| Critical Section | Code that accesses shared data |
| Mutual Exclusion | Only one process enters critical section at a time |
| Progress | A waiting eligible process should not be postponed forever when section is free |
| Bounded Waiting | There is a limit on waiting time before entry |
| Semaphore | Integer-based synchronization mechanism |
| Mutex | Lock for exclusive access |

### Deadlock Concepts

| Concept | Meaning |
| ------- | ------- |
| Deadlock | Processes wait forever for each other's resources |
| Safe State | System can still complete all processes in some order |
| Unsafe State | Future deadlock risk exists |
| RAG | Graph showing resource requests and allocations |
| Aging | Technique to reduce starvation |
| Preemption | Resource or CPU is taken from a process |

## 11. Final Exam-Focused Summary

- OS manages hardware and software resources.
- Processes are programs in execution.
- Threads are lightweight execution units inside processes.
- CPU scheduling decides which process gets CPU next.
- Synchronization prevents race conditions in concurrent processes.
- Deadlock happens when processes wait forever for resources.
- Scheduling calculations are important for exams.
- Deadlock conditions and synchronization requirements are must-know theory areas.

## 12. Practice Section

1. Explain the main components of an operating system.
2. Differentiate between a program and a process.
3. Draw and explain the process state diagram.
4. Explain the contents of a Process Control Block.
5. Compare process and thread.
6. Explain the benefits of multithreading.
7. Compare FCFS, SJF, Priority, and Round Robin scheduling.
8. Given AT and BT values, draw a Gantt chart and calculate CT, TAT, WT.
9. Explain race condition with an example.
10. Explain the critical section problem.
11. Explain mutual exclusion, progress, and bounded waiting.
12. Explain semaphore with wait and signal operations.
13. Explain the four necessary conditions for deadlock.
14. Explain resource allocation graph.
15. Explain deadlock prevention, avoidance, detection, and recovery.
