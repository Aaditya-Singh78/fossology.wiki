# Introduction: Go's Scheduler

The Go Scheduler, offers efficient concurrency management through lightweight Go-routines. Go-routines are user-space threads, which are lighter, faster to create, and more memory-efficient than traditional OS threads. The Go Scheduler operates by distributing Go-routines across kernel threads, using multiplexing to manage concurrent tasks seamlessly.

+ **Go-routine Stack**: Each Go-routine starts with a small stack size (~2KiB), which grows as needed, in contrast to OS threads that typically start with 
  a larger stack (~8KiB).
+ **User-space Management**: Go-routines are managed in user space by the Go runtime, which optimizes task switching and resource usage.
+ **OS Integration**: The Go runtime coordinates with the OS scheduler, placing Go-routines onto kernel threads, leveraging OS-level concurrency control.

![image](https://github.com/user-attachments/assets/629f0315-0f52-4297-b9f2-e35610238c41)

## How the Go Scheduler Operates ? 

The Go Scheduler works by dynamically redistributing Go-routines to optimize system performance and balance loads.

![image](https://github.com/user-attachments/assets/0377d2dd-c2a9-47f1-92bc-60dd018e739c)

+ **Main Thread Control**: The main thread initiates Go-routines and manages resource allocation. This central control ensures that all Go-routines are 
  processed according to priority and availability.
+ **Efficient Context Switching**: Go’s scheduler switches between Go-routines as necessary, maintaining efficient task distribution across threads.
+ **Channel-Based Scheduling**: The scheduler uses channels to streamline Go-routine communication, enabling it to create and manage Go-routines based on 
  real-time demands.

### Multiplexing Go-routines onto Kernel Threads

Go’s scheduler uses a multiplexing strategy to distribute Go-routines across kernel threads, improving resource management without overwhelming the system.

+ **Run Queue (Runq)**: Go-routines waiting for execution are stored in the run queue, from which they are allocated to threads based on availability.
+ **Thread Parking and Reuse**: Threads are parked when idle, conserving CPU resources. Threads are then reactivated as new Go-routines are ready, 
  reducing overhead from creating and destroying threads.
+ **Flexible Scheduling**: Instead of mapping one Go-routine per thread, Go reuses threads to handle multiple Go-routines, allowing efficient scaling 
  with minimal resource consumption.

![image](https://github.com/user-attachments/assets/949de93c-4704-4dbc-86e7-36c568033f1a)
![image](https://github.com/user-attachments/assets/a4d99536-2ca5-40d7-87ad-f137053cdccf)

### Concurrency and Limitations in the Go Scheduler

While Go’s scheduler provides robust concurrency and parallelism, certain limitations affect its performance.

+ **Contention in Run Queue**: When multiple threads access the same run queue, contention can slow down the system.
+ **Serialized Scheduling**: Long-running Go-routines may lead to serialized scheduling, causing contention and inefficiency in processing.
+ **Handoff Mechanism and Preemption**: To prevent blockages, Go uses a handoff mechanism to transfer a Go-routine from one thread to another, with a 
  preemption feature via Sysmon that monitors and interrupts long-running tasks to maintain performance balance.

## Architectural Shift: **[MLFQ](https://en.wikipedia.org/wiki/Multilevel_feedback_queue)**

![output (16)](https://github.com/user-attachments/assets/5c95963f-c24b-4d4c-8c6c-51e612249b4d)

| **Parameters**                       | **Linear Priority Queue (Old)**                       | **Multi-Level Feedback Queue (New)**                   | **How MLFQ Solves Go Scheduler's Limitations**           |
|----------------------------------|------------------------------------------------------|-------------------------------------------------------|----------------------------------------------|
| **Scheduling Model**             | Sequential, fixed priority                           | Dynamic, adjusts based on task behavior               | MLFQ’s adaptability addresses Go’s rigid scheduling by allowing tasks to move between priority levels based on runtime behavior. |
| **Task Flexibility**             | Limited, all tasks treated uniformly                | High, differentiates between tasks based on priority and need | Enables better handling of diverse agent needs by prioritizing tasks dynamically, reducing Go’s limitation of uniform task treatment. |
| **Handling Long-Running Tasks**  | Tasks with high priority can monopolize resources    | Separates CPU-intensive tasks into lower-priority queues to prevent monopolization | Mitigates Go’s limitation on long-running task handling by deprioritizing such tasks, freeing resources for other tasks. |
| **Dependency Handling**          | Minimal support for dependencies                     | Uses separate queues for dependent and independent tasks | Reduces contention and improves coordination by dedicating queues for tasks with dependencies, addressing Go’s lack of built-in dependency handling. |
| **Agent-Specific Adaptability**   | No support, all tasks are handled the same          | Tailored handling for different agent requirements     | Customizes scheduling based on agent needs, allowing the system to adapt to both dependent and independent agents. |
| **Contention Management**        | High contention with multiple threads accessing same queue | Reduces contention with multiple queues and dynamic allocation | Minimizes Go’s Runq contention by spreading tasks across multiple queues, lowering the likelihood of resource conflicts. |
| **Scalability and Efficiency**    | Limited scalability, fixed priority creates bottlenecks | Scalable with adaptive prioritization and multiple feedback levels | MLFQ’s adaptive prioritization and multi-level queues offer greater scalability, making the system more efficient for complex, high-volume tasks. |
