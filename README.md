# Computer Science Fundamentals: A 4-Year First-Principles Curriculum

Welcome to the comprehensive, concentrated Computer Science curriculum. The
primary goal of this curriculum is to build an intuitive, ground-up
understanding of computers. We follow a strict "first-principles" approach:
every concept is broken down to its absolute foundation so that anyone, even
someone with zero prior knowledge of computers, can intuitively understand it.

We start from the physical world—how electricity represents information—and
build all the way up to complex distributed systems, artificial intelligence,
and human-computer interfaces.

---

## Year 1: The Foundation - From Physics to Logic

In the first year, we strip away all magic. We answer the most basic questions:
What is a computer? How does a machine process thoughts? How do we go from
simple electrical signals to basic arithmetic?

### Semester 1: The Physical and Logical Substrate

#### Course 1.1: Introduction to Information and Electricity

* **The First Principle:** Information is just a choice between options. The
  simplest choice is between two things (Yes/No, On/Off, True/False, 1/0). This
  is a "bit".
* **The Physical Reality:** We use electricity to represent these bits. A wire
  with high voltage is a '1', and a wire with low voltage is a '0'.
* **Transistors:** The absolute foundation of modern computers. Think of a
  transistor as a microscopic, electrically controlled switch. When we apply
  voltage to one part, it allows current to flow through another part. It is a
  switch that is controlled by another switch.

#### Course 1.2: Logic Gates and Boolean Algebra

* **The First Principle:** If we connect transistors together in clever ways,
  we can create logical operations.
* **Gates:**
  * **AND Gate:** Only outputs '1' if both inputs are '1' (like two switches
      in a row).
  * **OR Gate:** Outputs '1' if either input is '1' (like two switches side-
      by-side).
  * **NOT Gate:** Reverses the input (1 becomes 0, 0 becomes 1).
* **Building Complexity:** From these simple physical arrangements, we can
  build any logical thought possible.

#### Course 1.3: Binary Math and The Arithmetic Logic Unit (ALU)

* **The First Principle:** We can represent any number using only 1s and 0s
  (Binary). Since gates can perform logic, they can also perform math.
* **Addition:** By stringing together logic gates, we build a circuit that can
  add binary numbers together. This is the foundation of the ALU, the calculator
  inside the computer's brain.
* **Memory (Flip-Flops):** By feeding the output of gates back into their
  inputs in a loop, the circuit "remembers" its state. This is how basic memory
  (RAM) is born.

### Semester 2: Architecture and Early Abstraction

#### Course 1.4: The Central Processing Unit (CPU)

* **The First Principle:** A computer is an automated calculator that reads
  instructions from memory and executes them continuously.
* **The Fetch-Decode-Execute Cycle:** The CPU fetches a binary instruction
  from memory, decodes what operation it means (e.g., ADD, JUMP, LOAD), and
  executes it using the ALU and registers.
* **The Clock:** A rhythmic electrical pulse that keeps all the tiny switches
  synchronised. Every "tick" is a step forward in computation.

#### Course 1.5: Machine Code and Assembly Language

* **The First Principle:** Humans struggle to read binary instructions (like
  10110010). We map these binary patterns to short, readable words.
* **Assembly:** Instead of writing '1011', we write 'ADD'. Assembly is a
  direct 1-to-1 mapping to the hardware. It is the lowest level of software,
  speaking directly to the CPU.

#### Course 1.6: The I/O Foundation (How Monitors and Keyboards Work)

* **The First Principle:** Computers need to interact with the real world.
  They do this by mapping physical phenomena to bits, and bits to physical
  phenomena.
* **Monitors:** A screen is a grid of tiny lights (pixels). The computer has a
  dedicated piece of memory (framebuffer). Whatever bits are written to this
  memory dictate what colour the lights glow. We map memory directly to visual
  space.
* **Keyboards:** Pressing a key closes a physical circuit. The keyboard
  controller detects this electrical change, converts it to a binary code
  representing the letter, and sends it to the CPU via an interrupt.

---

## Year 2: System Software and Data Structures

Now that we understand how the hardware calculates and remembers, we learn how
to organise data and manage the complex hardware efficiently.

### Semester 1: Organising Data and Logic

#### Course 2.1: Data Structures

* **The First Principle:** Data must be stored in a way that makes it
  efficient to find, insert, or delete. Different problems require different
  structural shapes.
* **Arrays:** A continuous block of memory. Good for fast access, bad for
  resizing.
* **Linked Lists:** Scattered pieces of memory pointing to each other. Good
  for resizing, slow for finding a specific item.
* **Trees and Graphs:** Hierarchical and networked structures for representing
  relationships, like file systems or maps.

#### Course 2.2: Algorithms and Complexity

* **The First Principle:** An algorithm is just a recipe—a step-by-step
  procedure to solve a problem. We need to know how long a recipe takes as the
  ingredients grow.
* **Sorting and Searching:** How to logically order information so we can find
  things instantly (Binary Search).
* **Big O Notation:** A way to describe the worst-case scenario. It answers:
  "If I double the amount of data, how much longer will the computer take?"

### Semester 2: The Operating System (The Manager)

#### Course 2.3: Operating System Fundamentals

* **The First Principle:** Without an OS, every programmer would have to write
  hardware-specific code for every monitor, keyboard, and hard drive. The OS is
  the great abstractor and manager.
