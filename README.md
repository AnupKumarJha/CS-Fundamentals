# The Ultimate First-Principles Computer Science Curriculum

Welcome to the comprehensive, four-year Computer Science curriculum. This
repository is designed to take anyone, even someone with absolutely zero
knowledge of computers, and build a profound, intuitive understanding of
computing from the absolute ground up.

We follow a strict "first-principles" approach. We do not accept magic.
Everything, from how a pixel lights up on a monitor to how a distributed
database reaches consensus, is broken down into its fundamental truths.

---

## Year 1: Building the Foundation

The first year is about removing the mystery of the "black box." We start with
physics, electricity, and logic, and slowly build up to basic software.

### Semester 1: The Physics and Logic of Computing

#### Course 101: Electricity to Logic (How Computers Think)

- **First Principles:** We start with atoms and electrons. How does a wire carry
current? We introduce transistors as simple electronic switches.
- **Logic Gates:** How combining switches creates logic gates (AND, OR, NOT).
- **Binary System:** Why computers use 1s and 0s, and how we represent numbers,
text, and basic math using only these two states.

#### Course 102: Hardware and Peripherals (How We Interact)

- **The CPU and Memory:** How logic gates are combined to create an ALU
(Arithmetic Logic Unit) and memory cells (RAM). How memory stores data as tiny
electrical charges.
- **Human Interfaces:** How does a keyboard turn a physical press into a binary
signal? How does a mouse track movement?
- **Displays:** How monitors work. What is a pixel? How do liquid crystals (LCD)
or light-emitting diodes (LED) manipulate light to show colors?

#### Course 103: Introduction to Programming (Talking to the Machine)

- **First Principles:** What is code? We start with machine code (binary
instructions) and assembly.
- **Compilers and Interpreters:** How human-readable text is translated into
machine instructions.
- **Control Flow:** Variables (labeled memory addresses), loops (jumping back in
memory), and conditionals (branching based on state).

### Semester 2: Organizing Data and Basic Systems

#### Course 104: Data Structures (Organizing Information)

- **Memory Allocation:** How memory is divided into the Stack and the Heap.
- **Basic Structures:** Arrays (contiguous memory blocks) and Linked Lists
(scattered memory blocks connected by pointers).
- **Hash Tables:** Using mathematical functions to map data to memory addresses
instantly.

#### Course 105: Operating Systems Basics (The Software Manager)

- **First Principles:** Why do we need an OS? Without it, only one program could
run, directly controlling the hardware.
- **Processes and Threads:** How the OS creates the illusion of multitasking by
rapidly switching the CPU between different tasks.
- **File Systems:** How data is organized magnetically on a hard drive or
electronically on an SSD, and how the OS maps file names to physical sectors.

#### Course 106: Mathematics for Computing

- **Discrete Math:** Sets, logic, and proofs. The foundation of algorithms.
- **Probability:** Intuitive understanding of chance, essential for future AI
and networking courses.

---

## Year 2: Architecture and Communication

Year two bridges the gap between individual programs and complex, connected
systems.

### Semester 1: Advanced Design and Architecture

#### Course 201: Object-Oriented Programming (Modeling the World)

- **First Principles:** Why group data and functions? OOP is just a mental model
for organizing code. Classes as blueprints, objects as instances in memory.
- **Design Patterns:** Common solutions to recurring structural problems in
software.

#### Course 202: Computer Architecture (Deep Dive)

- **Instruction Set Architectures (ISA):** The exact vocabulary a CPU
understands (x86 vs. ARM).
- **Pipelining:** How the CPU overlaps fetching, decoding, and executing
instructions to work faster.
- **Caches:** Why CPU cache exists (RAM is too slow) and how the hierarchy
(L1, L2, L3) operates.

#### Course 203: Database Systems (Persistent Knowledge)

- **First Principles:** Writing to files is slow and messy. Databases organize
data for fast retrieval.
- **Relational Data:** Tables, rows, and columns. SQL as a declarative way to
ask for data.
- **ACID Properties:** How databases guarantee data safety even if the power
goes out during a save.

### Semester 2: Connectivity and Complexity

#### Course 204: Algorithms (Solving Problems Efficiently)

- **Time/Space Complexity (Big O):** A mathematical way to describe how much
slower a program gets as the data grows.
- **Sorting and Searching:** How to find things quickly.
- **Graph Algorithms:** Navigating networks, pathfinding (like GPS routing).

