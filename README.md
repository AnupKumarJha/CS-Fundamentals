# The First-Principles Computer Science Curriculum

This curriculum provides a complete, 4-year Computer Science education, built
from the ground up. It starts with the absolute first principles of how the
physical world is harnessed to compute, and builds incrementally until you
understand advanced modern systems. Every concept is broken down so that
absolute beginners can build an intuitive understanding.

## Year 1: The Foundations of Computation

### Semester 1: Atoms to Operations

#### Course 101: The Physics of Computing

- **What is this?** Understanding how rocks (silicon) are tricked into thinking.
- **First Principles:** We start with electricity—how electrons flow. Then,
  semiconductors and the P-N junction. We learn how a transistor acts as a
  switch controlled by electricity, rather than a physical finger.
- **Goal:** Realize that a computer is just billions of microscopic electrical
  switches.

#### Course 102: Logic Gates to Binary Math

- **What is this?** How switches represent logic and numbers.
- **First Principles:** By wiring transistors together, we build AND, OR, and
  NOT gates. We introduce binary (base-2) as the only language these gates
  understand (On=1, Off=0). We then combine gates to add numbers (Half-adders
  and Full-adders).
- **Goal:** Understand how physical electricity is abstracted into mathematical
  addition.

#### Course 103: Memory and Clocks

- **What is this?** How to remember things and keep time.
- **First Principles:** We connect gates into loops (flip-flops) so they hold
  onto a 1 or 0 even after the input is gone. We introduce the clock—an
  oscillating signal that coordinates when the gates are allowed to change
  state.
- **Goal:** Understand SRAM, DRAM, and how the computer steps forward in time.

### Semester 2: Building the Machine

#### Course 104: The Processor (CPU)

- **What is this?** The brain of the computer.
- **First Principles:** We combine the arithmetic logic unit (ALU) from 102 with
  the memory from 103. We introduce the concept of an "instruction set" - a list
  of basic commands hardwired into the CPU.
- **Goal:** Trace a single instruction (like "Add A and B") from memory, through
  the decoder, into the ALU, and back to memory.

#### Course 105: Human-Computer Interfaces (I/O)

- **What is this?** How the machine talks to us.
- **First Principles:**
  - **Monitors:** How a grid of tiny red, green, and blue lights (pixels) is
      mapped to a grid in memory (the frame buffer). Changing the memory changes
      the light.
  - **Keyboards:** How a matrix of physical switches completes a circuit to
      send a unique electrical code to the CPU.
- **Goal:** Demystify screens and peripherals as simple electrical translators.

#### Course 106: Assembly and the Assembler

- **What is this?** Talking to the CPU without typing 1s and 0s.
- **First Principles:** Creating a simple program that translates human-readable
  text like "ADD" into the exact binary pattern the CPU needs.
- **Goal:** Write your first program that runs directly on bare metal.

## Year 2: Abstraction and Organization

### Semester 1: Software Foundations

#### Course 201: High-Level Languages and Compilers

- **What is this?** Writing code for humans, not machines.
- **First Principles:** We build a program (a compiler) that reads text (like C
  or Python), breaks down the grammar (parsing), and automatically generates the
  Assembly/Binary we learned in Year 1.
- **Goal:** Understand that programming languages are just human conveniences
  that are translated down to switches.

#### Course 202: Basic Data Structures

- **What is this?** How to arrange data in memory efficiently.
- **First Principles:** Memory is just a long row of mailboxes. We learn Arrays
  (boxes next to each other) and Linked Lists (a box that holds data AND the
  address of the next box).
- **Goal:** Understand the physical memory layout of data.

#### Course 203: Algorithms and Complexity

- **What is this?** Step-by-step recipes to solve problems.
- **First Principles:** How many steps does it take to find a name in a phone
  book? We learn Big-O notation not as math, but as a practical measure of "how
  long will this take as the data grows?" Searching and sorting are our first
  recipes.
- **Goal:** Learn to think systematically about problem-solving speed.

### Semester 2: The Operating System

#### Course 204: What is an OS?

- **What is this?** The master control program.
- **First Principles:** If two programs want to use the CPU at the same time,
  who wins? The OS is just a special program that starts first and manages the
  hardware.
- **Goal:** Understand the OS as a resource manager and a referee.

#### Course 205: Processes and Threads

- **What is this?** Doing "multiple things at once".
- **First Principles:** A CPU can only do one thing at a time. The OS uses a
  timer interrupt to pause a program, save its state, load another program, and
  run it for a few milliseconds (context switching).
- **Goal:** Understand the illusion of multitasking.

