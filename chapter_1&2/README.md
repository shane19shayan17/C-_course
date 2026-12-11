<a id="top"></a>

<div align="center">

<img src="assets/banner-intro.svg" alt="Chapters 1 and 2: Meet Programming and C++" width="100%">

<br><br>

![Chapters](https://img.shields.io/badge/Chapters-1%20%26%202-8b5cf6?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Absolute%20Beginner-2ea44f?style=for-the-badge)
![Language](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Editor](https://img.shields.io/badge/Editor-VS%20Code-007ACC?style=for-the-badge)

**Chapter 1:** [Programming](#ch1) · **Chapter 2:** [C++](#ch2) · [Setup guide](#setup)

</div>

---

## 🧭 How to Use These Chapters

These two chapters contain **no coding exercises**. Their job is to give you the *map* before the *journey*: what programming is, why it still matters in the age of AI, why we start with C++, and how to prepare your computer.

| Chapter | Question it answers | Sections |
|:-:|---|---|
| **1** | What is programming, and is it worth learning today? | [1.1](#s11) to [1.7](#s17) |
| **2** | What is C++, and why do we begin with it? | [2.1](#s21) to [2.7](#s27) |

> [!TIP]
> Read with a notebook. Each section ends with something to **remember**. The self-check questions at the end of each chapter hide their answers, so try them first.

## 🗂️ Contents

<table>
<tr><td valign="top" width="50%">

**📘 Chapter 1: Programming**
1. [What is programming?](#s11)
2. [Where is programming applied?](#s12)
3. [Types of programming languages](#s13)
4. [How code talks to the computer](#s14)
5. [Is it still worth learning with AI?](#s15)
6. [Why, where and when do we program?](#s16)
7. [Programming in the age of AI](#s17)

</td><td valign="top" width="50%">

**📗 Chapter 2: C++**
1. [What is C++?](#s21)
2. [The abilities that set C++ apart](#s22)
3. [Where C++ is used](#s23)
4. [C++ in the AI era](#s24)
5. [Why we learn C++ first](#s25)
6. [Prerequisites](#s26)
7. [Installing g++ and VS Code, step by step](#s27)

</td></tr>
</table>

---

<a id="ch1"></a>

# 📘 Chapter 1: Programming

<a id="s11"></a>

## 1.1 What is Programming? The Bridge Between Us and the Computer

A computer is extremely fast but has **no common sense**. It does exactly what it is told, nothing more and nothing less. It understands only electrical signals: voltage present (`1`) or absent (`0`). You think in ideas and words. **Programming is the act of translating your ideas into instructions precise enough for a machine to carry out.**

```mermaid
flowchart LR
    H["🧠 Human<br/>ideas, goals, words"] -- "writes code" --> P["📄 Program<br/>precise instructions"]
    P -- "translated by a compiler or interpreter" --> M["⚙️ Computer<br/>0s and 1s, electricity"]
    M -- "results" --> H
```

### 🍵 An everyday analogy: the recipe

A **program** is like a recipe, the **computer** is a very obedient but literal cook, and the **programmer** is the recipe writer.

| Recipe world | Programming world |
|---|---|
| "Make tea" (the goal) | The problem to solve |
| Boil water, add leaf, wait 4 minutes | The **algorithm**: ordered steps |
| Written in a language the cook understands | Code in a **programming language** |
| "Wait 4 minutes" (a number matters) | A **variable** or constant |
| "If the water is not boiling, keep heating" | A **condition** and a **loop** |
| A cook who follows it blindly | The computer, which never guesses what you meant |

### 🔌 Same idea in an electrical-engineering world

Imagine a circuit that protects a motor. In words: *"If the temperature is above 80 °C, switch the motor off."* In C++, that sentence becomes:

```cpp
if (temperature > 80.0) {
    motorOn = false;
}
```

The idea is identical. Only the *language* changed, so that a machine can follow it.

> [!NOTE]
> **Algorithm vs. program.** An *algorithm* is the method, independent of any language ("check temperature, then decide"). A *program* is that algorithm written in a specific language the computer can run.

> [!IMPORTANT]
> **Remember:** programming is *problem solving* first and typing second. A language is only the tool.

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s12"></a>

## 1.2 Where is Programming Applied?

Programming is not one single activity. Different fields use different languages, because each language was shaped by the problems it was built to solve.

| # | Application | Language | Logo | Companies and products that use it |
|:-:|---|---|:-:|---|
| 1 | **Operating systems** (Linux, Windows, macOS kernels) | **C** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/c/c-original.svg" alt="c" width="40" height="40"> | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=white) ![Apple](https://img.shields.io/badge/Apple-000000?style=flat-square&logo=apple&logoColor=white) |
| 2 | **Mobile apps** (Android) | **Kotlin** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/kotlin/kotlin-original.svg" alt="kotlin" width="40" height="40"> | ![Google](https://img.shields.io/badge/Google-4285F4?style=flat-square&logo=google&logoColor=white) ![Uber](https://img.shields.io/badge/Uber-000000?style=flat-square&logo=uber&logoColor=white) ![Pinterest](https://img.shields.io/badge/Pinterest-BD081C?style=flat-square&logo=pinterest&logoColor=white) |
| 3 | **Websites: what you see** (front end) | **JavaScript** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/javascript/javascript-original.svg" alt="javascript" width="40" height="40"> | ![Meta](https://img.shields.io/badge/Meta-0866FF?style=flat-square&logo=meta&logoColor=white) ![Netflix](https://img.shields.io/badge/Netflix-E50914?style=flat-square&logo=netflix&logoColor=white) ![Airbnb](https://img.shields.io/badge/Airbnb-FF5A5F?style=flat-square&logo=airbnb&logoColor=white) |
| 4 | **Websites: servers and cloud** (back end) | **Go** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/go/go-original.svg" alt="go" width="40" height="40"> | ![Google](https://img.shields.io/badge/Google-4285F4?style=flat-square&logo=google&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) |
| 5 | **Controlling electrical systems, embedded devices and robots** | **C++** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/cplusplus/cplusplus-original.svg" alt="cplusplus" width="40" height="40"> | ![Bosch](https://img.shields.io/badge/Bosch-E20015?style=flat-square&logo=bosch&logoColor=white) ![Siemens](https://img.shields.io/badge/Siemens-009999?style=flat-square&logo=siemens&logoColor=white) ![Espressif](https://img.shields.io/badge/Espressif-E7352C?style=flat-square&logo=espressif&logoColor=white) |
| 6 | **Artificial intelligence and machine learning** | **Python** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/python/python-original.svg" alt="python" width="40" height="40"> | ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![NVIDIA](https://img.shields.io/badge/NVIDIA-76B900?style=flat-square&logo=nvidia&logoColor=white) ![Meta](https://img.shields.io/badge/Meta-0866FF?style=flat-square&logo=meta&logoColor=white) |
| 7 | **Games** | **C#** (Unity engine) | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/csharp/csharp-original.svg" alt="csharp" width="40" height="40"> | ![Unity](https://img.shields.io/badge/Unity-222C37?style=flat-square&logo=unity&logoColor=white) ![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white) |
| 8 | **Statistics and data science** | **R** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/r/r-original.svg" alt="r" width="40" height="40"> | ![Google](https://img.shields.io/badge/Google-4285F4?style=flat-square&logo=google&logoColor=white) ![Airbnb](https://img.shields.io/badge/Airbnb-FF5A5F?style=flat-square&logo=airbnb&logoColor=white) |
| 9 | **Large business systems** (banking, e-commerce) | **Java** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/java/java-original.svg" alt="java" width="40" height="40"> | ![Amazon](https://img.shields.io/badge/Amazon-FF9900?style=flat-square&logo=amazon&logoColor=white) ![Netflix](https://img.shields.io/badge/Netflix-E50914?style=flat-square&logo=netflix&logoColor=white) ![Spotify](https://img.shields.io/badge/Spotify-1DB954?style=flat-square&logo=spotify&logoColor=white) |
| 10 | **Digital hardware design** (FPGAs, chips) | **VHDL** | ![VHDL](https://img.shields.io/badge/VHDL-5B6B7F?style=flat-square) | ![Intel](https://img.shields.io/badge/Intel-0071C5?style=flat-square&logo=intel&logoColor=white) ![AMD](https://img.shields.io/badge/AMD-ED1C24?style=flat-square&logo=amd&logoColor=white) |

> [!NOTE]
> **Why only one language per row?** Real life is messier. Almost every field has several good languages. iOS apps use **Swift** ![Swift](https://cdn.simpleicons.org/swift/F05138), robotics uses both **C++** and **Python**, and engineers often reach for **MATLAB** for simulation. The table introduces *one representative* so you can connect a field with a name. Company lists show well-known examples, not complete lists.

### 🧩 Reading the table: three patterns

1. **Closer to hardware → older, lower-level languages** (C, C++). They give control and speed.
2. **Closer to people and quick results → higher-level languages** (Python, JavaScript). They give productivity.
3. **Your future job is probably two of these rows at once**, for example *embedded + AI* (an AI camera on a robot).

> [!TIP]
> As an electrical engineer, rows **5**, **6** and **10** are your home territory. This course starts with row **5**.

📚 **Sources:** [Python.org](https://www.python.org/) · [ROS](https://www.ros.org/) · [NVIDIA Robotics](https://www.nvidia.com/en-us/industries/robotics/) · [Stack Overflow Developer Survey](https://survey.stackoverflow.co/)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s13"></a>

## 1.3 Types of Programming Languages

Languages can be classified in **three independent ways**. A single language has one answer for each. For example, C++ is *mid-level*, *statically typed* and *compiled*.

```mermaid
flowchart TD
    L["Programming languages"] --> A["① Level<br/>how close to hardware?"]
    L --> B["② Typing<br/>when are types checked?"]
    L --> C["③ Execution<br/>how does code run?"]
    A --> A1["Low-level"] & A2["High-level"]
    B --> B1["Static"] & B2["Dynamic"]
    C --> C1["Compiled"] & C2["Interpreted"] & C3["Hybrid / JIT"]
```

### ① Low-level vs. high-level languages

*Level* measures **how close the language is to the machine** and how much work it hides from you.

| | 🔩 Low-level | 🏔️ High-level |
|---|---|---|
| **Idea** | You describe *how the hardware should work* | You describe *what you want done* |
| **Close to** | The processor and its registers | Human language and math |
| **Speed and control** | Maximum | Usually lower, but often enough |
| **Effort and risk** | Long code, easy to break things | Short code, safer |
| **Portability** | Tied to one processor family | Runs on many systems |
| **Example 1** | ![Assembly](https://img.shields.io/badge/Assembly-6E4C13?style=flat-square) | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/python/python-original.svg" alt="python" width="28" height="28"> **Python** |
| **Example 2** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/c/c-original.svg" alt="c" width="28" height="28"> **C** (often called low-level or "close to the metal") | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/javascript/javascript-original.svg" alt="javascript" width="28" height="28"> **JavaScript** |

The same task, "add 5 and 3", at three levels:

```text
Machine code (hex):   B8 05 00 00 00  83 C0 03        <- what the CPU reads
Assembly (x86-64):    mov eax, 5                        <- one instruction per line
                      add eax, 3
C++ / Python:         int result = 5 + 3;               <- one readable line
                      result = 5 + 3
```

> [!NOTE]
> The machine-code line is a simplified, hand-written illustration for x86-64. The exact bytes a compiler generates depend on the processor and settings.

> [!IMPORTANT]
> **Where does C++ sit?** C++ is usually called a **mid-level** language: it has high-level tools (classes, containers, templates) *and* low-level power (direct memory and hardware access). That is why it is both useful and a little harder.

### ② Static vs. dynamic typing

A **type** says what kind of data a variable holds (whole number, text, ...). The question is **when** the language checks types.

| | 🧱 Static typing | 🌊 Dynamic typing |
|---|---|---|
| **Types checked** | Before running (at compile time) | While running |
| **Variable type** | Fixed once declared | Can change any time |
| **Errors caught** | Early, before the program starts | Late, maybe only when that line runs |
| **Speed** | Usually faster | Usually slower |
| **Writing feel** | More typing, more safety | Less typing, more flexibility |
| **Example 1** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/cplusplus/cplusplus-original.svg" alt="cplusplus" width="28" height="28"> **C++** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/python/python-original.svg" alt="python" width="28" height="28"> **Python** |
| **Example 2** | <img src="https://cdn.simpleicons.org/rust/CE412B" alt="rust" width="28" height="28"> **Rust** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/javascript/javascript-original.svg" alt="javascript" width="28" height="28"> **JavaScript** |

```python
# Python (dynamic): allowed. The variable simply changes type.
x = 5
x = "five"
```

```cpp
// C++ (static): the compiler refuses before the program ever runs.
int x = 5;
x = "five";   // error: invalid conversion from 'const char*' to 'int'
```

> [!WARNING]
> **A classic dynamic-typing trap.** In Python `"5" + 3` crashes *only when that line runs*, maybe after hours of operation. In C++ the equivalent mistake is caught the moment you press build. For a motor controller, you want the second behaviour.

### ③ Compilers and interpreters

Your computer's processor cannot run source code directly. Something must translate it. **When** and **how** that translation happens gives three families:

| Family | How it works | Analogy | Example 1 | Example 2 |
|---|---|---|---|---|
| **Compiled** (ahead of time) | A **compiler** translates the *whole* program to machine code once. You then run the result | Translating a whole book, then printing it | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/cplusplus/cplusplus-original.svg" alt="cplusplus" width="28" height="28"> **C++** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/go/go-original.svg" alt="go" width="28" height="28"> **Go** |
| **Interpreted** | An **interpreter** reads and runs the code *line by line* every time | A live interpreter translating a speech as it is spoken | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/python/python-original.svg" alt="python" width="28" height="28"> **Python** | ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) **Bash scripts** |
| **Hybrid** (bytecode + JIT) | Compiled to an intermediate *bytecode*, then a virtual machine runs it and may compile hot parts while running (**JIT**, just-in-time) | Translating a book to a simple "universal" language, then reading it aloud quickly | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/java/java-original.svg" alt="java" width="28" height="28"> **Java** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/csharp/csharp-original.svg" alt="csharp" width="28" height="28"> **C#** |

```mermaid
flowchart LR
    subgraph C["Compiled (C++)"]
        direction LR
        c1[Source] --> c2[Compiler] --> c3[Machine code] --> c4[CPU runs it]
    end
    subgraph I["Interpreted (Python)"]
        direction LR
        i1[Source] --> i2[Interpreter reads and executes line by line] --> i3[CPU]
    end
    subgraph H["Hybrid (Java)"]
        direction LR
        h1[Source] --> h2[Bytecode] --> h3[Virtual machine + JIT] --> h4[CPU]
    end
```

> [!NOTE]
> The boundaries blur. The common Python implementation (CPython) first compiles your code to bytecode, then interprets it. *Compiled vs. interpreted is a property of an implementation, not only of a language.* Another related tool is the **transpiler**: TypeScript ![TypeScript](https://cdn.simpleicons.org/typescript/3178C6) is translated into JavaScript.

### 📋 Summary: where C++ stands

| Axis | C++ |
|---|---|
| Level | Mid-level |
| Typing | Static |
| Execution | Compiled to machine code |

📚 **Sources:** [cppreference: type system](https://en.cppreference.com/w/cpp/language/type) · [Python docs: the interpreter](https://docs.python.org/3/tutorial/interpreter.html) · [GeeksforGeeks: compiler vs interpreter](https://www.geeksforgeeks.org/difference-between-compiler-and-interpreter/)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s14"></a>

## 1.4 How Can Code Communicate with the Computer? From Text to 0s and 1s

Your source file is **just text**. The processor understands only binary instructions. Here is the full journey for a C++ program, which you will run yourself in the next chapter.

```mermaid
flowchart TD
    A["📄 main.cpp<br/>source code, plain text"] --> B["1. Preprocessor<br/>handles #include and #define"]
    B --> C["2. Compiler<br/>checks syntax and types, makes assembly"]
    C --> D["3. Assembler<br/>assembly to machine code, object file main.o"]
    D --> E["4. Linker<br/>joins main.o with library code"]
    E --> F["💾 Executable<br/>a file of 0s and 1s"]
    F --> G["5. Operating system loads it into RAM"]
    G --> H["6. CPU runs it:<br/>fetch, decode, execute"]
```

### Step by step

| Step | Tool | What happens | Command to see it with `g++` |
|:-:|---|---|---|
| 1 | Preprocessor | Pastes the contents of `#include` files into your code | `g++ -E main.cpp` |
| 2 | Compiler | Checks your grammar and types. Produces assembly | `g++ -S main.cpp` |
| 3 | Assembler | Turns assembly into machine code (`main.o`) | `g++ -c main.cpp` |
| 4 | Linker | Combines object files and libraries into one program | `g++ main.cpp -o main` |
| 5 | Loader (OS) | Copies the program into memory and starts it | `./main` |
| 6 | CPU | Repeats **fetch → decode → execute** billions of times per second | |

### 🔢 Why only 0 and 1?

Inside the processor are billions of tiny **transistors** acting as switches. A switch has two states: **on** or **off**. Combine switches and you get logic gates (AND, OR, NOT), which you will know from digital electronics. Combine gates and you get adders, memory and, finally, a processor.

```mermaid
flowchart LR
    T["Transistor<br/>on / off"] --> G["Logic gate<br/>AND, OR, NOT"] --> AL["Adder and ALU<br/>arithmetic"] --> CPU["CPU<br/>runs instructions"]
```

Everything is a number in binary, even letters and instructions:

| Thing | As a decimal number | In binary (8 bits) |
|---|:-:|:-:|
| The number five | 5 | `00000101` |
| The letter `A` (ASCII) | 65 | `01000001` |
| The letter `a` (ASCII) | 97 | `01100001` |
| The instruction `add eax, 3` (x86-64) | `83 C0 03` in hex | `10000011 11000000 00000011` |

> [!TIP]
> **Try it yourself** after finishing the setup in [section 2.7](#s27). Compile this file with `g++ -S hello.cpp` and open `hello.s` to see the assembly the compiler wrote for you. Add `-O0` to keep it easy to read.

> [!IMPORTANT]
> **Remember:** a *compiler* is a translator from a language humans can read to one a CPU can execute. Everything you write will pass through it. Learning to read its error messages is a core skill.

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s15"></a>

## 1.5 Is It Still Worth Learning Programming with AI and Agents?

**Short answer: yes.** AI assistants now write code in seconds, so it is a fair question. Below are ten reasons to keep learning, then the honest case *against*, and why it falls short.

### ✅ Ten reasons to learn programming (even with AI)

| # | Reason | What it means in practice |
|:-:|---|---|
| 1 | **You must judge what AI gives you** | AI can produce code that looks right and is wrong. You cannot review what you cannot read |
| 2 | **You are responsible for the result** | If a motor controller fails, "the AI wrote it" is not an excuse. Engineers sign their work |
| 3 | **Clear instructions need programming thinking** | Good prompts break problems into steps, edge cases and conditions, which is exactly what programming trains |
| 4 | **Debugging is still human-led** | When AI's code fails on real hardware or a strange bug, someone has to diagnose it |
| 5 | **Hardware does not forgive** | Timing, memory limits and electrical behaviour are *physical* facts that code must respect |
| 6 | **Speed of learning** | Knowing the basics lets you use AI as a tutor and move much faster than a beginner who cannot follow it |
| 7 | **Security and safety** | Generated code can contain vulnerabilities. Reviewing it needs real understanding |
| 8 | **AI itself is made of code** | Someone must build, optimize and deploy the models, runtimes and robots (and those are written in C++ and Python) |
| 9 | **Careers** | Employers want people who can *direct and verify* AI, not only those who can ask it |
| 10 | **It trains how you think** | Decomposition, abstraction and logic transfer to every engineering problem |

### ❌ The case *against* (taken seriously)

| Argument for "no" | Why it is partly true | Why it is not the full picture |
|---|---|---|
| "AI writes code faster than I can" | Boilerplate and small functions, yes | Speed without understanding produces fast mistakes |
| "Entry-level tasks are shrinking" | Some routine work is automated | The need for engineers who *verify and integrate* grows with more generated code |
| "The tools change too quickly" | Syntax and frameworks do change | Concepts (variables, memory, loops, functions, types) stay stable for decades |
| "I only want results, not code" | Fine for personal experiments | Not acceptable for safety-critical, embedded or professional work |
| "Learning takes time" | It does | The time buys judgment that tools cannot supply for you |

> [!NOTE]
> **An honest view.** No one can predict exactly how the profession will change. What looks safe is this: people who *understand* code can use AI as a lever, while people who do not are limited by it. Treat AI as a very fast junior colleague: helpful, tireless, and in need of review.

📚 **Further reading:** [Stack Overflow Developer Survey (AI section)](https://survey.stackoverflow.co/) · [GitHub Octoverse](https://github.blog/news-insights/octoverse/)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s16"></a>

## 1.6 Why, Where and When Do We Use Programming?

| Question | Answer | Examples |
|---|---|---|
| **Why?** | To get a machine to do work that is *repetitive*, *too fast*, *too large*, *too precise* or *too dangerous* for people | Logging 1000 sensor readings per second; simulating a bridge before building it |
| **Where?** | In *every* field that has data or devices: engineering, medicine, finance, science, art, farming | Power-grid monitoring; MRI scanners; bank apps; weather forecasts; smart irrigation |
| **When?** | Whenever a task is *repeated*, needs *exact logic*, or must *run without you* | A thermostat that works at 3 a.m.; a spreadsheet job that runs every Monday |

### 🕒 A quick test: "Should I automate this?"

```mermaid
flowchart TD
    Q1{"Do I do it more than a few times?"} -- No --> N1["Do it by hand"]
    Q1 -- Yes --> Q2{"Are the steps clear and rule-based?"}
    Q2 -- No --> N2["Clarify the steps first"]
    Q2 -- Yes --> Y["✅ Write a program"]
```

### ⚡ Electrical engineering examples

| Field | Programming does this |
|---|---|
| Control | Reads sensors, computes a PID output, drives the motor |
| Power | Monitors voltage and trips protection |
| Communications | Encodes, filters and decodes signals |
| Embedded | Runs inside appliances, cars and drones |
| Robotics | Sees, plans and moves |
| Measurement | Collects lab data and plots it automatically |

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s17"></a>

## 1.7 What Are the Applications of Programming in the Age of AI?

AI did not make programming obsolete. It created **new places for it**.

| # | Application | What programmers do | Typical tools |
|:-:|---|---|---|
| 1 | **AI-assisted coding** | Direct assistants, review their code, test it | Editors with AI assistants |
| 2 | **Building models** | Prepare data, design, train and evaluate models | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/python/python-original.svg" alt="python" width="24" height="24"> Python, ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) |
| 3 | **AI agents** | Connect models to tools, files, APIs and workflows | Python, JavaScript |
| 4 | **Deploying and serving AI** | Make models fast, cheap and reliable | C++, Python |
| 5 | **Edge AI and embedded AI** | Run models on small devices: cameras, drones, wearables | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@2.16.0/icons/cplusplus/cplusplus-original.svg" alt="cplusplus" width="24" height="24"> C++ |
| 6 | **Robotics and autonomy** | Combine perception, planning and control | C++ and Python with ROS 2 |
| 7 | **Data engineering** | Build pipelines that feed clean data to models | Python, SQL |
| 8 | **Testing and safety of AI systems** | Write checks, simulations and guardrails | Any language |
| 9 | **Hardware for AI** | Program GPUs and accelerators | CUDA C++ |
| 10 | **Automation of everyday work** | Combine small scripts with AI to remove busywork | Python, Bash |

```mermaid
flowchart LR
    D["Data<br/>(Python)"] --> M["Model<br/>(Python + PyTorch)"] --> R["Fast runtime<br/>(C++)"] --> X["Real device<br/>(robot, camera, car)"]
```

> [!IMPORTANT]
> **Notice the pattern.** AI work is usually **Python on top, C++ underneath**. Python is where ideas are tried quickly. C++ is where they are made fast enough for real hardware. Both appear again in [section 2.4](#s24).

### ✅ Self-check: Chapter 1

<details>
<summary><b>1. Name the three independent ways to classify a language, and place C++ on each.</b></summary>

Level (mid-level), typing (static), execution (compiled).
</details>

<details>
<summary><b>2. Why does a static language catch a type mistake earlier than a dynamic one?</b></summary>

Types are checked *before* running (compile time), so the program will not even build. A dynamic language checks while running, so the mistake appears only when that line executes.
</details>

<details>
<summary><b>3. Put these in order: linker, preprocessor, assembler, compiler.</b></summary>

Preprocessor → compiler → assembler → linker.
</details>

<details>
<summary><b>4. Give two reasons programming still matters when AI can write code.</b></summary>

Any two of: you must review AI's code, you are accountable for results, debugging real hardware, security, careers, trained thinking.
</details>

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="ch2"></a>

# 📗 Chapter 2: C++

<a id="s21"></a>

## 2.1 What is C++? A Brief History

**C++** is a general-purpose, **compiled**, **statically typed**, **mid-level** programming language. It was created as an extension of **C** that adds *classes* (object-oriented programming) while keeping C's speed and hardware access. The name is a joke from C itself: `++` is the *increment* operator, so "C++" means "C, one step further".

```mermaid
timeline
    title The story of C++
    1972 : C is created at Bell Labs
    1979 : Bjarne Stroustrup starts "C with Classes"
    1983 : Renamed C++
    1985 : First commercial release and the first book
    1998 : First ISO standard (C++98)
    2011 : C++11, the "modern C++" revolution
    2014-2017 : C++14 and C++17 refine it
    2020-2023 : C++20 and C++23 add modules, concepts and more
```

### 🧑‍🔬 Why was it invented?

Bjarne Stroustrup, working at **Bell Labs**, needed a language that was *fast like C* but could also organize large programs, like the languages he used in his research. C++ was the answer: **"don't pay for what you don't use"** (you pay a speed cost only for features you actually use).

### 📌 In one table

| Property | C++ | Meaning |
|---|---|---|
| Creator | Bjarne Stroustrup | Started 1979 at Bell Labs |
| Level | **Mid-level** | High-level tools plus low-level control |
| Typing | **Static** | Types checked at compile time |
| Execution | **Compiled** | Becomes native machine code |
| Paradigms | Procedural, object-oriented, generic, functional | Pick the style that fits the job |
| Standard | ISO, new version about every 3 years | This course uses **C++17** |
| Governed by | The ISO C++ committee | Not owned by one company |

> [!NOTE]
> **Which version?** C++11 and later is called *modern C++*. We use **C++17**: it is widely supported by compilers and includes everything beginners need.

📚 **Sources:** [Bjarne Stroustrup's FAQ](https://www.stroustrup.com/bs_faq.html) · [isocpp.org](https://isocpp.org/) · [cppreference: C++ history](https://en.cppreference.com/w/cpp/language/history)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s22"></a>

## 2.2 The Specific Abilities of C++

| # | Ability | What it means | Tiny example | Trade-off |
|:-:|---|---|---|---|
| 1 | **Direct memory access** | You can see and use the *address* of data using pointers | `int* p = &speed;` | Mistakes can crash the program |
| 2 | **Speed** | Compiled to native machine code with almost no overhead | A control loop that runs in microseconds | Compile step before every run |
| 3 | **Low-level hardware control** | Read and write bits and hardware registers | `PORTB \|= (1u << 5);` | Needs knowledge of the chip |
| 4 | **Predictable resources (RAII)** | Objects free what they own automatically, with no garbage-collector pauses | `std::vector<int> v;` cleans itself up | You must learn ownership rules |
| 5 | **Multiple paradigms** | Procedural, object-oriented, generic and functional styles in one language | Functions, classes, templates | Many ways to do one thing |
| 6 | **Templates (generic code)** | Write one algorithm that works with any type | `std::max(3, 7)` and `std::max(2.5, 1.5)` | Long, confusing compiler errors |
| 7 | **Compile-time computation** | Let the *compiler* do work so the program starts with answers | `constexpr int kBits = 8 * sizeof(int);` | Longer compile times |
| 8 | **Rich Standard Library (STL)** | Ready containers and algorithms: vectors, maps, sorting, strings | `std::sort(v.begin(), v.end());` | A large library to learn |
| 9 | **Interoperability** | Calls C code directly and links with Python and other languages | `extern "C"` | Different build systems per project |
| 10 | **Portability and standards** | The same language from tiny microcontrollers to supercomputers | One language across the whole stack | Platform details still differ |

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    int speed = 50;
    int* p = &speed;         // 1. p holds the address of speed
    *p = 100;                //    writing through the address changes speed

    std::vector<int> v = {5, 2, 9, 1};
    std::sort(v.begin(), v.end());      // 8. STL algorithm

    std::cout << speed << " " << std::max(3, 7) << " " << v.front() << "\n";
    return 0;
}
```

Expected output: `100 7 1`.

```cpp
#include <cstdint>

// 3. Illustrative only: a memory-mapped hardware register (the address is made up).
volatile std::uint32_t* const kGpioOutput = reinterpret_cast<volatile std::uint32_t*>(0x40020C14);

void ledOn() { *kGpioOutput |= (1u << 5); }   // set bit 5 to 1, turning the pin on
```

> [!WARNING]
> **Power has a price.** C++ trusts you. If you read past the end of an array, it will not stop you (undefined behaviour). Writing in C++ means learning to be careful, and modern features make that easier. This is exactly why the course teaches `vector`, references and warnings early.

> [!IMPORTANT]
> **Remember:** C++'s signature promise is **high-level abstractions with low-level performance**.

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s23"></a>

## 2.3 Where is C++ Used?

```mermaid
mindmap
  root((C++))
    Microcontrollers
    Robots
    Real-time systems
    Game engines
    Operating systems
    Other languages
    Browsers and databases
    Finance
```

### 🔌 1. Microcontrollers and embedded systems

*Small chips inside devices, with little memory and strict timing.*

| Example | Why C++ |
|---|---|
| ![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white) Arduino programs | Arduino code is C++ with a simplified wrapper (`setup()` and `loop()`) |
| ![Espressif](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ESP32 firmware (ESP-IDF) | Supports C++ for firmware on a chip with Wi-Fi and Bluetooth |
| ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%20Pico-A22846?style=flat-square&logo=raspberrypi&logoColor=white) Raspberry Pi Pico SDK | The official SDK is written for C and C++ |

### 🤖 2. Robots

*Machines that sense, decide and move.*

| Example | Why C++ |
|---|---|
| ![ROS](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white) ROS 2 (`rclcpp`) | The core client library of the Robot Operating System is C++ |
| **MoveIt** motion planning | Planning arms needs heavy, fast math |
| **Nav2** navigation stack | Robots must plan routes in real time |

### ⏱️ 3. Real-time systems

*Systems where a late answer is a wrong answer.*

| Example | Why C++ |
|---|---|
| **Automotive software** (AUTOSAR Adaptive Platform) | The standard for advanced car software targets C++ |
| **NASA / JPL F Prime** flight software | A C++ framework used for spacecraft and small satellites |
| **High-frequency trading** | Microseconds decide profit, so there is no room for pauses |

### 🎮 4. Game engines

*Millions of calculations every frame, 60+ times per second.*

| Example | Why C++ |
|---|---|
| ![Unreal](https://img.shields.io/badge/Unreal%20Engine-313131?style=flat-square&logo=unrealengine&logoColor=white) Unreal Engine | The engine itself is C++ |
| ![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white) Godot | Its core is C++ |
| **id Tech** (Doom, Quake series engines) | A long tradition of C and C++ engines |

### 🖥️ 5. Operating systems

*Software that manages the hardware itself.*

| Example | Why C++ |
|---|---|
| **Fuchsia** (Zircon kernel) | Google's newer operating system, with a C++ kernel |
| **Haiku** | A complete desktop OS written largely in C++ |
| **Apple's driver framework (IOKit)** | Drivers for macOS and iOS are written in a C++ subset |

> [!NOTE]
> Classic kernels such as **Linux** are written in C (with growing Rust). C++ is used in many *parts* of operating systems and in several full systems.

### 🏗️ 6. Writing other languages and tools

*Languages are programs too.*

| Example | Why C++ |
|---|---|
| ![LLVM](https://img.shields.io/badge/LLVM%20%2F%20Clang-262D3A?style=flat-square&logo=llvm&logoColor=white) **LLVM and Clang** | A compiler toolkit that powers many languages, written in C++ |
| **V8** (the JavaScript engine in Chrome and Node.js) | Runs JavaScript quickly, written in C++ |
| **HotSpot** (the main Java virtual machine) | The engine that runs Java programs |

### 🌐 7. More places

| Area | Examples |
|---|---|
| Browsers | ![Firefox](https://img.shields.io/badge/Firefox-FF7139?style=flat-square&logo=firefox&logoColor=white) Firefox's engine (together with Rust), Chromium-based browsers |
| Databases | MySQL, MongoDB |
| Graphics and media | Adobe applications, Blender |
| Science | CERN's physics analysis software (ROOT) |

📚 **Sources:** [ROS 2 C++ tutorial](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) · [Stroustrup: C++ applications](https://www.stroustrup.com/applications.html) · [ESP-IDF docs](https://docs.espressif.com/projects/esp-idf/en/latest/) · [F Prime](https://nasa.github.io/fprime/) · [LLVM](https://llvm.org/)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s24"></a>

## 2.4 What Can C++ Do in AI and the AI Era?

If Python is the *steering wheel* of AI, C++ is the **engine**. Most AI libraries have a friendly Python face, but the heavy computation runs in C++ (and CUDA C++ on GPUs).

```mermaid
flowchart TD
    U["👩‍💻 You write Python<br/>model.train(), model(image)"] --> F["Library front end<br/>PyTorch, TensorFlow, OpenCV"]
    F --> C["⚙️ C++ core<br/>fast math, memory, scheduling"]
    C --> G["🎛️ GPU / accelerator code<br/>CUDA C++"]
    G --> H["Hardware: GPU, CPU, NPU"]
```

| # | Use of C++ in AI | Examples |
|:-:|---|---|
| 1 | **The engines behind AI libraries** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) core (ATen) and ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) runtime are C++ |
| 2 | **Fast inference at the edge** | ![ONNX](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) Runtime has a C++ API for devices |
| 3 | **Running big models on ordinary computers** | **llama.cpp** runs language models in plain C/C++ |
| 4 | **GPU programming** | ![NVIDIA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) CUDA C++ and TensorRT for NVIDIA GPUs |
| 5 | **Computer vision** | ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) is written in C++ |
| 6 | **Robots with AI** | ROS 2 nodes run perception and control in C++ |
| 7 | **Self-driving and drones** | Real-time perception and planning loops |
| 8 | **Python extensions** | Speed up slow Python parts with C++ using tools like pybind11 |

> [!TIP]
> This is why AI engineers who know C++ are valuable: they can take a model from a notebook and make it run **in real time on real hardware**. That is where robotics, embedded and AI meet.

📚 **Sources:** [PyTorch C++ docs](https://pytorch.org/cppdocs/) · [NVIDIA robotics research](https://www.nvidia.com/en-us/research/robotics/) · [OpenCV](https://opencv.org/) · [pybind11](https://pybind11.readthedocs.io/)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s25"></a>

## 2.5 Why Do We Learn C++ First?

### 🧬 1. It is a "mother" of many languages

Much of today's syntax comes from **C and C++**. Once you read C++, you can *read* code in a whole family of languages almost on day one.

```mermaid
flowchart LR
    C["C"] --> CPP["C++"]
    CPP --> J["Java"]
    CPP --> CS["C#"]
    CPP --> R["Rust, Go, Swift<br/>(C-style syntax and ideas)"]
    C --> JS["JavaScript syntax"]
    J --> K["Kotlin"]
```

The same loop in four languages. Notice how similar they look:

| C++ | Java | JavaScript | Python |
|---|---|---|---|
| `for (int i = 0; i < 3; ++i) {` | `for (int i = 0; i < 3; i++) {` | `for (let i = 0; i < 3; i++) {` | `for i in range(3):` |
| `    std::cout << i;` | `    System.out.print(i);` | `    console.log(i);` | `    print(i)` |
| `}` | `}` | `}` | |

### 🪜 2. It makes other languages easy

C++ makes you face things other languages hide: **types, memory, compilation, and how data is really stored**. After that, other languages feel *simpler*, not magical. It is easier to go from C++ to Python than from Python to C++.

> [!NOTE]
> "Easy peasy" has limits. Every new language still has its own libraries and habits. But the *hard part*, thinking like a programmer, will already be behind you.

### 🧠 3. It teaches you how to think about problems

| Habit C++ builds | Why it matters everywhere |
|---|---|
| Think about **types** | You always ask "what kind of data is this?" |
| Think about **memory** | You understand cost: copying vs. referring |
| Break work into **functions** and **classes** | Large problems become small ones |
| Read **compiler errors** | You learn to debug patiently and precisely |
| Care about **performance** | You choose better algorithms |

### 🛠️ 4. It is where hardware and AI meet

As an electrical engineer you will meet microcontrollers, robots and real-time systems. All of them speak C++ (see [2.3](#s23)).

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s26"></a>

## 2.6 Prerequisites for the Course

| # | Requirement | Details |
|:-:|---|---|
| 1 | **A computer** | Windows 10/11, Linux or macOS. Any modern laptop works |
| 2 | **A compiler** | We use **g++**, the C++ compiler of the GNU Compiler Collection (GCC) |
| 3 | **A code editor (IDE)** | We use ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square) **Visual Studio Code** (free) |
| 4 | **Basic computer skills** | Files, folders, installing programs, using a terminal a little |
| 5 | **Curiosity** | No previous programming knowledge is needed |

### 🤔 Compiler vs. editor vs. IDE: what is the difference?

| Tool | Job | Our choice |
|---|---|---|
| **Editor** | Where you type code (with colours and hints) | VS Code |
| **Compiler** | Translates code to a program | g++ |
| **Debugger** | Pauses a running program so you can inspect it | gdb |
| **IDE** | A bundle: editor + build + debug in one window | VS Code with extensions |

> [!NOTE]
> **Strictly speaking**, VS Code is an editor that becomes an IDE once you add extensions. We use the term loosely.

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s27"></a>
<a id="setup"></a>

## 2.7 Installing g++ and VS Code, Step by Step

**What you will have at the end:** a working compiler (`g++`), a debugger (`gdb`), and VS Code set up so that one key builds and one key debugs.

```mermaid
flowchart LR
    A["1. Install<br/>VS Code"] --> B["2. Install<br/>compiler g++"] --> C["3. Check in<br/>terminal"] --> D["4. Install<br/>extensions"] --> E["5. Write<br/>hello.cpp"] --> F["6. Build<br/>and run"] --> G["7. Debug"]
```

### Step 1: Install Visual Studio Code

1. Go to **https://code.visualstudio.com/** and download the installer for your system.
2. Run it. On Windows, tick **"Add to PATH"** and **"Open with Code"** if offered.
3. Start VS Code.

### Step 2: Install the compiler

Choose **your** system. Do only one tab below.

<details open>
<summary><b>🪟 Windows (MSYS2, recommended)</b></summary>

**Why MSYS2?** Windows does not ship with a C++ compiler. MSYS2 provides the real GCC toolchain (`g++` and `gdb`) with a simple package manager.

1. Download the installer from **https://www.msys2.org/** and install it to the default folder `C:\msys64`.
2. When it finishes, an **MSYS2 terminal** opens. If not, open **"MSYS2 UCRT64"** from the Start menu.
3. Update the base system:
   ```bash
   pacman -Syu
   ```
   If the terminal closes, reopen **MSYS2 UCRT64** and run the same command again.
4. Install the toolchain:
   ```bash
   pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
   ```
   Press **Enter** to accept all packages and **Y** to confirm.
5. Add the compiler to your PATH so any terminal can find it:
   - Press the Windows key and type **"Edit the system environment variables"**.
   - Click **Environment Variables**. Under *User variables*, select **Path**, then **Edit**.
   - Click **New** and add: `C:\msys64\ucrt64\bin`
   - Press **OK** on all windows.
6. **Close and reopen** any terminals so the change takes effect.

</details>

<details>
<summary><b>🐧 Linux (Ubuntu / Debian)</b></summary>

```bash
sudo apt update
sudo apt install build-essential gdb
```

`build-essential` installs `g++`, `gcc` and `make`.

</details>

<details>
<summary><b>🍎 macOS</b></summary>

```bash
xcode-select --install
```

This installs Apple's command line tools. Note that on macOS the command `g++` is actually **Clang** under the hood, which is fully fine for this course. The debugger is **lldb** instead of gdb.
If you prefer the real GCC, install [Homebrew](https://brew.sh/) and run `brew install gcc`.

</details>

### Step 3: Check that it works

Open a **new** terminal (in VS Code: **Terminal → New Terminal**) and run:

```bash
g++ --version
gdb --version
```

You should see version numbers, not "command not found".

| Result | Meaning | Fix |
|---|---|---|
| Version numbers printed | ✅ Success | Continue |
| `'g++' is not recognized` | PATH is wrong | Redo the PATH step, then reopen the terminal |
| `command not found` (Linux/macOS) | Compiler not installed | Redo Step 2 |

### Step 4: Install the VS Code extensions

Press **Ctrl+Shift+X** (Windows/Linux) or **Cmd+Shift+X** (macOS) to open Extensions, search for each name, and click **Install**.

| Extension | ID | Required? | What it gives you |
|---|---|:-:|---|
| **C/C++** (Microsoft) | `ms-vscode.cpptools` | ✅ Required | Colours, autocomplete, error underlines and the debugger |
| **C/C++ Extension Pack** (Microsoft) | `ms-vscode.cpptools-extension-pack` | ⭐ Recommended | Bundle: C/C++, CMake support and themes |
| **CMake Tools** | `ms-vscode.cmake-tools` | Later | For larger projects (not needed in the first chapters) |
| **Error Lens** | `usernamehw.errorlens` | Optional | Shows errors on the same line as the code |
| **Code Runner** | `formulahendry.code-runner` | Optional | A one-click "Run" button. Convenient, but it hides how building works. Prefer the build task below |

> [!TIP]
> Install from the terminal instead: `code --install-extension ms-vscode.cpptools`

### Step 5: Write your first program

1. Create a folder, for example `cpp-course`, and open it with **File → Open Folder**.
2. Create a file called `hello.cpp` and paste:

```cpp
#include <iostream>

int main()
{
    std::cout << "Hello, Electrical Engineers!\n";
    return 0;
}
```

3. Save with **Ctrl+S**.

### Step 6: Build and run

**Fastest way (terminal):**

```bash
g++ -std=c++17 -Wall -Wextra -g hello.cpp -o hello
./hello          # on Windows PowerShell: .\hello.exe
```

| Flag | Meaning |
|---|---|
| `-std=c++17` | Use the C++17 standard |
| `-Wall -Wextra` | Show helpful warnings. **Never ignore them** |
| `-g` | Include debugging information |
| `-o hello` | Name the output program `hello` |

**Using VS Code's build task (one key):**

1. Create the folder `.vscode` and inside it a file `tasks.json`:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "shell",
      "label": "C++: g++ build active file",
      "command": "g++",
      "args": [
        "-std=c++17", "-Wall", "-Wextra", "-g",
        "${file}",
        "-o", "${fileDirname}/${fileBasenameNoExtension}"
      ],
      "windows": {
        "args": [
          "-std=c++17", "-Wall", "-Wextra", "-g",
          "${file}",
          "-o", "${fileDirname}\\${fileBasenameNoExtension}.exe"
        ]
      },
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": ["$gcc"]
    }
  ]
}
```

2. With `hello.cpp` open, press **Ctrl+Shift+B** (Windows/Linux) or **Cmd+Shift+B** (macOS) to build.
3. Run the program in the terminal as shown above.

> [!NOTE]
> **Shortcut:** VS Code can generate this file for you. Open `hello.cpp`, choose **Terminal → Configure Default Build Task**, and pick **"C/C++: g++ build active file"**.

### Step 7: Debug with a breakpoint

A *debugger* lets you stop the program at a line and look inside. Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "C++: debug active file",
      "type": "cppdbg",
      "request": "launch",
      "program": "${fileDirname}/${fileBasenameNoExtension}",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${fileDirname}",
      "environment": [],
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "gdb",
      "preLaunchTask": "C++: g++ build active file",
      "windows": {
        "program": "${fileDirname}\\${fileBasenameNoExtension}.exe",
        "miDebuggerPath": "C:/msys64/ucrt64/bin/gdb.exe"
      }
    }
  ]
}
```

1. Click in the gray margin left of a line number to add a **red breakpoint**.
2. Press **F5**.
3. The program stops at that line. Use **F10** (next line), **F11** (step into) and watch variables in the left panel.

> [!WARNING]
> **macOS users:** use `"MIMode": "lldb"` and `"miDebuggerPath": "lldb"`, or install the **CodeLLDB** extension, because gdb does not run well on newer Macs.

### 🔧 Troubleshooting

| Problem | Why it happens | Fix |
|---|---|---|
| `g++ is not recognized` | Compiler folder is not in PATH | Add `C:\msys64\ucrt64\bin` and open a **new** terminal |
| Red squiggles on `#include <iostream>` | The extension cannot find the compiler | Reinstall the C/C++ extension, then run **C/C++: Select IntelliSense Configuration** from the Command Palette (**Ctrl+Shift+P**) |
| F5 does nothing | `launch.json` points to a wrong debugger path | Check `miDebuggerPath` |
| Program window closes at once | You started it by double-clicking | Run it from the terminal |
| Strange old behaviour after editing | You ran the old program | Rebuild with **Ctrl+Shift+B** first |

📚 **Sources:** [VS Code: C++ with MinGW-w64 on Windows](https://code.visualstudio.com/docs/cpp/config-mingw) · [VS Code: C++ on Linux](https://code.visualstudio.com/docs/cpp/config-linux) · [VS Code: C++ on macOS](https://code.visualstudio.com/docs/cpp/config-clang-mac) · [MSYS2](https://www.msys2.org/) · [GCC](https://gcc.gnu.org/)

### ✅ Self-check: Chapter 2

<details>
<summary><b>1. In one sentence, what is C++?</b></summary>

A compiled, statically typed, mid-level language that extends C with classes and gives both high-level abstractions and low-level control.
</details>

<details>
<summary><b>2. Why is C++ common in robots and microcontrollers?</b></summary>

It is fast, has no garbage-collector pauses, and gives direct control over memory and hardware.
</details>

<details>
<summary><b>3. What does the flag <code>-Wall</code> do, and why is it useful?</b></summary>

It enables compiler warnings. They point out likely bugs before you run the program.
</details>

<details>
<summary><b>4. What is the difference between g++ and VS Code?</b></summary>

g++ is the compiler that translates code to a program. VS Code is the editor where you write and manage the code.
</details>

---

## 🎉 You are ready

You know *what* programming is, *why* it matters, *what* C++ is, and your computer is set up. Next: **Chapter 3, Variables, Data Types, Input and Output**.

<div align="center">

**Happy coding! ⚡**

<a href="#top">⬆ Back to top</a>

</div>
