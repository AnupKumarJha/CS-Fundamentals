# Comprehensive Computer Science Curriculum

This document outlines a 4-year Computer Science curriculum. The core principle
is to develop a first-principles understanding of computers, starting from
absolute hardware basics and progressing to advanced software systems. Every
concept is broken down to its foundation, making it accessible even if you have
zero prior knowledge of computers.

## Year 1: Foundations of Computing

### Year 1: Semester 1

#### Course 1: Introduction to Hardware and Human Interfaces

**Overview:** Before writing code, we must understand what a computer actually
is and how we interact with it. We start by exploring the physical components.

**Key Concepts:**

- **The Monitor:** How a screen displays images using tiny dots called pixels,
  and how colors are created using Red, Green, and Blue light.
- **Human Interfaces:** How keyboards and mice send electrical signals to the
  computer to represent our keystrokes and movements.
- **The Motherboard:** The central hub connecting all parts.
- **Electricity and Logic:** How computers use electricity (on and off states)
  to represent information (1s and 0s, or binary).

#### Course 2: Processors and Memory (The Brain and the Desk)

**Overview:** We dive deeper into how computers process and store information.

**Key Concepts:**

- **Central Processing Unit (CPU):** The "brain" of the computer that performs
  basic arithmetic and logic operations.
- **Random Access Memory (RAM):** The computer's "workspace" or "desk". It is
  fast, temporary storage for currently running programs.
- **Storage Drives:** Hard drives and Solid State Drives (SSDs), representing
  long-term storage like a filing cabinet.
- **The Fetch-Execute Cycle:** How the CPU retrieves instructions from memory
  and acts on them step by step.

### Year 1: Semester 2

#### Course 1: The Operating System (The Manager)

**Overview:** Hardware alone cannot do much. The Operating System (OS) manages
the hardware and provides a platform for software.

**Key Concepts:**

- **What is an OS?** The middleman between the hardware and the software
  applications (like Windows, macOS, or Linux).
- **Processes:** A program in execution. How the OS manages multiple programs
  running seemingly at the same time by quickly switching between them.
- **File Systems:** How the OS organizes data on the storage drive into folders
  and files, making it easy to find and use.
- **Memory Management:** How the OS allocates RAM to different processes without
  them interfering with each other.

#### Course 2: Introduction to Programming Logic

**Overview:** Now that we understand the machine, we learn how to give it
custom instructions using a programming language.

**Key Concepts:**

- **Variables:** Storing temporary data in memory under a named label.
- **Control Flow:** Making decisions in code using "if/then" logic.
- **Loops:** Repeating a set of instructions until a condition is met.
- **Functions:** Grouping instructions together into reusable blocks.

## Year 2: Data, Algorithms, and Architecture

### Year 2: Semester 1

#### Course 1: Data Structures

**Overview:** How we organize data in memory matters immensely. Data structures
are specialized formats for organizing and storing data.

**Key Concepts:**

- **Arrays:** Storing items sequentially in memory, like a row of mailboxes.
- **Linked Lists:** Storing items in disparate memory locations, connected by
  pointers (directions to the next item).
- **Stacks and Queues:** specialized lists operating on "Last-In, First-Out"
  (like a stack of plates) or "First-In, First-Out" (like a line at a store)
  principles.
- **Trees and Graphs:** Organizing data hierarchically or relationally.

#### Course 2: Algorithms

**Overview:** Algorithms are step-by-step recipes for solving specific
computational problems efficiently.

**Key Concepts:**

- **Sorting:** Organizing disorganized data into a specific order.
- **Searching:** Finding specific data within a larger dataset quickly.
- **Time Complexity (Big O Notation):** A way to measure how the time an
  algorithm takes to run grows as the amount of data grows.
- **Recursion:** A technique where a function calls itself to solve smaller
  pieces of a larger problem.

### Year 2: Semester 2

#### Course 1: Computer Networks

**Overview:** How computers talk to each other across the world.

**Key Concepts:**

- **The Internet:** A massive network of interconnected networks.
- **IP Addresses:** The unique identifying number assigned to every device on
  a network, similar to a home mailing address.
- **Packets:** How large files are broken down into small chunks to travel
  across the network and are reassembled at the destination.
- **Protocols (TCP/IP, HTTP):** The agreed-upon rules computers use to
  understand each other's messages.

#### Course 2: Databases

**Overview:** How to safely, reliably, and efficiently store massive amounts
of structured data.

**Key Concepts:**

- **Relational Databases:** Storing data in tables with rows and columns,
  similar to spreadsheets.
- **SQL (Structured Query Language):** The language used to ask the database
  questions and manipulate its data.
