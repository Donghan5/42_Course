# Donghan's 42 Paris Curriculum

Index of my work at 42 Paris: the Common Core with its evaluation scores, followed by projects grouped by area.
Common Core sources are in the `circle0` to `circle6` folders of this repository.

- [Common Core](#common-core)
- [Systems Programming](#systems-programming)
- [Networking and Infrastructure](#networking-and-infrastructure)
- [Artificial Intelligence](#artificial-intelligence)
- [Security](#security)

---

## Common Core

### Piscine
#### C Piscine (C00 - C09 folders)
- **Description**: C Piscine (the selection of 42) / 2 exercises with shell basics

---

### C_Piscine_Reloaded
#### ex00 - ex27 - Score: 100/100
- **Description**: Before libft in the common course, a review of all piscine material
---

### Circle 0
#### 📚 **libft** — Score: 120/100 (reason of file naming)
- **Description**: Created my own C library, implementing functions such as those in `<stdlib.h>`

---

### Circle 1
#### 🖨️ **ft_printf** — Score: 100/100
- **Description**: Recreated the `printf` function in C with various format specifiers.

#### 📜 **get_next_line** — Score: 125/100
- **Description**: Built a function to read files line by line using static variables.

#### 🖥️ **BornToBeRoot** — Score: 100/100
- **Description**: Gained hands-on experience with virtual machines and basic system administration.

---

### Circle 2
#### 🔄 **push_swap** — Score: 86/100
- **Description**: Developed a sorting algorithm, focusing on optimizing operation counts.

#### 📡 **minitalk** — Score: 125/100
- **Description**: Learned inter-process communication using signals.

#### 🎮 **so_long** — Score: 100/100
- **Description**: Created a simple 2D game using the `mlx` graphics library.

#### 🔗 **pipex** — Status: Not yet evaluated
- **Description**: Built a command-line utility to simulate shell piping.

#### **EXAM_RANK_02** — Score: 100/100 (basic c algorithm)

---

### Circle 3
#### 🧠 **philosophers** — Score: 100/100
- **Description**: Gained understanding of concurrency, implementing threading with mutexes and semaphores.

#### 🐚 **minishell** — Score: 116/100
- **Description**: Built a custom shell in collaboration with **pzinurov**, implementing a functional shell interpreter.

#### **EXAM_RANK_03** — Score: 100/100 (implement GNL or ft_printf)

---

### Circle 4
#### 🌐 **NetPractice** — Score: 100/100
- **Description**: Learning networking fundamentals, including IP addressing and routing.

#### 💻 **CPP Modules(CPP00 ~ CPP04)** — FINISH
- **Description**: Building foundational knowledge in C++ and object-oriented programming.
- **CPP00**: Start the basic of C++ **(Passed with 100/100)**
- **CPP01**: Memory allocate with new **(Passed with 100/100)**.
- **CPP02**: Treatment fixed value in C++ **(Passed with 100/100)** --> note: for the bsp I will add verification case area == 0
- **CPP03**: The inheritance of C++ **(Passed with 100/100)**
- **CPP04**: The polymorphism **(Passed with 96/100)** --> note: virtual pure was just one, it resolved

#### 🪙 **MiniRT** - Score: 120/100 (4 bonus)
- **Description**: Learning 3D design by using with `mlx library` and ray tracing ( collaboration with **pzinurov** )

#### **EXAM_RANK_04** - Score: 100/100 (Microshell)
---

### Circle 5

#### 💻 **CPP Modules(CPP05 ~ CPP09)** — FINISH
- **Description**: Building foundational knowledge in C++ and object-oriented programming.
- **CPP05**: This module is designed to help you understand Try/Catch and Exceptions in CPP. **(Passed with: 100/100)**
- **CPP06**: This module is designed to help you understand the different casts in CPP. **(Passed with 100/100)**
- **CPP07**: This module is designed to help you understand Templates in CPP. **(Passed with: 100/100)**
- **CPP08**: This module is designed to help you understand templated containers, iterators and algorithms in CPP. **(Passed with: 100/100)**
- **CPP09**: This module is designed to help you understand the containers in CPP. **(Passed with: 100/100)**

#### 🌐 **webserv** - Pass: 125/100 (Collaboration with pzinurov)
- **Description**: This project is here to make you write your own HTTP server. You will be able to test it with a real browser. HTTP is one of the most used protocol on internet. Knowing its arcane will be useful, even if you won't be working on a website.

#### 🐬 **Inception** — Pass: 100/100 (note: need optimization, speed is too low)
- **Description**: This project aims to broaden your knowledge of system administration by using Docker.
                   You will virtualize several Docker images, creating them in your new personal virtual machine.

#### **EXAM_RANK_05** - Pass: 100/100 (Basic c++ algorithm with polymorphism)
---

### Circle 6

#### 💻 **ft_transcendence** - 125/100
- **Description**: The last project of the common course 42.
                   This project is centered around the design, development, and organization of a full-stack web application.

#### **EXAM_RANK_06** - Pass: 100/100 (Implement mini server in C)

---

## Systems Programming

| Project | Summary |
|---|---|
| [malloc](https://github.com/Donghan5/malloc) | Dynamic memory allocator over `mmap` |
| [nm](https://github.com/Donghan5/nm) | ELF symbol table reader |
| [lem-ipc](https://github.com/Donghan5/lem-ipc) | Multi-process game over System V IPC |
| [libasm](https://github.com/Donghan5/libasm) | libc functions in x86-64 assembly |

Common Core: [minishell](circle3/minishell), [philosophers](circle3/philosophers), [minitalk](circle2/minitalk).

## Networking and Infrastructure

| Project | Summary |
|---|---|
| [ft_lgtm](https://github.com/Donghan5/ft_lgtm) | WebAssembly code playground with OpenTelemetry and the LGTM stack on K3s |
| [badass](https://github.com/Donghan5/badass) | VXLAN and BGP EVPN in GNS3 |
| [inception-of-things](https://github.com/Donghan5/inception-of-things) | K3s, K3d and Argo CD |
| [cloud-1](https://github.com/Donghan5/cloud-1) | Ansible deployment of a containerized web stack |

Common Core: [webserv](circle5/webserv), [Inception](circle5/Inception), [NetPractice](circle4/NetPractice).

## Artificial Intelligence

| Project | Summary |
|---|---|
| [ft_linear_regression](https://github.com/Donghan5/ft_linear_regression) | Linear regression with gradient descent |
| [multilayer_perceptron](https://github.com/Donghan5/multilayer_perceptron) | Neural network written with NumPy |
| [total-perspective-vortex](https://github.com/Donghan5/total-perspective-vortex) | EEG motor-task classification with CSP and LDA |

## Security

| Project | Summary |
|---|---|
| [snow-crash](https://github.com/Donghan5/snow-crash) | Introductory Linux and web security challenges (score: 125/100) |
| [rainfall](https://github.com/Donghan5/rainfall) | Binary exploitation: overflows, format strings, GOT overwrites |
| [override](https://github.com/Donghan5/override) | Reverse engineering and binary exploitation |

---

This README captures my technical growth and the milestones (Following 42 Common course)
I’ve achieved throughout my journey. Each project has brought new challenges,
enhancing my problem-solving skills and deepening my understanding of software development.

