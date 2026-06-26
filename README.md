# Computer Science: A 4-Year First-Principles Curriculum

Welcome to your complete 4-year Computer Science journey, concentrated into a
single, comprehensive guide. Whether you have zero prior knowledge of computers
or you're looking to solidify your foundation, this curriculum is built for you.

Our core philosophy: **First Principles**. We will break down every concept to
its absolute foundation. You won't just learn *how* things work; you will
intuitively understand *why* they work, starting from the simplest building
blocks of reality.

---

## 📅 Year 1: The Foundations of Computing

In our first year, we strip away the magic of computers. A computer is just
rocks (silicon) tricked into thinking with lightning (electricity). We will
understand exactly how that happens.

### Semester 1: The Physical World to the Digital Mind

#### Course 101: Electricity and Logic (The Absolute Beginning)

- **The Concept:** Computers run on electricity. How do we use electricity to
  mean something?
- **First Principles:** We explore the concept of a switch. A switch can be ON
  (1) or OFF (0). By combining these simple switches (transistors) in clever
  ways, we create logic gates (AND, OR, NOT). These gates are the atomic units
  of digital thought. If you can understand a light switch, you can understand a
  logic gate.

#### Course 102: Hardware and The Processor (The Brain)

- **The Concept:** How do we turn logic gates into a machine that can "do math"?
- **First Principles:** We build an ALU (Arithmetic Logic Unit) from logic
  gates. This lets us add numbers. Then, we introduce a "clock"—a regular pulse
  of electricity—that tells the processor when to take the next step. This is
  the heartbeat of a computer. We learn how instructions are just patterns of 1s
  and 0s that tell the processor which logic gates to use.

#### Course 103: Memory (The Scratchpad)

- **The Concept:** How does a computer remember things?
- **First Principles:** Memory is just a massive grid of tiny boxes, where each
  box can hold a 1 or a 0. We explore RAM (Random Access Memory), which is like
  the computer's short-term workspace. We learn about "addresses"—just like a
  house has a street address, every piece of data has a location in memory. When
  the processor needs data, it asks memory for the contents at a specific
  address.

### Semester 2: Bridging the Machine and the Human

#### Course 104: Human Interfaces (Input and Output)

- **The Concept:** How do we put information into the computer, and how does it
  give it back?
- **First Principles:**
  - **Keyboards & Mice:** When you press a key, it completes an electrical
    circuit, sending a specific pattern of 1s and 0s to the processor.
  - **Monitors:** A screen is just millions of tiny lightbulbs (pixels) arranged
    in a grid. Each pixel is made of red, green, and blue lights. The computer
    sends instructions (using memory) telling the monitor exactly how bright
    each tiny lightbulb should be to draw a picture.

#### Course 105: The Operating System (The Manager)

- **The Concept:** If multiple programs want to use the processor and memory at
  the same time, who is in charge?
- **First Principles:** The Operating System (OS) is just a special, highly
  privileged program. We learn about the "process"—a program in execution. The
  OS tricks you into thinking multiple programs are running at once by switching
  between them millions of times a second (context switching). It acts as a
  referee, ensuring no program overwrites another program's memory.

---

## 📅 Year 2: Structuring Information and Logic

Now that we know how the physical machine operates, how do we efficiently
organize our thoughts and data so the machine can process them quickly?

### Semester 3: Data and Efficiency

#### Course 201: Data Structures (Organizing the Closet)

- **The Concept:** Data needs to be organized. If you throw clothes in a pile,
  it's hard to find a specific shirt. If you hang them up, it's easy. Data
  structures are ways to hang up our data in memory.
- **First Principles:**
  - **Arrays:** A continuous row of boxes in memory. Fast to access, hard to
    resize.
  - **Linked Lists:** Boxes scattered in memory, but each box contains the
    address of the next box (a treasure hunt).
  - **Trees & Graphs:** Organizing data hierarchically or based on
    relationships, like a family tree or a map of cities.

#### Course 202: Algorithms (The Recipes)

- **The Concept:** An algorithm is just a step-by-step recipe to solve a
  problem.
