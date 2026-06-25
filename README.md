# 🎓 The 4-Year First-Principles Computer Science Curriculum

Welcome to the **First-Principles Computer Science Curriculum**. This document condenses a 4-year undergraduate Computer Science degree (equivalent to MIT or Stanford) into a single, continuously updated README.

**Our Core Philosophy:**
Anyone, regardless of background, can learn computer science if it is explained from the ground up. We rely on **first principles**: breaking every concept down to its absolute most fundamental truth before building up to complexity. No magic, no black boxes—just intuitive understanding of how things actually work, starting from basic electricity.

---

## 📅 Year 1: The Physical Realm & First Instructions (Foundations)

In Year 1, we answer the most basic question: _What actually happens inside the metal and plastic box?_ We strip away the software and look at the physical reality of a computer.

### Semester 1: Hardware & The Physical Machine

#### Course 101: What is a Computer? (Electricity and Switches)

- **The First Principle:** Computers are just billions of microscopic switches.
- **Intuitive Understanding:** Imagine a light switch. It can be ON (1) or OFF (0). By combining multiple switches, we can represent more complex states. A computer is essentially a massive, highly organized collection of these tiny electronic switches (transistors). Everything a computer does is just turning these switches on and off very quickly.

#### Course 102: The Brain & Memory (CPU & RAM)

- **The First Principle:** Logic is physical. Memory is a saved physical state.
- **Intuitive Understanding:**
  - **CPU (The Brain):** By wiring switches together in specific patterns (logic gates), we can make them perform math (e.g., if switch A and switch B are both ON, turn on switch C). This is how a CPU processes information.
  - **RAM (The Short-term Memory):** Think of a grid of tiny buckets that can hold an electrical charge. A charged bucket is a '1', an empty bucket is a '0'. The CPU looks at these buckets to remember what it was doing. When the power goes out, the buckets empty (RAM is volatile).

#### Course 103: Human Interfaces (Inputs & Outputs)

- **The First Principle:** Translating human actions into electricity, and electricity into human senses.
- **Intuitive Understanding:**
  - **Keyboard:** Pressing a key physically closes a tiny electrical circuit, sending a unique pattern of electricity to the CPU.
  - **Monitor:** Your screen is a grid of millions of tiny lightbulbs (pixels). Each bulb has three colors: Red, Green, and Blue (RGB). The computer sends electrical signals to tell each bulb exactly how bright to shine. By mixing these three colors at different brightness levels, we see complex images.

#### Course 104: The Organizer (Introduction to Operating Systems)

- **The First Principle:** We need a master program to share the hardware fairly.
- **Intuitive Understanding:** If two programs want to use the monitor at the same time, it would be chaos. The Operating System (OS) is the "manager." It talks directly to the hardware and tells programs when it's their turn to use the CPU, memory, or screen. A **process** is simply a program that the OS has loaded into memory and is currently executing step-by-step.

### Semester 2: Speaking to the Machine (Software First Principles)

#### Course 105: Basic Instructions (Machine Code to Assembly)

- **The First Principle:** The CPU only understands electrical pulses (1s and 0s), but humans need words.
- **Intuitive Understanding:** `10110000 01100001` might tell the CPU to move a number into memory. That's hard to read. We invented "Assembly Language"—short words like `MOV` or `ADD`—that map directly to those 1s and 0s.

#### Course 106: The Translator (Compilers & High-Level Languages)

- **The First Principle:** We write in English-like syntax, and a translator program turns it into 1s and 0s.
- **Intuitive Understanding:** A compiler is a program that reads your human-readable code (like Python or C) and translates it down to Assembly, which is then translated into the 1s and 0s the hardware switches can actually execute.

#### Course 107: Problem Solving (Introduction to Algorithms)

- **The First Principle:** An algorithm is just a step-by-step recipe.
- **Intuitive Understanding:** If you want to sort a deck of cards, you might look through them one by one to find the smallest, put it in a new pile, and repeat. That step-by-step logic is an algorithm. Computers just do it millions of times faster.

#### Course 108: Information Storage (Variables & Basic Data Types)

- **The First Principle:** Everything is a number in memory.
- **Intuitive Understanding:** How does a computer store the letter 'A'? We just agree on a secret code (like ASCII or Unicode) where the number 65 represents 'A'. When the computer sees 65 in a specific context, it draws an 'A' on the screen. A variable is just a human-readable nickname for a specific bucket of memory.

---

## 📅 Year 2: Core Computer Science (Organizing & Connecting)

Now that we know how a computer processes and stores basic information, how do we handle _massive_ amounts of data, and how do we connect computers together?

### Semester 3: Organizing Information (Data Structures & Algorithms)

#### Course 201: Storing Sequences (Arrays & Linked Lists)

- **The First Principle:** Data must be physically arranged in memory buckets.
- **Intuitive Understanding:**
  - **Array:** Renting a continuous block of memory buckets side-by-side. It's fast to find bucket #5, but hard to make the block bigger later.
  - **Linked List:** Scattered memory buckets. Each bucket holds data _and_ a note saying where the next bucket is located. Easy to add more, but you have to follow the trail from the beginning to find the 5th bucket.

#### Course 202: Hierarchies and Networks (Trees & Graphs)

- **The First Principle:** Real-world data is rarely a straight line.
- **Intuitive Understanding:** A **Tree** organizes data like a family tree (a root splitting into branches). It's incredibly fast for searching. A **Graph** is like a map of cities connected by roads. We use graphs to figure out the fastest route on Google Maps.

#### Course 203: Efficiency (Time & Space Complexity / Big O)

