# Fossology's Scheduler: In-depth Look at **Daemon**

This page will provide a deep dive into Architecture of Fossology's scheduler *(i.e. known as Daemon)*, focusing on the version prior to the scheduler overhaul. The architecture consists of various components that work together to perform license compliance tasks.

## Architecture

### Production: Docker

<p align="center">
  <img src="https://github.com/user-attachments/assets/60fb82bf-0eb9-4492-876e-f435e5df0867" alt="Production Docker">
</p>

The architecture in Fossology is composed of three core services that interact with each other to handle tasks. These services include:

+ **Web Application**: The web service is the primary interface for users, allowing them to submit jobs, monitor their progress, and manage tasks. The web application is hosted on *Port 8081/80*, which manages the incoming web traffic and API requests.
Database (DB):

+ The **database** plays a central role in the Fossology architecture by storing job data, including details about each submission and its corresponding metadata. The web application produces this data, and the database stores it for further processing.

+ **Scheduler**:

The scheduler is responsible for pulling job data from the database and delegating tasks to the various agents that process the data. It acts as the orchestrator of task execution. This architecture, while functional, had some key limitations, particularly in terms of performance bottlenecks caused by the scheduler's linear queue system. These components—web, database, and scheduler—are all critical to the system's operation.

### Development: Application

<p align="center">
  <img src="https://github.com/user-attachments/assets/5b3e63fb-fcaa-47b4-820c-ab55340ef055" alt="Development Application">
</p>

The Fossology application processes tasks through two primary interfaces:

+ **Web Application**: This interface allows users to interact with the system via a web browser. Users can submit jobs, view reports, and track progress.

+ **CLI Application**: For more automated workflows, Fossology provides a command-line interface (CLI). This allows for bulk submission of jobs and more scripted interaction with the system.

Once a job is submitted (via web or CLI), it is stored in the Database, which acts as a centralized storage system. The Scheduler then retrieves these jobs and assigns them to a Cluster of Agents. These agents are responsible for performing the tasks such as scanning, analysis, and license compliance checks.

The agents operate concurrently, allowing multiple tasks to be processed simultaneously. However, the old architecture had limitations in efficiently managing task prioritization and resource allocation.

### Development: Scheduler(i.e. Daemon)

The scheduler used a Linear Priority Queue for task management. This system followed a simple queueing process where tasks were processed in the order they were received. While this design was straightforward, it had several drawbacks:

+ **Job Blocking**: If one job required exclusive access to a resource or agent, it could block all subsequent jobs in the queue, regardless of whether those jobs were dependent on the same resource.

**Limited Scalability**: The linear nature of the queue made it difficult to handle large volumes of jobs efficiently, especially as Fossology grew and processed more tasks simultaneously.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4ba44f78-036a-49de-8353-d96ee84a7abb" alt="Scheduler Linear Queue">
</p>

The Linear Priority Queue was at the heart of the old scheduler system. Here's how it worked:

+ **Client/User Submissions**: Users would submit tasks via the web or CLI. These tasks were placed in the linear queue, awaiting execution by the scheduler.

+ **Scheduler**: The scheduler retrieved jobs from the queue and assigned them to the Main Thread. The main thread was responsible for job creation, data allocation, and event management.

+ **Communication Thread**: The communication thread managed the spawning of individual threads for each agent. Each agent processed a specific task, but because of the linear queue, even tasks that could be executed concurrently were sometimes blocked by other tasks in the queue.

+ **Agents**: Each agent operated in its own thread, handling tasks such as license scanning, analysis, and reporting. The agents would communicate with the scheduler to ensure tasks were executed in the correct order.