* **The Kernel:** The core of the OS with absolute power over the hardware. It
  acts as a referee between competing programs.

#### Course 2.4: Processes and Threads

* **The First Principle:** A computer appears to run multiple things at once,
  but traditionally CPUs can only do one thing at a time.
* **Time-Slicing:** The OS loads a program (a process) into the CPU, lets it
  run for a fraction of a second, saves its state, and swaps it out for another.
  This happens so fast it looks like simultaneous multitasking.
* **Threads:** Smaller sequences of instructions within a process that can
  share the same memory space.

#### Course 2.5: Virtual Memory

* **The First Principle:** Programs are greedy and want all the memory. We
  must lie to them to keep them safe and organized.
* **The Illusion:** The OS gives every program a fake (virtual) map of memory
  starting at address 0. When the program tries to access this memory, the
  hardware (MMU) instantly translates the fake address into a real physical
  address behind the scenes. This prevents programs from crashing into each
  other.

---

## Year 3: Networks, Compilers, and Languages

How do computers talk to each other across the globe, and how do we translate
human-readable languages into machine-executable binary?

### Semester 1: Computer Networks

#### Course 3.1: The Physics of Networking

* **The First Principle:** Sending information across the world means sending
  electrical pulses through copper, light through glass (fiber optics), or radio
  waves through the air.
* **Modulation:** We alter the wave (its height or frequency) to represent our
  1s and 0s across physical mediums.

#### Course 3.2: The Internet Protocol (IP) and Routing

* **The First Principle:** To send a letter, you need an address. Computers
  are the same.
* **IP Addresses:** Every device gets a unique number. Data is chopped into
  small envelopes called "packets". Each packet has a source and destination
  address.
* **Routers:** Specialized computers at intersections that read the
  destination address and forward the packet closer to its goal.

#### Course 3.3: TCP and Reliable Communication

* **The First Principle:** Packets can get lost or arrive out of order. We
  need a system to guarantee delivery.
* **TCP (Transmission Control Protocol):** TCP numbers every packet. If a
  packet goes missing, the receiver asks the sender to re-transmit it. It
  reassembles the pieces in the correct order before handing it to the software.

### Semester 2: Compilers and High-Level Languages

#### Course 3.4: Programming Language Paradigms

* **The First Principle:** Assembly is too slow for humans to write complex
  software. We need languages closer to human thought.
* **Paradigms:** We explore different ways to tell computers what to
  do—Imperative (step-by-step), Object-Oriented (modeling real-world entities),
  and Functional (mathematical transformations).

#### Course 3.5: Compilers (The Translators)

* **The First Principle:** The CPU still only understands binary. We need a
  program that translates high-level text (like C++ or Java) into machine code.
* **Lexing and Parsing:** The compiler reads the text, groups letters into
  words (lexing), and figures out the grammatical structure of the sentence
  (parsing).
* **Code Generation:** It maps these grammatical structures into optimized
  assembly language and then into binary.

---

## Year 4: Advanced Systems and Modern Architectures

The final year focuses on building massive, fault-tolerant systems, and looking
into the modern frontiers of computation.

### Semester 1: Distributed Systems and Databases

#### Course 4.1: Distributed Systems

* **The First Principle:** A single computer has physical limits. To scale
  indefinitely, we must make many computers act as one cohesive unit.
* **Consensus:** The hardest problem in distributed systems is getting
  independent computers to agree on a single truth, especially when network
  connections fail or computers crash.
* **CAP Theorem:** You cannot have perfect Consistency, Availability, and
  Partition Tolerance simultaneously. You must make trade-offs.

#### Course 4.2: Relational Databases and Storage

* **The First Principle:** As data grows beyond what fits in memory, we need
  persistent, organized storage on hard drives.
* **Hard Drives vs. SSDs:** Understanding spinning magnetic disks versus flash
  memory gates holding trapped electrons.
* **SQL and Transactions:** Ensuring data integrity. If transferring money
  between accounts fails halfway through, the database must perfectly undo the
  partial transaction (ACID properties).

### Semester 2: Human-Computer Interaction and AI

#### Course 4.3: Human-Computer Interaction (HCI)

* **The First Principle:** Software is useless if humans cannot operate it
  intuitively. We must bridge the gap between machine logic and human
  psychology.
* **Affordances and Feedback:** A button should look clickable. When clicked,
  it should provide immediate visual or auditory feedback so the human knows the
  machine registered the intent.
* **Accessibility:** Building interfaces that cater to humans with varying
  visual, auditory, and motor capabilities.

#### Course 4.4: Artificial Intelligence and Machine Learning

* **The First Principle:** Instead of giving the computer explicitly
  programmed rules, we give it data and let it derive its own rules.
* **Neural Networks:** Inspired by the human brain. We simulate thousands of
  tiny interconnected nodes. By adjusting the "weight" of the connections based
  on errors (backpropagation), the network slowly learns to recognize patterns,
  like distinguishing a picture of a cat from a dog.
* **The Illusion of Intelligence:** At its absolute foundation, AI is entirely
  just thousands of matrices being multiplied together inside an ALU at blinding
  speeds. It is math, masquerading as cognition.

---

### Conclusion

By mastering these fundamental principles, you move from being a user of
technology to a creator. You understand that there is no magic—only highly
organized complexity built layer upon layer, starting from a simple electrical
switch.