#### Course 206: Virtual Memory and Storage

- **What is this?** Giving every program its own universe.
- **First Principles:** Programs think they own all the RAM. The hardware (MMU)
  translates "fake" memory addresses requested by the program into "real"
  physical addresses on the RAM sticks. We also learn how file systems store
  data permanently on spinning magnetic disks or flash cells (SSDs).
- **Goal:** Understand how the OS protects programs from crashing each other.

## Year 3: Scaling Up

### Semester 1: Networks and the Internet

#### Course 301: Wires and Signals (Physical Layer)

- **What is this?** Connecting two computers together.
- **First Principles:** Sending 1s and 0s over copper wires (voltage changes),
  fiber optics (light pulses), or WiFi (radio waves). Dealing with noise and
  corrupted signals.
- **Goal:** Understand how bits physically travel across a room.

#### Course 302: Packets and Routing (The Internet Protocol)

- **What is this?** Connecting millions of computers.
- **First Principles:** We chop data into small envelopes (packets), put a "To"
  and "From" address on them (IP addresses), and hand them to routers
  (intersections) that decide which cable to send them down next.
- **Goal:** Understand that the internet is just a global postal service for
  bits.

#### Course 303: Reliable Communication (TCP/UDP)

- **What is this?** Making sure the data arrives perfectly.
- **First Principles:** If a packet is lost in transit, how do we know? We add
  sequence numbers and require acknowledgments. If no acknowledgment comes, we
  resend.
- **Goal:** Understand how a chaotic network is made to look perfectly reliable.

### Semester 2: Advanced Software Engineering

#### Course 304: Relational Databases

- **What is this?** Storing huge amounts of structured data.
- **First Principles:** How to store tables of data on a hard drive so you can
  find a specific row instantly (using B-Trees and indexing) without reading the
  whole disk.
- **Goal:** Understand the mechanics behind SQL and permanent storage.

#### Course 305: Advanced Data Structures (Trees and Graphs)

- **What is this?** Modeling complex relationships.
- **First Principles:** Organizing data hierarchically (Trees) or as networks of
  connections (Graphs). We learn to map cities and roads, or family trees, into
  memory.
- **Goal:** Solve complex routing and relationship problems.

#### Course 306: Software Architecture

- **What is this?** Building massive programs without going crazy.
- **First Principles:** Managing complexity by hiding details. We learn Object-
  Oriented design, functional programming principles, and how to split code into
  distinct, isolated modules.
- **Goal:** Learn how large teams collaborate on millions of lines of code.

## Year 4: The Modern World

### Semester 1: Distributed Systems

#### Course 401: Concurrency and Locks

- **What is this?** The nightmare of shared memory.
- **First Principles:** If two threads try to add 1 to the same variable at the
  exact same microsecond, they overwrite each other. We learn about atomic
  operations, locks, and mutexes to enforce single-file access.
- **Goal:** Write safe multi-threaded code.

#### Course 402: Distributed Computing

- **What is this?** Using 1000 computers to do the job of 1.
- **First Principles:** What happens when you need more power than one machine
  can provide? You split the problem. But what if one machine unplugs? We learn
  about consensus (Paxos/Raft) and distributed databases.
- **Goal:** Understand how Google and Amazon build resilient cloud services.

#### Course 403: Cryptography and Security

- **What is this?** Keeping secrets mathematically.
- **First Principles:** We learn symmetric encryption (scrambling with a shared
  password) and asymmetric encryption (Public/Private keys using prime numbers).
  We build secure channels over the public internet (HTTPS).
- **Goal:** Understand how online banking is possible.

### Semester 2: Frontiers

#### Course 404: Artificial Intelligence Fundamentals

- **What is this?** Making computers guess instead of calculate.
- **First Principles:** We move away from explicit instructions and towards
  statistical probability. We build a simple perceptron (artificial neuron) and
  learn how it "learns" by adjusting weights based on mistakes (gradient
  descent).
- **Goal:** Demystify machine learning as applied statistics.

#### Course 405: Compilers Part II (Optimization)

- **What is this?** Making code run impossibly fast.
- **First Principles:** How modern compilers rewrite your code before it runs to
  take advantage of CPU caches, pipelining, and vector instructions.
- **Goal:** Understand the deep symbiosis between modern software and hardware.

#### Course 406: Capstone Project

- **What is this?** Putting it all together.
- **First Principles:** You will build a system that incorporates hardware
  interaction, networking, databases, and a user interface, applying the first-
  principles knowledge from the past four years.
- **Goal:** Prove your mastery of the entire computing stack.
