# Comprehensive 4-Year Computer Science Curriculum

This document provides a complete, 4-year Computer Science curriculum concentrated
into a single file. It is designed to be given to anyone joining our company,
allowing absolute beginners to learn incrementally. All concepts are broken down
to their absolute foundation using a first-principles approach.

## Year 1: Foundations of Computing

### Year 1, Semester 1: Hardware and Architecture

#### Course 1.1.1: Physics of Computing

Everything starts with electricity. We explore how voltage and current create
signals. From basic electronic components like transistors, we build logic gates
(AND, OR, NOT). This is the foundation of all computation.

**First Principles Foundation (1.1.1):**
At the lowest level, the universe is governed by the laws of physics. Computing
exploits these laws, specifically electromagnetism, to represent and manipulate
information. We begin by understanding atoms, electrons, and how their movement
creates electrical current. By manipulating this current through semiconductors,
we can create switches (transistors). This reduces complex physics into a binary
abstraction: 'on' or 'off'.

**Core Concepts & Learning Progression (1.1.1):**

1. Electricity and Magnetism: Understanding voltage, current, and resistance.
2. Semiconductors: How silicon can be doped to control electron flow.
3. Transistors: Building the fundamental switch of modern computing.
4. Logic Gates: Combining transistors to perform boolean operations (AND, OR,
   NOT, XOR).

#### Course 1.1.2: Computer Architecture Basics

Using logic gates, we build arithmetic logic units (ALUs) and memory units. We
explore how memory works at the physical level and how the CPU reads and
executes instructions.

**First Principles Foundation (1.1.2):**
If logic gates are atoms of computation, architecture is the molecular
structure. A computer is essentially a massive combination of logic gates
orchestrated by a clock. We can use these gates to not only compute math
(through an ALU) but also remember state (using flip-flops). By feeding
instructions from memory into the CPU, we create a generalized machine capable
of running any computable program.

**Core Concepts & Learning Progression (1.1.2):**

1. Combinational Logic: Adders, multiplexers, and decoders.
2. Sequential Logic: Flip-flops, registers, and clock cycles.
3. The ALU: Building a calculator from logic gates.
4. The CPU and Memory: The von Neumann architecture, the instruction cycle
   (fetch, decode, execute).

#### Course 1.1.3: Human-Computer Interfaces

How do monitors work? We cover the physics of light, pixels, and how electrical
signals are converted into visual output. We also explore input devices like
keyboards and mice from a first-principles perspective.

**First Principles Foundation (1.1.3):**
For a machine to be useful to humans, it must translate its internal electrical
states into human-perceivable phenomena. We start with the physics of light and
vision. The screen you are looking at is an array of tiny light emitters
(pixels) controlled by a grid of transistors. Input devices work in reverse,
translating human physical actions (pressing a key, moving a mouse) into
electrical signals the computer can process.

**Core Concepts & Learning Progression (1.1.3):**

1. Physics of Light and Color: How the human eye perceives RGB.
2. Display Technologies: From CRTs to LCDs and OLEDs, how electrical signals
   become light.
3. Input Devices: How switch matrices in keyboards and optical sensors in mice
   generate digital data.
4. Interrupts: How the CPU handles external input.

### Year 1, Semester 2: Introduction to Software

#### Course 1.2.1: Machine Code and Assembly

We transition from hardware to software. How do binary signals become commands?
We learn machine code and assembly language, understanding how software controls
hardware directly.