- **First Principles:** We explore how to sort things (like alphabetical order)
  and how to search for things efficiently. We learn Big-O notation, which is
  just a way of asking: "If the problem gets 10 times bigger, how much longer
  will the recipe take?"

### Semester 4: Making Code Robust

#### Course 203: Object-Oriented Programming & Abstraction

- **The Concept:** As programs get larger, they become too complex for a human
  mind to hold all at once.
- **First Principles:** We learn to group data and the actions that operate on
  that data into "objects". This hides the complex details (abstraction) so we
  can build massive programs like building blocks, without needing to know the
  molecular structure of the block itself.

#### Course 204: Databases (The Long-Term Vault)

- **The Concept:** How do we save data so it survives when the power turns off?
- **First Principles:** We move from RAM to hard drives (magnetic or solid-state
  storage). We explore Relational Databases (SQL), which organize data into
  tables (like spreadsheets) linked together, ensuring data is never lost or
  corrupted, even if a power outage happens in the middle of writing it.

---

## 📅 Year 3: The Connected World

A single computer is powerful. Millions of computers talking to each other
changed humanity.

### Semester 5: Networks and The Internet

#### Course 301: Computer Networks (The Postal System)

- **The Concept:** How does a picture on a server in Japan appear on your phone
  in New York?
- **First Principles:** We learn about Packets. A file is chopped up into tiny
  envelopes (packets) of 1s and 0s. Each envelope has a "To" and "From" address
  (IP Address). We explore Routers, which act like post offices, reading
  addresses and passing the envelope to the next post office until it reaches
  its destination.

#### Course 302: Protocols and Security

- **The Concept:** How do computers speak the same language, and how do we keep
  secrets safe?
- **First Principles:** We explore TCP (making sure all packets arrive in the
  right order) and HTTP (the language of the web). Then we dive into
  Cryptography: using math to scramble data so that only someone with the
  correct "key" can unscramble it, forming the basis of secure communication.

### Semester 6: Scaling Up

#### Course 303: System Design Fundamentals

- **The Concept:** What happens when 10 million people try to access a website
  at the exact same second?
- **First Principles:** A single computer will crash. We learn how to distribute
  the workload. We explore concepts like Load Balancers (a traffic cop directing
  users to different servers) and Caching (keeping frequently asked questions
  written on a chalkboard so we don't have to look them up in the vault every
  time).

---

## 📅 Year 4: The Cutting Edge

With a solid foundation in how computers work, organize data, and communicate,
we explore advanced frontiers.

### Semester 7: Advanced Architectures

#### Course 401: Distributed Systems

- **The Concept:** How do we make hundreds of computers act like one giant,
  unkillable machine?
- **First Principles:** We look at consensus. If you have 5 servers and 2 of
  them break or disagree on what data they have, how does the system decide what
  the "truth" is? We explore algorithms that allow systems to self-heal and
  agree on the state of the world without a single master in charge.

#### Course 402: Compilers and Language Theory

- **The Concept:** How does human-readable code (like Python or C++) actually
  become the 1s and 0s the processor needs?
- **First Principles:** We build a Compiler. It reads text, understands the
  grammar (just like English grammar), and translates the abstract concepts
  ("print this word") into the exact sequence of logic gate activations required
  by the physical hardware.

### Semester 8: Artificial Intelligence and the Future

#### Course 403: Artificial Intelligence and Machine Learning

- **The Concept:** Instead of giving a computer a recipe (algorithm), can we
  give it a bunch of examples and let it figure out the recipe itself?
- **First Principles:** We start with basic statistics and probability. We
  explore Neural Networks, loosely inspired by the human brain. We learn that AI
  is fundamentally just complex math (calculus and linear algebra) finding
  patterns in massive amounts of data. It isn't magic; it is pattern recognition
  scaled to billions of parameters.

#### Course 404: The Capstone / Real-World Software Engineering

- **The Concept:** Building software in teams for the real world.
- **First Principles:** We cover version control (Git), testing (ensuring your
  code does what it claims), and deployment. The culmination of your knowledge
  applied to a large-scale project.

---

> **Note:** This curriculum is designed to be a living document. As technology
> evolves, so will these explanations. The fundamental principles, however, will
> always remain the bedrock of our understanding.
