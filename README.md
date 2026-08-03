# Comprehensive 4-Year Computer Science Curriculum

This document provides a complete, 4-year Computer Science curriculum concentrated
into a single file. It is designed to be given to anyone joining our company,
allowing absolute beginners to learn incrementally. All concepts are broken down
to their absolute foundation using a first-principles approach.

## Year 1: Foundations of Computing

### Year 1, Semester 1: Hardware and Architecture

#### Course 1.1.1: Physics of Computing

##### First Principles Foundation: Physics of Computing

Everything starts with electricity. We explore how voltage and current create
signals. From basic electronic components like transistors, we build logic
gates (AND, OR, NOT). This is the foundation of all computation.

##### Core Concepts & Learning Progression: Physics of Computing

Students will learn how a transistor fundamentally works as a switch, building
intuitive knowledge before constructing basic logic gates and seeing how they
process binary signals.

#### Course 1.1.2: Computer Architecture Basics

##### First Principles Foundation: Computer Architecture Basics

Using logic gates, we build arithmetic logic units (ALUs) and memory units. We
explore how memory works at the physical level and how the CPU reads and
executes instructions.

##### Core Concepts & Learning Progression: Computer Architecture Basics

We progress from basic logic gates to creating combinational and sequential
logic circuits. Students will intuitively build an ALU and a simple CPU
architecture from scratch.

#### Course 1.1.3: Human-Computer Interfaces

##### First Principles Foundation: Human-Computer Interfaces

How do monitors work? We cover the physics of light, pixels, and how electrical
signals are converted into visual output. We also explore input devices like
keyboards and mice from a first-principles perspective.

##### Core Concepts & Learning Progression: Human-Computer Interfaces

Starting with the physics of light and basic sensors, students trace how a key
press or a mouse movement is converted into electrical signals, and how those
signals are ultimately displayed on a screen.

### Year 1, Semester 2: Introduction to Software

#### Course 1.2.1: Machine Code and Assembly

##### First Principles Foundation: Machine Code and Assembly

We transition from hardware to software. How do binary signals become commands?
We learn machine code and assembly language, understanding how software
controls hardware directly.

##### Core Concepts & Learning Progression: Machine Code and Assembly

Students start by writing raw binary instructions for the CPU they designed in
the previous course. They will gradually introduce assembly mnemonics to see
how abstractions are born.

#### Course 1.2.2: Fundamentals of Programming

##### First Principles Foundation: Fundamentals of Programming

Introduction to higher-level programming using a simple language. We cover
variables, loops, and control structures, understanding how they compile down
to assembly instructions.

##### Core Concepts & Learning Progression: Fundamentals of Programming

Moving up the stack, students learn fundamental programming constructs
(variables, loops, conditions) and immediately see how compilers translate them
back into the assembly code they already understand.

#### Course 1.2.3: Basic Operating System Concepts

##### First Principles Foundation: Basic Operating System Concepts

What is an operating system? We learn how a basic kernel manages hardware
resources, handles interrupts, and allows multiple programs to run seemingly at
the same time.

##### Core Concepts & Learning Progression: Basic Operating System Concepts

Students build a basic bootloader and a simple kernel, learning how to handle
hardware interrupts and implement basic context switching from first
principles.

## Year 2: Core Computer Science

### Year 2, Semester 1: Data and Algorithms

#### Course 2.1.1: Data Structures

##### First Principles Foundation: Data Structures

How do we store data efficiently in memory? We cover arrays, linked lists,
stacks, and queues. We analyze how memory is allocated and managed for each
structure.

##### Core Concepts & Learning Progression: Data Structures

Students implement fundamental data structures from scratch in a low-level
language, observing how they physically map to memory addresses and how
pointers operate.

#### Course 2.1.2: Algorithm Design

##### First Principles Foundation: Algorithm Design

How do we solve problems step-by-step? We learn sorting and searching
algorithms, and how to analyze their efficiency in terms of time and space
complexity.

##### Core Concepts & Learning Progression: Algorithm Design

Students analyze the exact number of CPU instructions required by various
algorithms, building an intuitive understanding of Big O notation based on
actual hardware execution.

#### Course 2.1.3: Advanced Memory Management

##### First Principles Foundation: Advanced Memory Management

We dive deeper into how memory works. We explore virtual memory, paging, and
how the operating system creates the illusion of infinite memory for processes.

##### Core Concepts & Learning Progression: Advanced Memory Management

Students implement a simple memory manager, learning how page tables translate
virtual addresses to physical ones, and why segmentation faults occur.

### Year 2, Semester 2: Systems and Networks

#### Course 2.2.1: Advanced Operating Systems

##### First Principles Foundation: Advanced Operating Systems

How does a modern OS work? We explore processes, threads, concurrency, and file
systems. We learn how the OS isolates processes to ensure stability and
security.

##### Core Concepts & Learning Progression: Advanced Operating Systems

Students expand their simple kernel to support multi-threading and a basic file
system, dealing firsthand with race conditions and synchronization primitives
like mutexes.

#### Course 2.2.2: Computer Networks from Scratch

##### First Principles Foundation: Computer Networks from Scratch

How do computers talk to each other? We start from physical wires and radio
waves, moving up to packets, IP addresses, and the TCP/IP stack.

##### Core Concepts & Learning Progression: Computer Networks from Scratch

Starting with transmitting bits over a physical wire, students build simple
network protocols layer by layer, eventually implementing a basic TCP
connection.

#### Course 2.2.3: Database Fundamentals

