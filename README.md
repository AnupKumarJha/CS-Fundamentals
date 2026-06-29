# Comprehensive First-Principles Computer Science Curriculum

Welcome to the foundational Computer Science curriculum. This document
condenses a complete four-year university program into a single, intuitive
guide. It is designed for absolute beginners to develop a deep, first-principles
understanding of how computers work, from the basic physics of hardware to
complex software systems.

## The Goal

The core principle of this curriculum is "first-principles thinking." Before
learning *how* to code, you will learn *why* computers exist and *what* exactly
they are doing at a physical level. By breaking down concepts to their absolute
foundation, you will build an intuitive understanding of everything from how
memory works, how monitors display images, to how operating systems manage
resources.

---

## Year 1: Foundations of Computing (Hardware & Logic)

The first year is dedicated to understanding the physical components of a
computer and the basic logic that makes computing possible.

### Semester 1: From Sand to Silicon

#### Course 1.1: The Physics of Computing

- **First Principles**: What is electricity? How do we use it to represent
  information (voltage levels, 0s and 1s)?
- **Components**: Transistors as electronic switches. How do they work
  physically?
- **Logic Gates**: Combining transistors to build AND, OR, and NOT gates. How
  do we perform basic logic with electricity?

#### Course 1.2: Digital Logic and Math

- **Binary Arithmetic**: How do we count with only two digits? Addition,
  subtraction, and negative numbers.
- **Combinational Logic**: Building adders and multiplexers using logic gates.
- **Sequential Logic**: Introduction to clocks, flip-flops, and memory cells.
  How does a computer "remember" a bit?

### Semester 2: Building a Computer

#### Course 1.3: Computer Architecture Fundamentals

- **The CPU**: Building an Arithmetic Logic Unit (ALU), registers, and the
  control unit. How does a processor fetch, decode, and execute instructions?
- **Memory Hierarchy**: How SRAM (cache) and DRAM (main memory) work at the
  transistor level. Why do we need different types of memory?
- **I/O Basics**: How does the CPU talk to external devices? Introduction to
  buses.

#### Course 1.4: Human-Computer Interfaces (Hardware)

- **Monitors & Displays**: How do pixels work? Understanding CRT vs. LCD vs.
  OLED technologies. How does the graphics card control the screen?
- **Input Devices**: The physics of keyboards (switches) and mice (optical
  sensors).

---

## Year 2: Software Foundations & Operating Systems

The second year bridges the gap between hardware and software, explaining how
instructions are managed and executed.

### Semester 3: From Hardware to Software

#### Course 2.1: Machine Code and Assembly

- **Instruction Set Architecture (ISA)**: The vocabulary of the CPU.
- **Assembly Language**: Writing code that directly maps to hardware
  instructions.
- **Compilation Basics**: How does text (code) become binary (hardware signals)?

#### Course 2.2: Data Structures and Algorithms I

- **Memory Layout**: How is data actually stored in RAM? Understanding pointers
  and addresses.
- **Basic Structures**: Arrays, linked lists, stacks, and queues from a memory
  perspective.
- **Algorithmic Thinking**: Time and space complexity. Why do some approaches
  take longer physically?

### Semester 4: Managing the Machine

#### Course 2.3: Operating System Principles

- **The Kernel**: What is the OS? The layer between hardware and user software.
- **Processes and Threads**: How does a single CPU pretend to run multiple
  programs at once? Context switching and scheduling.
- **Virtual Memory**: How the OS gives every program its own private sandbox.
  Paging and translation lookaside buffers (TLBs).

#### Course 2.4: File Systems and Storage

- **Storage Hardware**: How do hard drives (magnets) and SSDs (floating gates)
  persist data without power?
- **File Systems**: How the OS organizes bits on a disk into files and
  directories.

---

## Year 3: Networks, Databases, and Software Engineering

The third year expands from a single machine to connected systems and managing
large amounts of data.

### Semester 5: Connecting Computers

#### Course 3.1: Computer Networks

- **First Principles of Networking**: How do we send bits over a wire or
  through the air (radio waves)?
- **The OSI Model**: From physical cables to applications. Understanding MAC
  addresses, IP addresses, and routing.
- **Protocols**: How TCP/IP ensures reliable data delivery. How does the web
  (HTTP) actually work under the hood?

#### Course 3.2: Databases and Data Management

- **Relational Algebra**: The math behind organizing data.
- **Database Internals**: How do databases store data on disk? B-Trees and
  indexing.
- **Transactions**: Ensuring data integrity (ACID properties).

### Semester 6: Building Complex Software

#### Course 3.3: Object-Oriented and Functional Programming

- **Paradigms**: Different ways to structure thoughts into code.
- **Design Patterns**: Common solutions to recurring problems.

#### Course 3.4: Data Structures and Algorithms II

- **Advanced Structures**: Trees, graphs, and hash tables.
- **Algorithm Design**: Dynamic programming, greedy algorithms, and graph
  traversals.

---

## Year 4: Advanced Topics and Specialization

The final year covers modern computing paradigms, security, and the future of
technology.

### Semester 7: Security and Distributed Systems

#### Course 4.1: Cryptography and Security

- **First Principles of Security**: Confidentiality, integrity, availability.
- **Cryptography**: How math keeps data secret. Symmetric vs. asymmetric
  encryption. How HTTPS works.
- **Vulnerabilities**: How software flaws (like buffer overflows) allow
  attackers to control the CPU.

#### Course 4.2: Distributed Systems

- **The Challenges of Scale**: What happens when one computer isn't enough?
- **Consensus and Replication**: Getting multiple independent computers to agree
  on the state of data.

### Semester 8: Intelligence and Emerging Tech

#### Course 4.3: Artificial Intelligence and Machine Learning

- **First Principles of AI**: What does it mean for a machine to "learn"?
- **Neural Networks**: The math of perception. How matrix multiplication and
  calculus enable pattern recognition.
- **Modern AI**: Large Language Models and generative technologies.

#### Course 4.4: Capstone Project

- Synthesize all four years to build a complete, non-trivial system from
  scratch, applying first-principles understanding at every layer.
