<a id="top"></a>

<div align="center">

<img src="assets/banner.svg" alt="C++ Fundamentals for Electrical Engineering Students" width="100%">

<br><br>

![Standard](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-2ea44f?style=for-the-badge)
![Exercises](https://img.shields.io/badge/Exercises-28-f59e0b?style=for-the-badge)
![Sessions](https://img.shields.io/badge/Sessions-~15-8b5cf6?style=for-the-badge)

**From your first program to being ready for Object-Oriented Programming.**

[Course Map](#map) · [How to Study](#study) · [Final Project](#project) · [Resources](#resources)

</div>

---

## 📌 About the Course

| | |
|---|---|
| 🎓 **Audience** | Everyone & engineering students |
| 🧩 **Prerequisites** | Basic computer skills. No programming experience needed |
| ⚙️ **Language standard** | C++17 |
| 🛠️ **Tools** | `g++` compiler and VS Code |
| 🏁 **Outcome** | Write, compile and debug structured programs, ready for OOP |

<a id="map"></a>

## 🗺️ Course Map

```mermaid
flowchart LR
    subgraph A[Foundations]
        direction TB
        s1[1. Programming] --> s2[2. C++ basics] --> s3[3. Variables and I/O]
    end
    subgraph B[Logic]
        direction TB
        s4[4. Control flow] --> s5[5. Loops]
    end
    subgraph C[Organisation]
        direction TB
        s6[6. Arrays and vectors] --> s7[7. Functions]
    end
    subgraph D[Going deeper]
        direction TB
        s8[8. Pointers and references] --> s9[9. enum and namespace]
    end
    A --> B --> C --> D --> OOP([OOP])
```

| # | Module | Exercises | Sessions |
|:-:|---|:-:|:-:|
| 1 | [💡 Introduction to Programming](#s1) | — | 1 |
| 2 | [🚀 Introduction to C++](#s2) | — | 1 |
| 3 | [📦 Variables, Data Types, Input and Output](#s3) | 4 | 2 |
| 4 | [🔀 Control Flow](#s4) | 4 | 1 |
| 5 | [🔁 Loops](#s5) | 4 | 2 |
| 6 | [🧮 Arrays and Vectors](#s6) | 4 | 2 |
| 7 | [🧩 Functions](#s7) | 4 | 2 |
| 8 | [🎯 Pointers and References](#s8) | 4 | 2 |
| 9 | [🏷️ `enum` and `namespace`](#s9) | 4 | 1 |
| + | [🌉 Appendix: `struct`, the bridge to OOP](#appendix) | — | 1 |

<a id="study"></a>

## 📖 How to Study Each Module

1. **Type** the examples yourself and run them.
2. **Change** one thing and predict the result before running.
3. **Solve** the exercises using only this module and earlier ones.
4. **Compile** with warnings enabled and take every warning seriously:

```bash
g++ -std=c++17 -Wall -Wextra main.cpp -o main
./main
```

**Exercise levels:** 🟢 Easy · 🟡 Medium · 🔴 Challenge

---

<a id="s1"></a>

## 💡 Module 1: Introduction to Programming

> **Goal:** Understand what a program is, why we need it, and how languages differ.

### 1.1 What is programming?
- **Program:** a precise sequence of instructions that solves a problem.
- **Algorithm:** the method of solving the problem, independent of any language.
- Algorithms can be described with **pseudocode** or **flowcharts**.

Example: protecting a circuit

```mermaid
flowchart TD
    R[Read voltage] --> Q{Above the limit?}
    Q -- Yes --> O[Open relay]
    Q -- No --> K[Keep relay closed]
    O --> R
    K --> R
```

### 1.2 Why do we need it?
- Automating repetitive work, such as logging sensor data
- Fast, accurate calculation for circuit analysis and signal processing
- Controlling hardware: microcontrollers, motors, robots
- Simulating a design before building it

### 1.3 Applications in electrical engineering

| Field | Example |
|---|---|
| Embedded systems | Microcontroller firmware |
| Control | PID controller for motor speed |
| Robotics | ROS 2 nodes |
| Communications and signals | Digital filters |
| Power systems | Monitoring and protection |
| Artificial intelligence | Computer vision on NVIDIA Jetson boards |

### 1.4 Levels of languages
- **Machine language:** ones and zeros, executed directly by the processor.
- **Assembly:** a readable form of machine instructions, specific to a processor architecture.
- **High-level:** closer to human language, such as C, C++ and Python.

### 1.5 Compilers and interpreters

| | Compiled | Interpreted |
|---|---|---|
| How it works | Code is translated before execution | An interpreter processes code at run time |
| Execution speed | Usually faster | Usually slower |
| Examples | C, C++ | Python |

> [!NOTE]
> The boundary is not absolute. The common Python implementation first compiles code to bytecode.

### 1.6 Programming paradigms
Procedural, object-oriented, functional and generic.

> [!TIP]
> **Class discussion:** Which language would you choose for real-time motor control? For plotting lab data? Why?

📚 **Sources:** [Python](https://www.python.org/) · [NVIDIA Robotics](https://www.nvidia.com/en-us/industries/robotics/) · [ROS](https://www.ros.org/) · [GeeksforGeeks](https://www.geeksforgeeks.org/)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s2"></a>

## 🚀 Module 2: Introduction to C++

> **Goal:** Install the tools, understand where C++ fits, and run your first program.

### 2.1 A short history
- Designed by **Bjarne Stroustrup**, starting in 1979 as *C with Classes*.
- Standards: C++98, C++11, C++14, C++17, C++20, C++23.

### 2.2 Where C++ is used
Embedded systems, robotics (`rclcpp` in ROS 2), game engines, operating systems and drivers, simulators and real-time systems.

### 2.3 Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| High execution speed | Harder to learn |
| Close control of hardware and memory | Memory errors are dangerous |
| Several programming paradigms | Large projects compile slowly |
| Standard Library, including the STL | No single built-in package manager |
| Strong compatibility with C code | Undefined behavior |

### 2.4 Setting up
| System | Command or tool |
|---|---|
| Ubuntu Linux | `sudo apt install build-essential gdb` |
| Windows | MSYS2 (MinGW-w64) or WSL |
| macOS | `xcode-select --install` |

Check the installation with `g++ --version`.

### 2.5 Anatomy of a program

```cpp
#include <iostream>  // input/output library

int main()           // the program starts here
{
    std::cout << "Hello, Electrical Engineers!\n";
    return 0;        // successful exit
}
```

| Part | Purpose |
|---|---|
| `#include` | Adds a header file |
| `main` | The function where execution starts |
| `{ }` | Marks a block |
| `;` | Ends a statement |
| `std::` | The Standard Library namespace |
| `//` and `/* */` | Comments |

### 2.6 From source code to executable

```mermaid
flowchart LR
    S[main.cpp] --> P[Preprocess] --> C[Compile] --> A[Assemble] --> L[Link] --> X[Executable]
```

### 2.7 Kinds of errors

| Kind | Example | How to find it |
|---|---|---|
| Compile | Missing `;` | Read the **first** compiler error |
| Link | Function declared but never defined | `undefined reference` message |
| Run-time | Array access out of bounds | The `gdb` debugger |
| Logic | Wrong formula | Test with known inputs |

📚 **Sources:** [cppreference: main](https://en.cppreference.com/w/cpp/language/main_function) · [GeeksforGeeks: C++](https://www.geeksforgeeks.org/c-plus-plus/)

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s3"></a>

## 📦 Module 3: Variables, Data Types, Input and Output

> **Goal:** Store, calculate, read and display data.

### 3.1 What is a variable?
A **variable** is a named piece of memory with a specific type.
- Declaration and initialization
- Naming rules: start with a letter or `_`, no spaces, no keywords
- Use meaningful names: `motorSpeed` beats `x`

### 3.2 Data types

| Type | Used for | Example |
|---|---|---|
| `int` | Whole numbers | `int count = 10;` |
| `float` | Decimals, lower precision | `float temp = 25.5f;` |
| `double` | Decimals, higher precision | `double voltage = 3.3;` |
| `char` | A single character | `char phase = 'A';` |
| `bool` | True or false | `bool relayOn = true;` |
| `std::string` | Text (from `<string>`) | `std::string name = "R1";` |

- Modifiers: `short`, `long`, `unsigned`
- `sizeof` shows a type's size; some sizes depend on the platform
- Fixed-width types from `<cstdint>`: `uint8_t`, `int16_t`, `uint32_t` (important on microcontrollers)
- `auto` for type deduction
- `const` and `constexpr` for constants
- Overflow and floating-point precision errors

### 3.3 Operators
- Arithmetic: `+ - * / %`
- Assignment: `= += -= *= /=`
- Increment and decrement: `++ --`
- Operator precedence and parentheses
- Implicit and explicit conversion (`static_cast`)

### 3.4 Input and output
- `std::cin`, `std::cout`, `std::getline`
- Formatting with `<iomanip>`: `std::fixed`, `std::setprecision`
- Escape characters: `\n`, `\t`

```cpp
#include <iomanip>
#include <iostream>

int main()
{
    double voltage = 0.0;
    double resistance = 0.0;
    std::cout << "V (volt) and R (ohm): ";
    std::cin >> voltage >> resistance;

    const double current = voltage / resistance;
    std::cout << std::fixed << std::setprecision(3)
              << "I = " << current << " A\n";
    return 0;
}
```

> [!WARNING]
> **Integer division.** *Why:* when both operands are `int`, the fraction is discarded.
> *Fix:* make at least one operand floating-point: `5 / 2` gives `2`, but `5.0 / 2` gives `2.5`.

📚 **Sources:** [Fundamental types](https://en.cppreference.com/w/cpp/language/types) · [Fixed-width integers](https://en.cppreference.com/w/cpp/types/integer) · [I/O library](https://en.cppreference.com/w/cpp/io)

### 🏋️ Exercises

#### 🟢 3.1 Ohm's Law
Read voltage and resistance, then print current and power.
> **Input:** `12 4`  
> **Output:** `I = 3 A, P = 36 W`

#### 🟢 3.2 Equivalent Resistance
For two resistors, print the series and parallel equivalents with two decimals.
> **Input:** `100 300`  
> **Output:** `Series = 400.00, Parallel = 75.00`

#### 🟡 3.3 Time Converter
Convert a whole number of seconds into hours, minutes and seconds.
> **Input:** `3725`  
> **Output:** `1h 2m 5s`

#### 🟡 3.4 ADC Converter
Convert a raw 10-bit ADC value (0–1023) to volts with a 5 V reference: `raw * 5.0 / 1023`. Print three decimals.
> **Input:** `512`  
> **Output:** `2.502 V`

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s4"></a>

## 🔀 Module 4: Control Flow

> **Goal:** Let the program make decisions.

### 4.1 Comparison and logical operators
- Comparison: `== != < > <= >=`
- Logical: `&& || !`
- Short-circuit evaluation

### 4.2 Conditional statements
- `if`, `if / else`, `else if`
- Nested conditions
- The ternary operator: `condition ? a : b`
- `switch / case`, with `break` and `default`

```cpp
#include <iostream>

int main()
{
    double temperature = 0.0;
    std::cin >> temperature;

    if (temperature >= 80.0) {
        std::cout << "Shutdown\n";
    } else if (temperature >= 60.0) {
        std::cout << "Fan ON\n";
    } else {
        std::cout << "Normal\n";
    }
    return 0;
}
```

> [!IMPORTANT]
> Order matters: the first true condition runs and the rest are skipped.

| ❌ Mistake | Why it fails | ✅ Fix |
|---|---|---|
| `if (x = 5)` | Assigns instead of comparing | `if (x == 5)` |
| `if (0 < x < 10)` | `0 < x` becomes a `bool` first | `if (x > 0 && x < 10)` |
| Missing `break` | Execution falls into the next `case` | End each `case` with `break` |

📚 **Sources:** [cppreference: if](https://en.cppreference.com/w/cpp/language/if) · [switch](https://en.cppreference.com/w/cpp/language/switch)

### 🏋️ Exercises

#### 🟢 4.1 Battery Status
Read a battery voltage. Below 11.0 print `LOW`; from 11.0 to 12.6 inclusive print `OK`; above that print `OVER`.
> **Input:** `12.1`  
> **Output:** `OK`

#### 🟢 4.2 Triangle Check
Read three positive sides. Report: not a triangle, equilateral, isosceles or scalene.
> **Input:** `5 5 8`  
> **Output:** `Isosceles`

#### 🟡 4.3 Calculator
Process two numbers and an operator (`+ - * /`) with `switch`. Handle division by zero and invalid operators.
> **Input:** `8 / 0`  
> **Output:** `Error: division by zero`

#### 🟡 4.4 Resistor Value
Read three integers: first digit, second digit (0–9) and power of ten (0–6). Print the resistance in `ohm`, `kohm` or `Mohm`. No loops; use `std::pow` from `<cmath>`.
> **Input:** `4 7 3`  
> **Output:** `47 kohm`

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s5"></a>

## 🔁 Module 5: Loops

> **Goal:** Repeat instructions.

| Loop | Use it when |
|---|---|
| `for` | The number of repetitions is known |
| `while` | You repeat while a condition holds |
| `do while` | The body must run at least once |

```cpp
#include <iostream>

int main()
{
    for (int i = 1; i <= 3; ++i) {
        std::cout << "Sample " << i << '\n';
    }

    int countdown = 3;
    while (countdown > 0) {
        std::cout << countdown-- << '\n';
    }

    int choice = 0;
    do {
        std::cout << "Enter 0 to exit: ";
    } while (std::cin >> choice && choice != 0);

    return 0;
}
```

### Topics
- The three parts of a `for` loop
- `break` and `continue`
- Nested loops
- Infinite loops and their role in embedded systems
- Common patterns: counter, accumulator, finding a maximum, input validation
- Tracing a loop by hand with a variable table

> [!WARNING]
> - **Off-by-one:** check the difference between `<` and `<=`.
> - **Accidental infinite loop:** the condition variable never changes.
> - **Exact floating-point comparison:** `x != 1.0` may never become false. Count with integers.
> - **`unsigned` going below zero:** the value wraps to a very large number.

📚 **Sources:** [for](https://en.cppreference.com/w/cpp/language/for) · [while](https://en.cppreference.com/w/cpp/language/while) · [do-while](https://en.cppreference.com/w/cpp/language/do)

### 🏋️ Exercises

#### 🟢 5.1 Sample Statistics
Read `n > 0`, then `n` sensor values. Print average, minimum and maximum without arrays.
> **Input:** `4 2 8 5 1`  
> **Output:** `avg=4 min=1 max=8`

#### 🟡 5.2 Binary Display
Read a number from 0 to 255 and print its 8-bit form, most significant bit first. No arrays or `bitset`.
> **Input:** `10`  
> **Output:** `00001010`

#### 🟡 5.3 Capacitor Charging
Read `V0` and the time constant `tau`. For `t` from 0 to `5*tau` in steps of `tau`, print `V0*(1-exp(-t/tau))` with two decimals.
> **Input:** `5 1`  
> **First two lines:** `t=0 V=0.00` then `t=1 V=3.16`

#### 🔴 5.4 Repeating Menu
Use `do while` to build a menu: 1) power, 2) energy (power × time), 0) exit. Reject invalid choices and show the menu again.
> **Input:** `7` then `0`  
> **Behaviour:** an error message, the menu again, then exit

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s6"></a>

## 🧮 Module 6: Arrays and Vectors

> **Goal:** Store and process collections of values of the same type.

### 6.1 Arrays
- Declaration, initialization, indexing from zero
- Fixed size, known at compile time
- Traversal with loops
- Two-dimensional arrays (matrices)
- A brief look at C-style strings (`char` arrays)
- A brief look at `std::array`

### 6.2 Vectors
- `#include <vector>`; the size can change
- `push_back`, `pop_back`, `size`, `empty`, `clear`, `resize`
- `v[i]` versus `v.at(i)`: only `at` checks bounds
- Range-based `for`

| Feature | Array | `std::vector` |
|---|---|---|
| Size | Fixed | Can change |
| Getting the size | Manually or `std::size` | `size()` |
| Element storage | Usually the stack, for local variables | The heap |

```cpp
#include <iostream>
#include <vector>

int main()
{
    const int fixed[3] = {10, 20, 30};
    std::vector<double> samples = {3.1, 3.3};
    samples.push_back(3.2);

    for (int value : fixed) {
        std::cout << value << ' ';
    }
    std::cout << '\n';

    for (double sample : samples) {
        std::cout << sample << ' ';
    }
    std::cout << "\nsize = " << samples.size() << '\n';
    return 0;
}
```

> [!CAUTION]
> **Out of bounds.** *Why:* `a[3]` declares indices 0 to 2 only, and `[]` does not check. The result is undefined behavior.
> *Fix:* test `i < size`, use a range-based loop, or use `at()` with vectors.

📚 **Sources:** [Arrays](https://en.cppreference.com/w/cpp/language/array) · [std::vector](https://en.cppreference.com/w/cpp/container/vector) · [Range-for](https://en.cppreference.com/w/cpp/language/range-for)

### 🏋️ Exercises

#### 🟢 6.1 Reverse a Signal
Read 5 numbers into an array and print them in reverse.
> **Input:** `1 2 3 4 5`  
> **Output:** `5 4 3 2 1`

#### 🟡 6.2 Temperature Log
Store temperatures in a `vector` until `-999`. Print the average and how many values are **above** it. Handle the empty case.
> **Input:** `20 30 40 -999`  
> **Output:** `avg=30 above=1`

#### 🟡 6.3 Moving Average Filter
Read `n >= 3`, then `n` samples. Print the average of each window of three consecutive samples.
> **Input:** `5 3 6 9 12 15`  
> **Output:** `6 9 12`

#### 🔴 6.4 Matrix Addition
Read two `2x2` matrices and print their sum.
> **Input:** `1 2 3 4` and `5 6 7 8`  
> **Output:** `6 8`, then `10 12` on the next line

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s7"></a>

## 🧩 Module 7: Functions

> **Goal:** Split a program into small, readable, reusable pieces.

### Topics
- Defining and calling functions
- Parameters and arguments
- Return values and `void`
- Prototypes (declarations)
- Scope: local and global, and why to avoid globals
- Pass by value
- Default arguments
- Function overloading
- Recursion and the base case
- Passing a `vector` to a function (a cheaper way comes in Module 8)
- Splitting code into `.hpp` and `.cpp` files with `#pragma once`

```cpp
#include <iostream>

double power(double voltage, double current);  // declaration

int main()
{
    std::cout << power(12.0, 2.0) << " W\n";
    return 0;
}

double power(double voltage, double current)   // definition
{
    return voltage * current;
}
```

> [!WARNING]
> **The original variable does not change.** *Why:* pass by value gives the function a copy.
> *Fix:* return the new value for now; references arrive in Module 8.

📚 **Sources:** [Functions](https://en.cppreference.com/w/cpp/language/functions) · [Overload resolution](https://en.cppreference.com/w/cpp/language/overload_resolution)

### 🏋️ Exercises

#### 🟢 7.1 Temperature Conversion
Write `toFahrenheit` and `toKelvin`.
> **Input:** `25`  
> **Output:** `77 F, 298.15 K`

#### 🟡 7.2 Overloaded Resistance
Overload `parallel` for two and three resistors.
> **Calls:** `parallel(6, 3)` and `parallel(6, 3, 2)`  
> **Results:** `2` and `1`

#### 🟡 7.3 RMS Value
Write `rms` taking a `std::vector<double>`. Return zero for an empty vector.
> **Input:** `{3, -3, 3, -3}`  
> **Output:** `3`

#### 🔴 7.4 Recursion
Write a recursive `sumDigits` for a non-negative integer.
> **Input:** `4095`  
> **Output:** `18`

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s8"></a>

## 🎯 Module 8: Pointers and References

> **Goal:** Understand memory addresses and indirect access to data.

### 8.1 The memory model
Every variable has a **value** and an **address**. Introduction to the stack and the heap.

```mermaid
flowchart LR
    P["ptr<br/>stores the address of speed"] -- points to --> V["speed<br/>value: 50"]
```

### 8.2 Pointers
- Address-of `&` and dereference `*`
- `nullptr`
- Pointers and arrays, pointer arithmetic
- `const int*` versus `int* const`

### 8.3 References
- A reference is another name for an existing object
- It must be initialized and can never be re-bound
- Pass by reference and by `const&`
- `auto&` in range-based loops

| | Pointer | Reference |
|---|---|---|
| Can be empty | Yes (`nullptr`) | No |
| Can change target | Yes, unless the pointer is `const` | No |
| Accessing the value | `*p` | Directly |

```cpp
#include <iostream>

void doubleByRef(int& value) { value *= 2; }

void doubleByPtr(int* value)
{
    if (value != nullptr) {
        *value *= 2;
    }
}

int main()
{
    int speed = 50;
    doubleByRef(speed);   // 100
    doubleByPtr(&speed);  // 200
    std::cout << speed << " at " << &speed << '\n';
    return 0;
}
```

### 8.4 Dynamic memory (overview)
- `new` and `delete`
- Memory leaks and dangling pointers
- In modern code prefer `std::vector` and smart pointers

> [!CAUTION]
> | Mistake | Why | Fix |
> |---|---|---|
> | Dereferencing an uninitialized pointer | It holds an invalid address | Start with `nullptr` or a valid address |
> | Returning a local variable's address | The variable dies with the function | Return the value itself |
> | `int* a, b;` | Only `a` is a pointer | Declare one variable per line |

📚 **Sources:** [Pointers](https://en.cppreference.com/w/cpp/language/pointer) · [References](https://en.cppreference.com/w/cpp/language/reference) · [GeeksforGeeks: Pointers](https://www.geeksforgeeks.org/?p=140144)

### 🏋️ Exercises

#### 🟢 8.1 Swap
Write `swapRef` and `swapPtr` without `std::swap`.
> **Input:** `3 7`  
> **Output:** `7 3`

#### 🟡 8.2 Two Outputs
Implement `void minMax(const std::vector<int>& v, int& mn, int& mx)`. Assume the vector is not empty.
> **Input:** `{4, -2, 9, 0}`  
> **Output:** `-2 9`

#### 🟡 8.3 Calibration
Write a function that uses `auto&` to add an offset to every sample.
> **Input:** `{1.0, 2.0}`, offset `0.5`  
> **Output:** `1.5 2.5`

#### 🔴 8.4 Pointer Traversal
Write `int sum(const int* data, std::size_t n)` using pointer arithmetic only, without `[]`.
> **Input:** `{1, 2, 3, 4}`  
> **Output:** `10`

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="s9"></a>

## 🏷️ Module 9: `enum` and `namespace`

> **Goal:** Make code more readable and prevent name clashes.

### 9.1 Enumerations
- The "magic number" problem
- Plain `enum` and `enum class`
- Underlying values and `static_cast`
- Using enums with `switch`
- Why `enum class` is safer: scoped names and no implicit conversion to integers

### 9.2 Namespaces
- Declaration and the `::` operator
- Nested namespaces
- `using` declarations and `using namespace`

> [!IMPORTANT]
> Never put `using namespace std;` in a header. The names leak into every file that includes it.

```cpp
#include <iostream>

namespace motor {
    enum class State { Stopped, Running, Fault };

    void print(State state)
    {
        switch (state) {
            case State::Stopped: std::cout << "Stopped\n"; break;
            case State::Running: std::cout << "Running\n"; break;
            case State::Fault:   std::cout << "Fault\n";   break;
        }
    }
}

int main()
{
    motor::print(motor::State::Running);
    return 0;
}
```

📚 **Sources:** [enum](https://en.cppreference.com/w/cpp/language/enum) · [namespace](https://en.cppreference.com/w/cpp/language/namespace)

### 🏋️ Exercises

#### 🟢 9.1 Traffic Light
With `enum class Light`, write a function returning the next state.
> **Sequence:** `Red → Green → Yellow → Red`

#### 🟡 9.2 Two Namespaces
In `series` and `parallel`, write functions with the same name: `resistance(double, double)`.
> **Input:** `6 3`  
> **Output:** `series=9 parallel=2`

#### 🟡 9.3 Motor State Machine
States: `Stopped`, `Running`, `Fault`. Commands: `s` (start), `t` (stop), `f` (fault), `r` (reset). Only `r` leaves `Fault`, returning to `Stopped`. Invalid commands change nothing.

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Running: s
    Running --> Stopped: t
    Stopped --> Fault: f
    Running --> Fault: f
    Fault --> Stopped: r
```

> **Commands:** `s f s r`  
> **States:** `Running Fault Fault Stopped`

#### 🔴 9.4 Sensor Library
In namespace `sensor`, create `enum class Type { Temperature, Voltage }` and a function returning the unit. Split the code into `sensor.hpp`, `sensor.cpp` and `main.cpp`.
> **Input:** `Type::Temperature`, then `Type::Voltage`  
> **Output:** `C`, then `V`

<p align="right"><a href="#top">⬆ Back to top</a></p>

---

<a id="appendix"></a>

## 🌉 Appendix: `struct`, the Bridge to OOP

Before meeting `class`, practise grouping related data.

```cpp
#include <iostream>
#include <string>

struct Motor {
    std::string name;
    int rpm;
};

int main()
{
    Motor left{"left", 1200};
    std::cout << left.name << ": " << left.rpm << " rpm\n";
    return 0;
}
```

**Topics:** defining a `struct`, access with `.` and `->`, vectors of structs, passing by `const&`.

## 🧰 Companion Skills

| Skill | What to practise |
|---|---|
| 🐞 Debugging | Breakpoints, stepping and watching variables in VS Code or `gdb` |
| ✍️ Code style | Consistent indentation and naming |
| 🌿 Git and GitHub | `clone`, `add`, `commit`, `push` |
| 🔢 Bitwise operators | `& \| ^ ~ << >>`, after Module 5, for microcontroller registers |

<a id="project"></a>

## 🏆 Final Project: Sensor Monitoring System

Build a console program that reads temperature and voltage data, stores it in a `vector`, computes statistics and shows alarm status. Use functions, references, `enum class` and `namespace`.

| Assessment criterion | Weight |
|---|:-:|
| Correct behaviour | 40% |
| Structure and functions | 25% |
| Readability | 20% |
| Handling invalid input | 15% |

## ⏭️ Next Step: OOP
Classes and objects, encapsulation, constructors and destructors, inheritance and polymorphism.

<a id="resources"></a>

## 📚 Resources

| Resource | Best for |
|---|---|
| [cppreference](https://cppreference.com/) | Precise language reference |
| [GeeksforGeeks](https://www.geeksforgeeks.org/) | Tutorials and examples |
| [Stack Overflow](https://stackoverflow.com/questions) | Questions and answers |
| [Codeforces](https://codeforces.com/) | Extra algorithm practice |
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Good coding practice |
| [ROS 2 C++ tutorial](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) | Robotics, after learning OOP |
| [NVIDIA Robotics Research](https://www.nvidia.com/en-us/research/robotics/) | Research in robotics |

---

<div align="center">

**Happy coding! ⚡**

<a href="#top">⬆ Back to top</a>

</div>
