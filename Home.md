# Welcome to the Fossology: Overhaul Scheduler Wiki!

## About:
Fossology is an open-source license compliance software designed to help organizations automate the detection and management of open-source licenses in their software projects. With its robust scanning and reporting capabilities, Fossology has evolved into a key tool for open-source compliance.

This Wiki serves as documentation for the **Google Summer of Code (GSoC) project**, which aimed to overhaul the Fossology scheduler design. The scheduler, an integral component of *Fossology's architecture*, required significant improvements to address various issues related to performance, concurrency, and maintainability.

## Aim:
The goal of this project was to either improve the existing scheduler or replace it with a more modern, off-the-shelf (OTS) solution, while ensuring that Fossology continues to support the extensive license compliance tasks it is known for.

## Why Was This Required?

The current scheduler design had several critical limitations:

+ **Legacy Code in C**: The scheduler is written in C, a language that lacks native exception handling, which makes diagnosing failures difficult and the codebase harder to maintain.

+ **Linear Queue Issues**: The existing scheduler uses a linear queue that often leads to unnecessary job blocking. For example, if a single agent has a processing limit, it affects the entire queue, delaying unrelated tasks.

+ **Mutual Exclusivity Problems**: The current design does not handle agent mutual exclusivity effectively. Jobs that should not block other agents end up creating bottlenecks, leading to inefficiencies and delays in task execution.

## Proposed Solution:

To solve these issues, the project explored two potential solutions:

+ **Redesigning the Existing Scheduler**: Proposing an alternative queue system where tasks are categorized into buckets, each maintaining its own priority queue. This would allow for more efficient round-robin scheduling and ensure that mutual exclusivity is respected at the job level, without affecting unrelated tasks.

+ **Exploring Off-the-Shelf (OTS) Solutions**: Considering modern scheduling libraries that could replace the existing scheduler with a more efficient and maintainable solution, thus addressing long-standing performance and scalability issues.

### Table of Contents:
1. [Introduction](https://github.com/Aaditya-Singh78/fossology/wiki/_new#)
2. [Current Scenario of Fossology's Scheduler](https://github.com/Aaditya-Singh78/fossology/wiki/_new#)
3. [Proposed Solution: Redesigning the Queue](https://github.com/Aaditya-Singh78/fossology/wiki/_new#)
4. [Off-the-Shelf Solutions Considered](https://github.com/Aaditya-Singh78/fossology/wiki/_new#)
5. [Limitations](https://github.com/Aaditya-Singh78/fossology/wiki/_new#)
6. [Potential Improvements](https://github.com/Aaditya-Singh78/fossology/wiki/_new#)

### Key Takeaways:
1. Removing maintainability issues with legacy code.
2. Improving performance bottlenecks.
3. Handling mutual exclusivity more effectively.