##### First Principles Foundation: Database Fundamentals

How is data stored persistently? We explore how file systems are used to build
relational databases, covering transactions, indexing, and SQL.

##### Core Concepts & Learning Progression: Database Fundamentals

Students build a simple database engine on top of a file system, implementing
basic B-trees for indexing and understanding how atomicity is achieved.

## Year 3: Advanced Topics and Engineering

### Year 3, Semester 1: Software Engineering

#### Course 3.1.1: Object-Oriented Design

##### First Principles Foundation: Object-Oriented Design

How do we build large software systems? We learn principles of object-oriented
programming, design patterns, and how to structure code for maintainability.

##### Core Concepts & Learning Progression: Object-Oriented Design

Students refactor procedural code into object-oriented structures, learning how
memory is laid out for objects and how virtual method tables work under the
hood.

#### Course 3.1.2: Web Technologies

##### First Principles Foundation: Web Technologies

How does the web work? We explore HTTP, web browsers, HTML, CSS, and
JavaScript. We understand how the browser renders a page from a first-
principles perspective.

##### Core Concepts & Learning Progression: Web Technologies

Students write a rudimentary web server and a minimal web browser, learning how
HTTP text parsing works and how DOM trees are constructed and rendered.

#### Course 3.1.3: Distributed Systems

##### First Principles Foundation: Distributed Systems

What happens when a single computer is not enough? We learn about consensus,
replication, and how to build systems that span multiple machines.

##### Core Concepts & Learning Progression: Distributed Systems

Students build a simple distributed key-value store, encountering and solving
problems like network partitions, clock synchronization, and leader election.

### Year 3, Semester 2: Artificial Intelligence and Security

#### Course 3.2.1: Foundations of Artificial Intelligence

##### First Principles Foundation: Foundations of Artificial Intelligence

How can computers learn? We start with basic linear algebra and calculus to
understand neural networks and machine learning algorithms.

##### Core Concepts & Learning Progression: Foundations of Artificial Intelligence

Students build a simple neural network from scratch without libraries,
implementing backpropagation and seeing how matrices of weights are updated.

#### Course 3.2.2: Cryptography and Security

##### First Principles Foundation: Cryptography and Security

How do we keep data secure? We explore mathematical encryption, hashing, and
how protocols like HTTPS protect communication.

##### Core Concepts & Learning Progression: Cryptography and Security

Students implement basic encryption algorithms like RSA and AES from
mathematical first principles, and demonstrate how buffer overflows can break
system security.

#### Course 3.2.3: Cloud Computing

##### First Principles Foundation: Cloud Computing

How do modern applications scale? We explore virtualization, containers, and
how massive data centers are managed and orchestrated.

##### Core Concepts & Learning Progression: Cloud Computing

Students build a minimal hypervisor and a basic containerization tool using
Linux cgroups and namespaces, understanding how isolation is achieved at the OS
level.

## Year 4: Specialization and Application

### Year 4, Semester 1: Cutting-Edge Technologies

#### Course 4.1.1: Advanced Machine Learning

##### First Principles Foundation: Advanced Machine Learning

We dive deep into deep learning, natural language processing, and computer
vision. We understand the mathematics behind modern AI models.

##### Core Concepts & Learning Progression: Advanced Machine Learning

Students construct advanced architectures like Transformers and CNNs from
scratch, tracing the flow of tensors and understanding the calculus of
optimization in deep networks.

#### Course 4.1.2: Quantum Computing

##### First Principles Foundation: Quantum Computing

What is the future of computing? We explore qubits, quantum gates, and how
quantum mechanics can solve problems impossible for classical computers.

##### Core Concepts & Learning Progression: Quantum Computing

Students simulate quantum gates and basic quantum algorithms like Shor's
algorithm on classical hardware, building intuition for superposition and
entanglement.

#### Course 4.1.3: Edge Computing and IoT

##### First Principles Foundation: Edge Computing and IoT

How does software run on billions of small devices? We learn about
microcontrollers, real-time operating systems, and the Internet of Things.

##### Core Concepts & Learning Progression: Edge Computing and IoT

Students program bare-metal microcontrollers, dealing with extreme memory
constraints and real-time deadlines, connecting them to cloud services
securely.

### Year 4, Semester 2: Capstone and Real-World Impact

#### Course 4.2.1: Large-Scale System Design

##### First Principles Foundation: Large-Scale System Design

How do companies like Google and Meta design systems? We combine everything
learned to architect highly available, scalable, and resilient platforms.

##### Core Concepts & Learning Progression: Large-Scale System Design

Students architect and simulate a global-scale application, calculating precise
hardware requirements, network bandwidth, and storage limits based on first-
principles physics and engineering.

#### Course 4.2.2: Ethics in Computer Science

##### First Principles Foundation: Ethics in Computer Science

What is the impact of our work? We discuss privacy, algorithmic bias, and the
responsibilities of software engineers in society.

##### Core Concepts & Learning Progression: Ethics in Computer Science

Students analyze real-world case studies of software failures and biases,
tracing them back to the underlying technical decisions and first-principles
assumptions that caused them.

#### Course 4.2.3: Final Capstone Project

##### First Principles Foundation: Final Capstone Project

A massive, end-to-end project where students build a complex system from
scratch, applying all first-principles knowledge acquired over the four years.

##### Core Concepts & Learning Progression: Final Capstone Project

Students design, implement, and deploy a full-stack distributed system,
demonstrating deep understanding from the transistor level all the way to
global network orchestration.