#### Course 205: Computer Networks (The Internet)

- **Physical Layer:** How data travels over copper wires, fiber-optic cables
(light pulses), and Wi-Fi (radio waves).
- **The OSI Model:** Breaking down networking. IP addresses (finding the
computer) vs. MAC addresses (finding the hardware).
- **TCP/UDP:** How computers guarantee that a broken file is reassembled
correctly upon arrival.

#### Course 206: Web Technologies (The Front Lines)

- **Client-Server Model:** The browser (client) asking another computer
(server) for text files.
- **HTML/CSS/JS:** HTML for structure, CSS for painting pixels, JS for
executing logic in the browser.
- **HTTP:** The protocol (language) used by the web.

---

## Year 3: Scaling Up and Intelligence

Year three tackles large-scale systems and introduces the foundations of machine
intelligence.

### Semester 1: Large Systems and Computation Limits

#### Course 301: System Design (Building for Millions)

- **First Principles:** What happens when one server isn't enough?
- **Load Balancing:** Distributing traffic across many computers.
- **Caching and CDNs:** Storing data geographically closer to the user to cheat
the speed of light.

#### Course 302: Theory of Computation

- **Turing Machines:** The theoretical construct of what a computer actually is.
- **Computability:** Proving mathematically that some problems can never be
solved by computers (The Halting Problem).

#### Course 303: Introduction to Artificial Intelligence

- **First Principles:** AI is not magic; it is search algorithms, heuristics,
and mathematical optimization.
- **State Spaces:** Formulating problems so a computer can "explore" solutions.

### Semester 2: Machine Learning and Distributed Truth

#### Course 304: Machine Learning

- **Data to Knowledge:** How algorithms find patterns in massive amounts of
data without explicit instructions.
- **Neural Networks:** Modeled loosely on the brain—layers of mathematical
functions passing numbers (weights and biases) to classify data.
- **Gradient Descent:** The calculus behind how models "learn" from mistakes.

#### Course 305: Distributed Systems

- **First Principles:** The chaos of multiple computers trying to agree on what
is true over an unreliable network.
- **Consensus Algorithms:** Paxos, Raft, and how to survive server failures.
- **CAP Theorem:** Why you can't have perfect consistency, availability, and
partition tolerance all at once.

#### Course 306: Cryptography and Security

- **Symmetric vs. Asymmetric Encryption:** How math (prime numbers) allows two
people to communicate securely over an open internet.
- **Hashing:** Creating a unique mathematical fingerprint for any file.
- **Vulnerabilities:** Buffer overflows, injection attacks, and how to defend
against them.

---

## Year 4: Specialization and the Future

The final year synthesizes everything learned and looks forward to cutting-edge
technology.

### Semester 1: The Inner Workings of Software

#### Course 401: Compilers and Language Design

- **First Principles:** How to build your own programming language.
- **Lexing and Parsing:** Turning text into a mathematical syntax tree.
- **Code Generation:** Outputting optimized machine code.

#### Course 402: Advanced Virtualization and Cloud Computing

- **Hypervisors:** How one physical computer fakes being multiple computers.
- **Containers (Docker):** Packaging an application with its entire OS
environment so it runs anywhere exactly the same way.
- **The Cloud:** Renting CPU cycles and memory in massive data centers (AWS,
GCP).

#### Course 403: Advanced Operating Systems

- **Kernel Design:** Microkernels vs. Monolithic kernels.
- **Concurrency deep dive:** Locks, mutexes, and solving race conditions at the
hardware level.

### Semester 2: Real-World Application and Beyond

#### Course 404: Human-Computer Interaction (HCI)

- **First Principles:** Computers must serve humans. Understanding psychology,
accessibility, and ergonomics in interface design.
- **Feedback Loops:** How latency affects human perception of software.

#### Course 405: Quantum Computing and Future Tech

- **Qubits:** How quantum superposition allows computers to process multiple
states simultaneously.
- **Quantum Gates:** Applying logic to quantum states.
- **The Future of Computing:** DNA computing, neuromorphic chips, and beyond.

#### Course 406: Capstone Project

- **The Synthesis:** Build a comprehensive, end-to-end system from scratch,
incorporating hardware interfacing, network communication, databases, and a user
interface.