**First Principles Foundation (1.2.1):**
Hardware alone is static. Software provides the sequence of operations. At the
lowest level, software is just binary patterns (machine code) that the CPU is
physically hardwired to interpret as specific actions (e.g., 'add these two
registers'). Assembly language is the human-readable translation of these binary
patterns. Understanding assembly removes the magic of programming, revealing
exactly how a computer operates.

**Core Concepts & Learning Progression (1.2.1):**

1. Instruction Set Architectures (ISA): The interface between hardware and
   software.
2. Machine Code: The binary language of the CPU.
3. Assembly Language: Mnemonics, registers, and memory addressing modes.
4. Control Flow: Jumps, branches, and how loops work at the silicon level.

#### Course 1.2.2: Fundamentals of Programming

Introduction to higher-level programming using a simple language. We cover
variables, loops, and control structures, understanding how they compile down to
assembly instructions.

**First Principles Foundation (1.2.2):**
Writing assembly is tedious and error-prone. Higher-level languages introduce
abstractions (variables, loops, functions) that are closer to human logic.
However, these abstractions are not magic; they are systematically translated
(compiled or interpreted) back into the assembly and machine code we just
learned. By understanding this translation, we master how to structure logic
efficiently.

**Core Concepts & Learning Progression (1.2.2):**

1. Variables and Data Types: How abstract concepts map to memory addresses and
   binary formats.
2. Control Structures: If/else and loops, translating to conditional jumps.
3. Functions and the Stack: How programs isolate state and handle scope.
4. Compilation: The journey from source code to executable binary.

#### Course 1.2.3: Basic Operating System Concepts

What is an operating system? We learn how a basic kernel manages hardware
resources, handles interrupts, and allows multiple programs to run seemingly at
the same time.

**First Principles Foundation (1.2.3):**
If you want to run two programs, you need a manager. The operating system (OS)
is simply a special program running on the hardware that manages all other
programs. It creates abstractions: a 'process' is an illusion of a dedicated
CPU, and a 'file' is an illusion of organized storage on a disk. The OS relies
on hardware features like interrupts and protected memory to enforce control.

**Core Concepts & Learning Progression (1.2.3):**

1. The Kernel: The core of the OS and the concept of privileged execution.
2. Process Management: How the OS switches between programs (context switching).
3. Memory Management basics: Keeping programs from overwriting each other.
4. I/O Management: How the OS abstracts complex hardware into standard
   interfaces.

## Year 2: Core Computer Science

### Year 2, Semester 1: Data and Algorithms

#### Course 2.1.1: Data Structures

How do we store data efficiently in memory? We cover arrays, linked lists,
stacks, and queues. We analyze how memory is allocated and managed for each
structure.

**First Principles Foundation (2.1.1):**
Information must be organized. Memory is a flat, linear sequence of bytes. Data
structures are conceptual ways to impose organization on this flat memory. An
array is just contiguous bytes. A linked list uses pointers (memory addresses)
to jump around. Choosing the right structure depends fundamentally on whether
you optimize for reading, writing, or searching.

**Core Concepts & Learning Progression (2.1.1):**

1. Arrays and Strings: Contiguous memory allocation and pointer arithmetic.
2. Linked Lists: Dynamic memory allocation and node traversal.
3. Stacks and Queues: LIFO and FIFO abstractions.
4. Trees and Graphs: Hierarchical and relational data representations.

#### Course 2.1.2: Algorithm Design

How do we solve problems step-by-step? We learn sorting and searching
algorithms, and how to analyze their efficiency in terms of time and space
complexity.

**First Principles Foundation (2.1.2):**
An algorithm is a recipe for computation. Not all recipes are equal. Some take
vastly more time (CPU cycles) or space (memory) as the input grows. We use
mathematical analysis (Big O notation) to abstract away the specific hardware
and measure the fundamental efficiency of a process. This allows us to compare
algorithms objectively.

**Core Concepts & Learning Progression (2.1.2):**

1. Big O Notation: Analyzing time and space complexity.
2. Searching: Linear search vs. Binary search (the power of sorted data).
3. Sorting: From Bubble Sort to Merge Sort and Quick Sort.
4. Dynamic Programming: Solving complex problems by breaking them into
   overlapping subproblems.

#### Course 2.1.3: Advanced Memory Management

We dive deeper into how memory works. We explore virtual memory, paging, and how
the operating system creates the illusion of infinite memory for processes.

**First Principles Foundation (2.1.3):**
Physical memory is limited. To prevent programs from crashing when memory runs
out, and to isolate them for security, modern systems use virtual memory. The
CPU and OS work together to map fake 'virtual' addresses to real 'physical' ones
on the fly. If physical memory is full, the OS temporarily moves data to the
hard drive (swapping/paging).

**Core Concepts & Learning Progression (2.1.3):**

1. Virtual Memory Concept: The illusion of infinite, contiguous memory.
2. Paging and Page Tables: Translating virtual to physical addresses.
3. The TLB (Translation Lookaside Buffer): Hardware caching for fast memory
   translation.
4. Page Replacement Algorithms: Deciding what to evict to disk when RAM is full.

### Year 2, Semester 2: Systems and Networks

#### Course 2.2.1: Advanced Operating Systems

How does a modern OS work? We explore processes, threads, concurrency, and file
systems. We learn how the OS isolates processes to ensure stability and
security.

**First Principles Foundation (2.2.1):**
With multiple tasks running, chaos ensues if they try to access the same
resources simultaneously. We study concurrency: how to coordinate tasks using
locks and semaphores to prevent race conditions. We also explore file systems,
learning how a continuous stream of bits on a magnetic disk or flash drive is
organized into the hierarchical folders and files we see.

**Core Concepts & Learning Progression (2.2.1):**

1. Threads vs Processes: Lightweight vs heavyweight execution units.
2. Concurrency and Synchronization: Mutexes, semaphores, and deadlocks.
3. File Systems Implementation: Inodes, blocks, and journaling.
4. Security and Permissions: User spaces, kernel spaces, and access control.

#### Course 2.2.2: Computer Networks from Scratch

How do computers talk to each other? We start from physical wires and radio
waves, moving up to packets, IP addresses, and the TCP/IP stack.

**First Principles Foundation (2.2.2):**
Networking is just moving bits between remote CPUs. We start at the physical
layer: transmitting voltage pulses over copper or light over fiber. Since
physical links are unreliable and chaotic, we build abstract layers on top. We
encapsulate data into packets, route them globally using IP addresses, and
ensure they arrive perfectly intact using TCP.

**Core Concepts & Learning Progression (2.2.2):**

1. The Physical and Data Link Layers: Ethernet, MAC addresses, and switches.
2. The Network Layer: IP addresses, subnets, and routing protocols (BGP/OSPF).
3. The Transport Layer: UDP (fast but unreliable) vs TCP (guaranteed delivery).
4. The Application Layer: DNS, HTTP, and how software uses sockets.

#### Course 2.2.3: Database Fundamentals

How is data stored persistently? We explore how file systems are used to build
relational databases, covering transactions, indexing, and SQL.

**First Principles Foundation (2.2.3):**
Writing to a raw file is dangerous. What if the power fails halfway? Databases
are software layers over file systems that guarantee data integrity (ACID
properties). To find data quickly, databases use complex data structures (like
B-Trees) as indexes, turning a massive scan into a quick lookup. SQL is the
declarative language we use to interact with this system.

**Core Concepts & Learning Progression (2.2.3):**

1. Relational Algebra and SQL: Querying data declaratively.
2. ACID Properties: Atomicity, Consistency, Isolation, Durability.
3. Indexing: B-Trees, hash indexes, and performance optimization.
4. Database Design: Normalization and entity-relationship modeling.

## Year 3: Advanced Topics and Engineering

### Year 3, Semester 1: Software Engineering

#### Course 3.1.1: Object-Oriented Design

How do we build large software systems? We learn principles of object-oriented
programming, design patterns, and how to structure code for maintainability.

**First Principles Foundation (3.1.1):**
As software grows, complexity becomes the primary bottleneck. Object-Oriented
Programming (OOP) is a paradigm to manage this complexity by bundling data and
the functions that operate on that data into unified 'objects'. This models the
real world. By controlling access to the data (encapsulation) and defining clear
interfaces, we can build massive systems without them collapsing under their own
weight.

**Core Concepts & Learning Progression (3.1.1):**

1. Core OOP Concepts: Classes, objects, inheritance, and polymorphism.
2. SOLID Principles: Guidelines for maintainable object-oriented design.
3. Design Patterns: Reusable solutions to common software problems (Observer,
   Singleton, Factory).
4. UML and Architecture: Visualizing system components and their interactions.

#### Course 3.1.2: Web Technologies

How does the web work? We explore HTTP, web browsers, HTML, CSS, and JavaScript.
We understand how the browser renders a page from a first-principles
perspective.

**First Principles Foundation (3.1.2):**
The World Wide Web is a massive distributed application built on top of the
Internet (TCP/IP). A web browser is an incredibly complex engine that fetches
text files (HTML, CSS, JS) via HTTP and compiles them into a visual, interactive
interface. We break down the rendering pipeline: parsing text into a Document
Object Model (DOM), calculating styles, laying out elements, and painting pixels
to the screen.

**Core Concepts & Learning Progression (3.1.2):**

1. HTTP and REST: The stateless protocol of the web.
2. HTML and the DOM: Structuring documents and the browser's internal
   representation.
3. CSS and the Render Tree: Styling, layout algorithms, and the painting
   process.
4. JavaScript: Adding interactivity and execution contexts within the browser.

#### Course 3.1.3: Distributed Systems

What happens when a single computer is not enough? We learn about consensus,
replication, and how to build systems that span multiple machines.

**First Principles Foundation (3.1.3):**
When workloads exceed the capacity of one machine, we must distribute the work.
However, networks fail, and clocks are out of sync. A distributed system must
orchestrate multiple independent computers to appear as a single coherent
entity. This requires solving fundamental problems like consensus (getting nodes
to agree on a state) and handling partial failures gracefully.

**Core Concepts & Learning Progression (3.1.3):**

1. CAP Theorem: Balancing consistency, availability, and partition tolerance.
2. Replication and Sharding: Scaling data horizontally.
3. Consensus Algorithms: Paxos, Raft, and handling Byzantine faults.
4. Microservices and Message Queues: Decoupling system components.

### Year 3, Semester 2: Artificial Intelligence and Security

#### Course 3.2.1: Foundations of Artificial Intelligence

How can computers learn? We start with basic linear algebra and calculus to
understand neural networks and machine learning algorithms.

**First Principles Foundation (3.2.1):**
Traditional programming requires explicitly defining rules. Machine learning
flips this: we provide data and the desired output, and the algorithm derives
the rules. At its core, AI is just optimization applied to linear algebra. A
neural network is a complex mathematical function with millions of parameters;
we use calculus (gradient descent) to iteratively adjust these parameters until
the function accurately maps inputs to outputs.

**Core Concepts & Learning Progression (3.2.1):**

1. Mathematical Foundations: Linear algebra, probability, and multivariable
   calculus.
2. Classical Machine Learning: Regression, classification, and decision trees.
3. Neural Networks: Perceptrons, activation functions, and backpropagation.
4. Model Evaluation: Overfitting, bias-variance tradeoff, and cross-validation.

#### Course 3.2.2: Cryptography and Security

How do we keep data secure? We explore mathematical encryption, hashing, and how
protocols like HTTPS protect communication.

**First Principles Foundation (3.2.2):**
Security relies on mathematical asymmetry: functions that are easy to compute in
one direction but virtually impossible to reverse without a key. We explore the
number theory (like prime factorization) that makes public-key cryptography
possible. Security is also a systems problem; a single buffer overflow can
compromise the most advanced encryption.

**Core Concepts & Learning Progression (3.2.2):**

1. Symmetric vs Asymmetric Encryption: AES, RSA, and Elliptic Curves.
2. Cryptographic Hashing: SHA-256, digital signatures, and data integrity.
3. Network Security: TLS/HTTPS, certificates, and defending against Man-in-the-
   Middle attacks.
4. Application Security: Vulnerabilities like SQL injection and buffer
   overflows.

#### Course 3.2.3: Cloud Computing

How do modern applications scale? We explore virtualization, containers, and how
massive data centers are managed and orchestrated.

**First Principles Foundation (3.2.3):**
The 'cloud' is simply someone else's massive data center. To efficiently share
these physical servers among thousands of customers, we use virtualization. A
hypervisor creates isolated 'virtual machines' by time-slicing the physical CPU
and partitioning memory. Containers (like Docker) take this a step further,
sharing the OS kernel for even faster, lighter-weight isolation.

**Core Concepts & Learning Progression (3.2.3):**

1. Virtualization Technologies: Hypervisors and virtual machines.
2. Containerization: Docker, namespaces, and cgroups.
3. Orchestration: Kubernetes and managing fleets of containers.
4. Cloud Architectures: Serverless computing, managed services, and
   Infrastructure as Code.

## Year 4: Specialization and Application

### Year 4, Semester 1: Cutting-Edge Technologies

#### Course 4.1.1: Advanced Machine Learning

We dive deep into deep learning, natural language processing, and computer
vision. We understand the mathematics behind modern AI models.

**First Principles Foundation (4.1.1):**
Building on basic neural networks, we explore specialized architectures designed
for specific types of data. Convolutional Neural Networks (CNNs) mimic the human
visual cortex to process grid-like image data. Transformers and Large Language
Models (LLMs) use 'attention mechanisms' to process sequential text data,
capturing context and meaning by predicting the next word in a sequence.

**Core Concepts & Learning Progression (4.1.1):**

1. Computer Vision: CNNs, image recognition, and object detection.
2. Natural Language Processing (NLP): Word embeddings, recurrent networks, and
   Transformers.
3. Generative AI: GANs, diffusion models, and the mechanics of LLMs.
4. AI Alignment and Safety: Ensuring advanced models behave predictably and
   ethically.

#### Course 4.1.2: Quantum Computing

What is the future of computing? We explore qubits, quantum gates, and how
quantum mechanics can solve problems impossible for classical computers.

**First Principles Foundation (4.1.2):**
Classical bits are strictly 0 or 1. Quantum bits (qubits) exploit quantum
mechanics—specifically superposition and entanglement—to exist in a complex
state of probabilities. A quantum computer uses quantum gates to manipulate
these probabilities, orchestrating interference so that wrong answers cancel out
and the right answer amplifies. This allows for exponential speedups in specific
domains like simulating nature or breaking encryption.

**Core Concepts & Learning Progression (4.1.2):**

1. Quantum Mechanics Primer: Superposition, entanglement, and measurement.
2. Qubits and Quantum Gates: The Bloch sphere and operations like the Hadamard
   gate.
3. Quantum Algorithms: Shor's algorithm for factoring and Grover's algorithm for
   search.
4. Quantum Error Correction: The challenge of maintaining coherence in physical
   hardware.

#### Course 4.1.3: Edge Computing and IoT

How does software run on billions of small devices? We learn about
microcontrollers, real-time operating systems, and the Internet of Things.

**First Principles Foundation (4.1.3):**
Not all computers sit in data centers or on desks. Billions of microcontrollers
are embedded in appliances, cars, and sensors. These devices operate under
extreme constraints (kilobytes of RAM, milliwatts of power). We return to bare-
metal programming and Real-Time Operating Systems (RTOS), where missing a
microsecond deadline could mean a brake failure in a car.

**Core Concepts & Learning Progression (4.1.3):**

1. Microcontroller Architecture: Memory-mapped I/O, timers, and interrupts.
2. Real-Time Operating Systems (RTOS): Deterministic task scheduling and hard
   deadlines.
3. Embedded Sensors and Actuators: Interfacing analog the physical world with
   digital systems via ADCs/DACs.
4. IoT Communication Protocols: MQTT, CoAP, and low-power wireless networking.

### Year 4, Semester 2: Capstone and Real-World Impact

#### Course 4.2.1: Large-Scale System Design

How do companies like Google and Meta design systems? We combine everything
learned to architect highly available, scalable, and resilient platforms.

**First Principles Foundation (4.2.1):**
Designing at planetary scale is an exercise in trade-offs. You cannot have
infinite speed, infinite storage, and perfect consistency simultaneously. We
synthesize hardware, networking, databases, and distributed systems knowledge.
The first principle is failure: at scale, something is always broken. We design
systems that anticipate failure and gracefully degrade rather than collapse.

**Core Concepts & Learning Progression (4.2.1):**

1. Load Balancing and Caching: Strategies for distributing traffic and reducing
   latency.
2. Data Partitioning: Sharding databases to handle petabytes of data.
3. System Resiliency: Redundancy, failovers, and chaos engineering.
4. Case Studies: Analyzing the architecture of massive platforms (e.g., YouTube,
   Netflix).

#### Course 4.2.2: Ethics in Computer Science

What is the impact of our work? We discuss privacy, algorithmic bias, and the
responsibilities of software engineers in society.

**First Principles Foundation (4.2.2):**
Technology amplifies human intent. Code is not neutral; it encodes the biases,
values, and blind spots of its creators. From a philosophical perspective, we
examine the moral frameworks (utilitarianism, deontology) that guide decision-
making. As engineers building systems that affect billions, we have a
professional and ethical duty to prioritize human well-being, privacy, and
fairness.

**Core Concepts & Learning Progression (4.2.2):**

1. Algorithmic Bias: How training data can perpetuate systemic inequality.
2. Data Privacy and Surveillance: The ethics of data collection, anonymization,
   and monetization.
3. The Impact of Automation: Economic displacement and the future of work.
4. Professional Ethics: Frameworks for responsible engineering and
   whistleblowing.

#### Course 4.2.3: Final Capstone Project

A massive, end-to-end project where students build a complex system from
scratch, applying all first-principles knowledge acquired over the four years.

**First Principles Foundation (4.2.3):**
True understanding is demonstrated through synthesis. The capstone requires
tearing down a complex real-world problem and rebuilding a solution from the
atoms up. Students must bridge the physical and digital, designing the data
structures, network protocols, server architecture, and user interface, proving
they possess an intuitive, first-principles mastery of the entire computing
stack.

**Core Concepts & Learning Progression (4.2.3):**

1. Project Ideation and Architecture: Defining scope, constraints, and system
   design.
2. Iterative Development: Applying agile methodologies to build the system in
   phases.
3. Integration and Testing: Ensuring all layers of the stack communicate
   seamlessly.
4. Deployment and Defense: Launching the project and defending technical choices
   before a panel.
