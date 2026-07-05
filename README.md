# First-Principles Computer Science Curriculum

This document outlines a comprehensive, 4-year Computer Science curriculum.
It is designed with a "first-principles" approach, meaning we start from the
absolute foundational components of hardware and mathematics, and build
upwards to complex software systems. Every concept is broken down to its core
to
build intuitive understanding.

## Year 1: Foundations of Computing

### Year 1: Semester 1

#### Course: Introduction to Computing Systems (First Principles)

This course deconstructs a computer down to the physics of transistors and
electricity. We explore how voltage becomes binary logic (0s and 1s), how
logic gates are formed, and how a basic processor interprets instructions.
We also learn how a monitor displays pixels, starting from the emission of
light. The goal is to demystify the hardware and prove it is not magic,
but a series of simple, understandable physical processes.

#### Course: Programming Fundamentals

Introduction to programming from a low-level perspective. We start by seeing
how basic instructions manipulate memory directly. We learn about variables,
loops, and conditions, always tying them back to what the processor is actually
doing under the hood.

#### Course: Mathematics for Computer Science I

Foundations of discrete mathematics. Logic, proofs, sets, and functions. This
forms the abstract reasoning required to build correct software and hardware
systems.

### Year 1: Semester 2

#### Course: Data Structures from Scratch

Understanding how data is organized in physical memory. We build arrays, linked
lists, stacks, and queues. We examine how memory allocation works, what
pointers
are, and how to structure memory to solve problems efficiently.

#### Course: Computer Architecture

Building upon the first semester, we explore how the CPU, RAM, and storage
communicate over buses. We learn about caching, instruction pipelines, and
the memory hierarchy. This gives a deep intuition for why some code runs
faster than other code.

#### Course: Mathematics for Computer Science II

Probability and linear algebra. These mathematical tools are essential for
understanding later topics like machine learning, computer graphics, and
cryptography.

## Year 2: Systems and Abstractions

### Year 2: Semester 1

#### Course: Algorithms and Complexity

Moving beyond how to store data, we learn how to process it. We study sorting,
searching, and graph algorithms. We learn to mathematically prove the
efficiency
of our algorithms, building an intuition for computational limits.

#### Course: Operating Systems (First Principles)

How does a computer run multiple programs at once? We start from a single-task
system and build the concepts of processes, threads, context switching, and
virtual memory. We learn how the OS acts as a manager for the hardware we
studied in Year 1.

#### Course: Introduction to Software Engineering

How to build larger programs reliably. We cover version control, testing,
and basic design patterns. We focus on writing code that is readable and
maintainable by others.

### Year 2: Semester 2

#### Course: Database Systems

How do we store massive amounts of data reliably? We start from flat files and
build up to relational databases, B-trees, indexing, and transactions. We study
how databases guarantee data integrity even if the power fails.

#### Course: Computer Networks (First Principles)

How do two computers talk? We start with a physical wire and electrical
signals, building up to packets, routing, TCP/IP, and the web. We deconstruct
the internet to understand how information travels globally.

#### Course: Object-Oriented Design

Advanced abstraction techniques for managing complex software state. We study
encapsulation, inheritance, and polymorphism, keeping in mind the memory
trade-offs of these abstractions.

## Year 3: Advanced Concepts and Theory

### Year 3: Semester 1

#### Course: Artificial Intelligence

An introduction to search spaces, heuristics, and decision making. We study
how algorithms can simulate problem-solving behavior.

#### Course: Computer Graphics

First principles of visual display. We start from how the eye perceives light,
to how a monitor emits it, to the mathematics of rendering 3D shapes onto a 2D
pixel array using linear algebra.

#### Course: Theory of Computation

What is fundamentally computable? We study finite state machines, Turing
machines, and the P vs NP problem. This sets the theoretical boundaries of
computer science.

### Year 3: Semester 2

#### Course: Machine Learning

How can software learn from data? We break down neural networks to basic
calculus and matrix multiplication. We build an intuitive understanding of
gradient descent and backpropagation.

#### Course: Compilers

How does human-readable code become machine logic? We build a simple compiler
from scratch, learning about lexical analysis, parsing, and code generation.

#### Course: Web and Application Development

Building modern interfaces. We focus on the principles of client-server
architecture, state management in UI, and the underlying protocols that make
the web work.

## Year 4: Specialized and Applied Topics

### Year 4: Semester 1

#### Course: Distributed Systems

What happens when a database cannot fit on one machine? We study consensus
algorithms, network partitions, and data replication. We learn how to build
systems that survive hardware failures.

#### Course: Human-Computer Interaction

First principles of human interfaces. We study human psychology, cognitive
load,
and input device physics (keyboards, mice, touch screens). How do we design
systems that naturally map to human thought processes?

#### Course: Cryptography and Security

How do we keep data safe? We study the mathematics of encryption, hashing,
and digital signatures. We look at common vulnerabilities and how systems are
compromised.

### Year 4: Semester 2

#### Course: Advanced System Design

Bringing everything together. We design large-scale systems (like social
networks or video streaming platforms), balancing trade-offs between latency,
throughput, consistency, and cost.

#### Course: Emerging Technologies

A look at the frontier of computing: quantum computing, brain-computer
interfaces, and advanced robotics.

#### Course: Capstone Project

A final, large-scale engineering project where students build a complex system
from scratch, applying all the first-principles knowledge they have gained.