- **Transactions:** Ensuring data modifications happen completely or not at all,
  preventing partial updates during a failure.
- **Indexing:** Creating a table of contents for the database to drastically
  speed up search operations.

## Year 3: Advanced Systems and Software Engineering

### Year 3: Semester 1

#### Course 1: Web Development and Application Architecture

**Overview:** Building interfaces and applications that humans can interact
with over the internet.

**Key Concepts:**

- **The Client-Server Model:** How your browser (client) requests data from a
  remote computer (server).
- **Frontend Basics (HTML/CSS/JS):** The structure, styling, and interactivity
  of a web page.
- **Backend APIs:** The server-side logic that processes requests, talks to the
  database, and sends data back to the client.
- **State Management:** Keeping track of user data as they navigate through an
  application.

#### Course 2: Advanced Operating Systems

**Overview:** Deeper dive into OS mechanics and concurrency.

**Key Concepts:**

- **Threads:** Lighter-weight processes that share memory space, allowing a
  single program to do multiple things at once.
- **Concurrency vs Parallelism:** The difference between juggling tasks and
  actually executing tasks simultaneously on multiple CPU cores.
- **Deadlocks:** A situation where two programs are stuck waiting for each
  other indefinitely.
- **Virtualization:** Running an entire virtual computer inside a physical
  computer.

### Year 3: Semester 2

#### Course 1: System Design and Scalability

**Overview:** Designing systems that can handle millions of users without
crashing.

**Key Concepts:**

- **Vertical vs Horizontal Scaling:** Upgrading a single computer versus adding
  more computers to share the load.
- **Load Balancing:** A traffic cop that distributes incoming requests evenly
  across multiple servers.
- **Caching:** Storing frequently accessed data in very fast memory to avoid
  recalculating or re-fetching it from the database.
- **Microservices:** Breaking down a giant application into smaller, independent
  services that communicate with each other.

#### Course 2: Security and Cryptography

**Overview:** Protecting data and systems from malicious actors.

**Key Concepts:**

- **Encryption:** Scrambling data so that only authorized parties with the key
  can read it.
- **Hashing:** A one-way mathematical function that turns data into a fixed
  string of characters, useful for securely storing passwords.
- **Authentication and Authorization:** Proving who you are and checking what
  you are allowed to do.
- **Common Vulnerabilities:** Understanding common attacks like SQL injection
  and how to prevent them.

## Year 4: Specializations and Emerging Technologies

### Year 4: Semester 1

#### Course 1: Distributed Systems

**Overview:** Coordinating multiple computers to act as a single, coherent
system.

**Key Concepts:**

- **Consensus:** How multiple computers agree on the state of the data, even if
  some computers fail.
- **Replication:** Copying data across multiple servers so that if one dies, the
  data is not lost.
- **Partitioning:** Splitting a massive database into smaller chunks stored on
  different servers.
- **Eventual Consistency:** Accepting that data copies might be temporarily out
  of sync to achieve higher performance.

#### Course 2: Artificial Intelligence and Machine Learning

**Overview:** Teaching computers to learn from data without being explicitly
programmed.

**Key Concepts:**

- **Supervised Learning:** Training models using labeled data, like showing a
  computer thousands of images of cats to teach it what a cat looks like.
- **Neural Networks:** Algorithms inspired by the human brain, designed to
  recognize patterns.
- **Natural Language Processing:** Enabling computers to understand and generate
  human language.
- **Model Evaluation:** Measuring how accurate and reliable an AI model is.

### Year 4: Semester 2

#### Course 1: Cloud Computing and Infrastructure

**Overview:** Renting computing resources over the internet instead of
owning and maintaining physical servers.

**Key Concepts:**

- **Infrastructure as a Service (IaaS):** Renting virtual machines and storage
  from providers like AWS or Google Cloud.
- **Containers (Docker):** Packaging an application and all its dependencies
  into a single, portable unit that runs consistently everywhere.
- **Orchestration (Kubernetes):** Managing thousands of containers
  automatically, ensuring they are running and scaling as needed.
- **Serverless:** Writing code without worrying about the underlying servers,
  paying only for the exact compute time used.

#### Course 2: Capstone Project

**Overview:** Applying all four years of knowledge to build a comprehensive,
end-to-end system.

**Key Concepts:**

- **Problem Definition:** Identifying a real-world problem to solve.
- **Architecture Design:** Planning the system components, data flow, and
  technology stack.
- **Implementation:** Writing the code for the frontend, backend, and
  infrastructure.
- **Deployment and Monitoring:** Pushing the application to the internet and
  ensuring it remains healthy and functional.