- **The First Principle:** How does our recipe scale when we go from 10 items to 10 billion items?
- **Intuitive Understanding:** If it takes 1 second to search 10 items, will it take 10 seconds for 100 items, or 100 seconds? Big O notation is just a way to describe how much slower a program gets as the amount of data grows.

### Semester 4: Connecting the Dots (Networking & Databases)

#### Course 204: Talking to Other Machines (Computer Networks)

- **The First Principle:** A network is just sending electrical or light pulses across a long wire to another computer.
- **Intuitive Understanding:** An IP address is like a home address. A packet is like an envelope. When you visit a website, your computer sends an envelope of data over physical cables (or wifi radio waves) to a server's address, asking it to send the website's files back in return envelopes.

#### Course 205: Permanent Memory (Storage & Databases)

- **The First Principle:** RAM empties when the power goes off. We need a way to physically etch data permanently.
- **Intuitive Understanding:** Hard drives store data by flipping tiny magnetic fields on a spinning metal disk. Solid State Drives (SSDs) trap electrons in tiny cages so they stay even without power. A database is just a highly organized program running on top of this permanent storage.

#### Course 206: Relational Databases (SQL)

- **The First Principle:** Structuring permanent data logically so it can be queried instantly.
- **Intuitive Understanding:** Think of a relational database exactly like an Excel spreadsheet. You have rows and columns. We link spreadsheets together (e.g., matching a User ID in the 'Users' sheet to a User ID in the 'Orders' sheet) to organize massive amounts of information efficiently.

---

## 📅 Year 3: Advanced Systems (Scale, Security, & Intelligence)

One computer is powerful, but modern tech requires thousands of computers working flawlessly together, securely, and smartly.

### Semester 5: Building Big Things (System Design & Advanced OS)

#### Course 301: Managing Chaos (Advanced Operating Systems)

- **The First Principle:** The OS creates the illusion of infinite resources.
- **Intuitive Understanding:** Your computer has one CPU, but you are running Spotify, Chrome, and Word at the same time. The OS uses **Context Switching**: it gives the CPU to Spotify for 1 millisecond, then Chrome for 1 millisecond. It happens so fast that human eyes think they are running simultaneously. **Virtual Memory** tricks programs into thinking they have more RAM than physically exists by temporarily hiding unused data on the hard drive.

#### Course 302: Designing for Scale (System Design)

- **The First Principle:** When one computer is completely maxed out, you must buy a second computer.
- **Intuitive Understanding:** If millions of people visit your website, a single server will catch fire. System design is the art of **Load Balancing**: putting a traffic cop in front of 100 servers to distribute the incoming envelopes (requests) evenly so no single computer gets overwhelmed.

### Semester 6: Intelligence and Security

#### Course 303: Learning Machines (Intro to AI & Machine Learning)

- **The First Principle:** Instead of giving a computer a recipe (algorithm), we give it examples, and it figures out the recipe itself using statistics.
- **Intuitive Understanding:** To teach a computer what an apple is, we don't write "if it's red and round". We show it 10,000 pictures of apples and 10,000 pictures of random things. By tweaking internal math equations (Neural Networks), the computer gradually adjusts its filters until it can successfully guess the pattern of an "apple."

#### Course 304: Locking the Doors (Computer Security & Cryptography)

- **The First Principle:** Security is just turning data into a mathematically unsolvable puzzle for anyone except the intended recipient.
- **Intuitive Understanding:** When you send a password, you don't send the text. You scramble it using math. It is practically impossible to unscramble it unless you hold the specific "key" (another massive number) that reverses the math.

---

## 📅 Year 4: Cutting-Edge & Practical Applications

Applying everything we've learned to how modern massive-scale technology actually functions in the real world today.

### Semester 7: The Modern Web & Cloud

#### Course 401: The Cloud (Distributed Systems)

- **The First Principle:** "The Cloud" is just someone else's massive warehouse of computers.
- **Intuitive Understanding:** Amazon, Google, and Microsoft built massive buildings full of millions of servers. They wrote software that lets you rent a tiny fraction of a single server's CPU and RAM over the internet. You don't have to buy the physical hardware anymore.

#### Course 402: The Global Brain (Internet Architecture & APIs)

- **The First Principle:** Programs need a standardized language to talk to other programs.
- **Intuitive Understanding:** An API (Application Programming Interface) is like a restaurant menu. Your computer is the customer, the server is the kitchen. The API menu tells you exactly what data you can order (e.g., "Give me the weather in New York") and what the server will hand back to you.

### Semester 8: Specializations & The Future

#### Course 403: Quantum & Future Computing

- **The First Principle:** Moving beyond binary 1s and 0s.
- **Intuitive Understanding:** Traditional switches are strictly 1 or 0. Quantum computers use quantum physics (qubits) to be 1, 0, or _both at the same time_ until you measure them. This allows them to calculate millions of possibilities instantly, instead of one by one.

#### Course 404: The Capstone - Tracing a Single Click

- **The First Principle:** The ultimate summary of the 4-year curriculum. Let's trace a mouse click.
- **Intuitive Understanding:**
  1. Your finger presses the physical mouse button, closing an electrical circuit.
  2. The hardware sends an interrupt to the OS.
  3. The OS passes the event to your web browser.
  4. The browser looks up the IP address of a website and sends a request over the network.
  5. The packet travels through physical cables under the ocean to a massive cloud data center.
  6. A load balancer catches the packet and hands it to an available server.
  7. The server queries a database stored on a physical hard drive.
  8. The data is packaged and sent all the way back over the network.
  9. Your CPU processes the incoming data.
  10. The GPU alters the electrical signals sent to your monitor to change the colors of the RGB pixels, displaying the new page.

---

_This is a living document. The fundamentals of Computer Science do not change, but our understanding and teaching methods can always be improved to be more intuitive. First principles forever._
