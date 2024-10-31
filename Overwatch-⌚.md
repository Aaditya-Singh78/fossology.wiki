# Introduction

The Overwatch architecture is designed for optimized task scheduling, balancing, and real-time monitoring within a high-demand system. With categorization based on dependencies and instance types, the architecture efficiently handles both independent and interdependent tasks by employing a dual-queue system combined with powerful monitoring tools. This solution maximizes task throughput while maintaining system stability.

![image](https://github.com/user-attachments/assets/48353520-9297-4931-893f-76c6722df785)

## Elements
+ **Database**: The central storage for all task data, configurations, and system metrics. The database directly interfaces with the Load Balancer to provide the information necessary for distributing tasks efficiently.

+ **Load Balancer**, plays a pivotal role by:
    + *Distributing Tasks*: Ensures tasks are evenly distributed across available resources.
    + *Rate Limiting*: Controls the flow of tasks into the queues to prevent overloads.

+ **Task Queues**:

The architecture employs two main queues to categorize tasks based on their requirements:
  + *Dependent Queue*: Manages tasks with interdependencies, ensuring that they execute in sequence or in accordance with their dependencies.
  + *Independent Queue*: Handles standalone tasks that can be executed in parallel without waiting on other processes.
Both queues are managed using semaphores and wait groups for task synchronization and resource management.

## Synchronization Mechanisms

+ **Semaphores**: Control access to resources, preventing tasks from competing for the same resources.
+ **Wait Groups**: Facilitate synchronization within the Independent and Dependent Queues, ensuring dependencies are honored before task execution.
+ **Task Executors (G1, G2, G3, G4)**: Executors (G1 to G4) are responsible for running tasks assigned from the Independent and Dependent Queues. Task allocation to executors is managed based on CPU availability and task requirements, with executors utilizing system resources efficiently.

## Monitoring System

The Monitoring System is responsible for tracking key metrics, specifically CPU Usage and Memory Usage. It ensures that tasks are allocated efficiently based on real-time system load, preventing resource contention and bottlenecks.

+ **CPU Usage**: Continuously tracks the processor load, allowing the system to balance tasks effectively.
+ **Memory Usage**: Tracks memory allocation and usage, avoiding situations where memory constraints could slow down or halt processing.

The **PID Controller** operates as a feedback loop that adjusts the load on the system based on historical and real-time data:

- **Proportional (P)**: Reacts to the current error by adjusting task allocation proportionally to CPU and memory usage.
- **Integral (I)**: Compensates for accumulated past errors, making adjustments to account for sustained overloads or underutilization.
- **Derivative (D)**: Anticipates future errors based on the rate of change in system load, allowing the system to react preemptively.

The **Exponential Decay Growth** component fine-tunes the PID Controller's response, scaling the adjustments down over time for stability. This prevents rapid oscillations in task allocation when load fluctuates.

+ Initial Value: This represents the initial load or resource level at the start of the decay process. In a scheduling context, this could be the initial task allocation load.

+ Decay Constant: Determines the rate at which past data’s influence diminishes. A higher decay constant means a faster reduction in the impact of older data, enabling the system to prioritize recent conditions more heavily.

Mathematically, the PID controller can be represented as:

![image](https://github.com/user-attachments/assets/2de2790f-35df-4a1a-838b-3e454ea3bf89)

![image](https://github.com/user-attachments/assets/bf9d754d-e009-4265-9def-c5cf1d9b90e1)

### Role in System Stabilization
The Exponential Decay Growth model works in tandem with the PID Controller to enhance stability:

+ *Smooth Adjustment*: By gradually decreasing the weight of past conditions, the system avoids overreacting to previous high or low loads, creating a smoother adjustment curve.

+ *Prevention of Oscillations*: As load fluctuates, the exponential decay prevents sharp increases or decreases in task allocation, avoiding rapid oscillations that could destabilize resource distribution.

+ *Adaptation to Real-Time Conditions*: With less emphasis on past data, the system can focus more on current and recent loads, allowing it to respond dynamically to real-time changes in CPU and memory usage.

![image](https://github.com/user-attachments/assets/dae6855c-113b-486f-b7f0-27601c87d138)

# Implementation Details: 

![image](https://github.com/user-attachments/assets/74dedbc5-0793-4827-b6a4-d8da8b78d714)
![image](https://github.com/user-attachments/assets/5b4296cd-c659-4162-ab38-a7bdaccc87a8)
![image](https://github.com/user-attachments/assets/69ce096b-c77a-42ed-9ecf-b0a09ff6dd2b)
![image](https://github.com/user-attachments/assets/4d12bdcf-0d07-41b3-b382-4f654408b617)
![image](https://github.com/user-attachments/assets/170f50fc-28a9-45a0-9b17-1d738798f428)
![image](https://github.com/user-attachments/assets/1bc29a20-8655-4442-a0d9-41e2bc1a5e8d)



