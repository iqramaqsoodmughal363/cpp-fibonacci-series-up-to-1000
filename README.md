# 🔢 Fibonacci Series up to 1000 in C++

> A C++ program that generates and prints the Fibonacci series up to the limit of 1000 using an iterative while loop.

---

## 📋 Overview

This program demonstrates the generation of the Fibonacci series up to a fixed limit (1000). It starts with 0 and 1, then generates subsequent numbers by adding the previous two numbers, continuing while the sum is less than 1000.

**Fibonacci Sequence:**  
`0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987`

---

## ✨ Features

- ✅ Generates Fibonacci series up to the limit 1000
- ✅ Uses iterative while loop for efficient generation
- ✅ Handles the base cases (0 and 1)
- ✅ Simple and clean implementation
- ✅ Prints space-separated series in a single line

---

## 🧮 Program Logic & Execution Flow

1. The program initializes:
   - `fib1 = 0` (first term)
   - `fib2 = 1` (second term)
   - `fib3 = 1` (will store the next term)
2. It prints the first two terms: `0 1`
3. A `while` loop runs as long as `fib1 + fib2 < 1000`:
   - `fib3 = fib1 + fib2` (calculate next term)
   - `fib1 = fib2` (shift first variable)
   - `fib2 = fib3` (shift second variable)
   - Print `fib3`
4. The loop stops when the next term would be ≥ 1000.

---

## 💻 Sample Output
The Fibonacci Series is follows :
0 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987



---

## 🛠️ How to Compile and Run (Windows & Linux)

Follow the instructions below based on your operating system.

### 🪟 For Windows Users (Using MinGW/G++ or any C++ compiler)
| Step | Command |
| :---: | :--- |
| **1. Compile** | `g++ fibonacci_series.cpp -o fibonacci_series.exe` |
| **2. Run** | `fibonacci_series.exe` |

> **Note:** If `g++` is not recognized, make sure MinGW is installed and added to your System PATH.

---

### 🐧 For Linux / macOS Users (Terminal)
| Step | Command |
| :---: | :--- |
| **1. Compile** | `g++ fibonacci_series.cpp -o fibonacci_series` |
| **2. Run** | `./fibonacci_series` |

> **Prerequisite:** Ensure GCC/G++ is installed on your system. (On Linux: `sudo apt install g++` | On macOS: `xcode-select --install`)

---

## 📂 Project Structure
cpp-fibonacci-series-up-to-1000/
│
├── fibonacci_series.cpp # Main source code file
└── README.md # Project documentation (this file)



---

## 👩‍💻 Author

**Iqra Maqsood Mughal**  
*C++ Developer | Programming Enthusiast*

---

## 📅 Date

**August 2, 2026**

---

## 📄 License

This project is open-source and intended for educational purposes.
