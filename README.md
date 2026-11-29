# Object-Oriented Programming (C++) — Unit V Assignment

- **Student Name:** Anushka Ramchandra Bobade
- **PRN:** 125UAD1113
- **ROLL NO:** AD2103
- **Class / Division:** S.Y B.Tech (AIDS) / Division - A
- **Course Name:** Object Oriented Programming in C++
- **Course Code:** ADPC303

**Unit Scope:** Unit V – Exception Handling and Templates

## 📁 Repository Structure & Program Directory

| Source File | Topic / Problem Statement | Brief Description |
| :--- | :--- | :--- |
| `Program_01.cpp` | 1. Checked Division (`try`, `throw`, `catch`) | Validates denominator before division and catches `std::invalid_argument` on division by zero. |
| `Program_02.cpp` | 2. Built-in Exception Values & Catch-All | Demonstrates throwing primitive types (`int`, `double`) and handling unmatched exceptions with `catch(...)`. |
| `Program_03.cpp` | 3. Marks Validation Using Standard Exception | Validates marks within `0..100` and throws `std::out_of_range`, caught by `const std::exception&`. |
| `Program_04.cpp` | 4. Custom Exception: Insufficient Balance | Defines a custom `InsufficientBalance` exception derived from `std::runtime_error` to protect account state. |
| `Program_05.cpp` | 5. Propagation, Rethrow & RAII | Demonstrates stack unwinding, automatic destructor cleanup (`Guard`), and bare `throw;` to rethrow exceptions. |
| `Program_06.cpp` | 6. Checked Library Access | Uses `std::vector::at()` for bounds-checked element access and handles `std::out_of_range`. |
| `Program_07.cpp` | 7. Function Template: Maximum | Implements a generic `maximum<T>()` function template supporting implicit deduction and explicit type arguments. |
| `Program_08.cpp` | 8. Mixed-Type Template Argument Deduction | Uses two template parameters (`T`, `U`) with trailing return type `decltype(a + b)` for mixed-type addition. |
| `Program_09.cpp` | 9. Template Sorting with Deduced Array Extent | Uses a reference-to-array parameter `T (&a)[N]` to deduce array size and sort fixed-size arrays with `std::sort`. |
| `Program_10.cpp` | 10. Class Template with Default Type | Defines a generic `Box<T = int>` class template supporting default and explicit type instantiation. |
| `Program_11.cpp` | 11. C++17 Class Template Argument Deduction (CTAD) | Infers class template specialization (`Box<int>`, `Box<double>`) directly from constructor arguments. |
| `Program_12.cpp` | 12. User-Defined Deduction Guide Syntax | Demonstrates C++17 user-defined deduction guide syntax `Pair(T, T) -> Pair<T>`. |
| `Program_13.cpp` | 13. Non-Type Parameter & Checked Storage | Implements `Fixed<T, N>` wrapping `std::array<T, N>` with bounds-checked `at()` access. |
| `Program_14.cpp` | 14. Variable Templates & Typed Constants | Defines a typed `pi<T>` variable template evaluated at compile time for different numeric types. |
| `Program_15.cpp` | 15. Checked Generic Stack | Implements a fixed-capacity LIFO `Stack<T, N>` with `static_assert`, `std::overflow_error`, and `std::underflow_error`. |
| `Program_16Mini Project.cpp` | 16. Mini-Project: Score Registry | Integrates class templates, `static_assert`, and standard exceptions (`overflow_error`, `out_of_range`, `underflow_error`) with full normal and failure test coverage. |

---

## 🛠️ How to Compile and Run

To compile and run any program individually using GCC in a terminal (C++17 is required for CTAD in `Program_11.cpp`, deduction guides in `Program_12.cpp`, and `inline constexpr` variables in `Program_14.cpp`):

```bash
# Example for Program 1 (Linux / macOS)
g++ -std=c++17 -Wall -Wextra -pedantic Program_01.cpp -o Program_01
./Program_01

# Example for Program 1 (Windows)
g++ -std=c++17 -Wall -Wextra -pedantic Program_01.cpp -o Program_01.exe
Program_01.exe
