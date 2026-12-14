<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=220&section=header&text=Assiut%20University%20Training&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Newcomers%20C%2B%2B%20Solutions%20%E2%80%A2%20Sheets%20%26%20Contests&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Assiut University Training - Newcomers Banner" />

<!-- Badges -->
<p>
  <img src="https://img.shields.io/badge/Language-C%2B%2B-396685?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=21384A" alt="Language: C++" />
  <img src="https://img.shields.io/badge/Compiler-GCC%20(g%2B%2B)-396685?style=for-the-badge&logo=gnu&logoColor=white&labelColor=21384A" alt="Compiler: GCC (g++)" />
  <img src="https://img.shields.io/badge/Solutions-58%20Files-79ADAD?style=for-the-badge&labelColor=21384A" alt="58 C++ Solutions" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Apache%202.0-79ADAD?style=for-the-badge&logo=apache&logoColor=white&labelColor=21384A" alt="License: Apache 2.0" />
  </a>
</p>

<p>
  <a href="#-overview">Overview</a> •
  <a href="#-contents-catalog">Contents Catalog</a> •
  <a href="#-languages--tools">Languages &amp; Tools</a> •
  <a href="#-project-structure">Project Structure</a> •
  <a href="#-how-to-use--run-a-solution">How to Run</a> •
  <a href="#-code-review-notes">Code Review</a> •
  <a href="#-author">Author</a>
</p>

</div>

---

## 🎯 Overview

A collection of standalone **C++** solutions written while practicing the **Assiut University Training — Newcomers** competitive programming curriculum.

Every file in this repository is a self-contained single-file C++ program reading from standard input (`stdin`) and writing to standard output (`stdout`), organized by training sheet and contest:

- **58 C++ source files** across **3 directories** (`Sheet_1`, `Contest #1`, and `Sheet_2 (Loops)`).
- Covers foundational competitive programming concepts: basic I/O, data types, arithmetic & modular math, conditionals, bitwise XOR, greedy case analysis, loops, number theory basics, and ASCII pattern generation.
- Licensed under the [Apache License 2.0](./LICENSE).

---

## 📚 Contents Catalog

| Folder | Range | Files | Verified Topics Covered |
| :--- | :---: | :---: | :--- |
| [`Sheet_1`](./Sheet_1) | `A` – `Z` | **26** | Basic I/O, primitive data types, arithmetic, circle area & formatting (`setprecision`), `floor`/`ceil`/`round`, conditionals, multiples, `min`/`max`, strings, ASCII classification & case conversion, intervals, sorting 3 numbers, last 2 digits (modular arithmetic), logarithmic power comparison |
| [`Contest #1`](./Contest%20%231) | `A` – `I` | **9** | Discount/reverse percentage, divisibility checks, cyclic alphabet wrap, arithmetic puzzles, interval parity sweep, bitwise XOR (`^`), greedy resource counting, numeric type range classification, two-digit divisibility |
| [`Sheet_2 (Loops)`](./Sheet_2%20%28Loops%29) | `A` – `W` | **23** | Counting & filtering loops, parity/sign tallies, password validation loop, maximum tracking, multiplication table, factorials, primality checks, palindromes, divisors, GCD, lucky numbers, histograms, digit extraction, digit-sum helper function, ASCII pyramids & shapes |
| **Total** | — | **58** | **All standalone `.cpp` files** |

<details>
<summary>📂 <strong>Browse all 26 solutions in <code>Sheet_1</code></strong></summary>

| # | Problem File |
| :-: | :--- |
| A | [`A - Say Hello With C++.cpp`](./Sheet_1/A%20-%20Say%20Hello%20With%20C++.cpp) |
| B | [`B - Basic Data Types.cpp`](./Sheet_1/B%20-%20Basic%20Data%20Types.cpp) |
| C | [`C - Simple Calculator.cpp`](./Sheet_1/C%20-%20Simple%20Calculator.cpp) |
| D | [`D - Difference.cpp`](./Sheet_1/D%20-%20Difference.cpp) |
| E | [`E - Area of a Circle.cpp`](./Sheet_1/E%20-%20Area%20of%20a%20Circle.cpp) |
| F | [`F - Digits Summation.cpp`](./Sheet_1/F%20-%20Digits%20Summation.cpp) |
| G | [`G - Summation from 1 to N.cpp`](./Sheet_1/G%20-%20Summation%20from%201%20to%20N.cpp) |
| H | [`H - Two numbers.cpp`](./Sheet_1/H%20-%20Two%20numbers.cpp) |
| I | [`I - Welcome for you with Conditions.cpp`](./Sheet_1/I%20-%20Welcome%20for%20you%20with%20Conditions.cpp) |
| J | [`J - Multiples.cpp`](./Sheet_1/J%20-%20Multiples.cpp) |
| K | [`K - Max and Min.cpp`](./Sheet_1/K%20-%20Max%20and%20Min.cpp) |
| L | [`L - The Brothers.cpp`](./Sheet_1/L%20-%20The%20Brothers.cpp) |
| M | [`M - Capital or Small or Digit.cpp`](./Sheet_1/M%20-%20Capital%20or%20Small%20or%20Digit.cpp) |
| N | [`N - Char.cpp`](./Sheet_1/N%20-%20Char.cpp) |
| O | [`O - Calculator.cpp`](./Sheet_1/O%20-%20Calculator.cpp) |
| P | [`P - First digit !.cpp`](./Sheet_1/P%20-%20First%20digit%20!.cpp) |
| Q | [`Q - Coordinates of a Point.cpp`](./Sheet_1/Q%20-%20Coordinates%20of%20a%20Point.cpp) |
| R | [`R - Age in Days.cpp`](./Sheet_1/R%20-%20Age%20in%20Days.cpp) |
| S | [`S - Interval.cpp`](./Sheet_1/S%20-%20Interval.cpp) |
| T | [`T - Sort Numbers.cpp`](./Sheet_1/T%20-%20Sort%20Numbers.cpp) |
| U | [`U - Float or int.cpp`](./Sheet_1/U%20-%20Float%20or%20int.cpp) |
| V | [`V - Comparison.cpp`](./Sheet_1/V%20-%20Comparison.cpp) |
| W | [`W - Mathematical Expression.cpp`](./Sheet_1/W%20-%20Mathematical%20Expression.cpp) |
| X | [`X - Two intervals.cpp`](./Sheet_1/X%20-%20Two%20intervals.cpp) |
| Y | [`Y - The last 2 digits.cpp`](./Sheet_1/Y%20-%20The%20last%202%20digits.cpp) |
| Z | [`Z - Hard Compare.cpp`](./Sheet_1/Z%20-%20Hard%20Compare.cpp) |

</details>

<details>
<summary>📂 <strong>Browse all 9 solutions in <code>Contest #1</code></strong></summary>

| # | Problem File |
| :-: | :--- |
| A | [`A - Winter Sale.cpp`](./Contest%20%231/A%20-%20Winter%20Sale.cpp) |
| B | [`B - Memo and Momo.cpp`](./Contest%20%231/B%20-%20Memo%20and%20Momo.cpp) |
| C | [`C - Next Alphabet.cpp`](./Contest%20%231/C%20-%20Next%20Alphabet.cpp) |
| D | [`D - Ali Baba and Puzzles.cpp`](./Contest%20%231/D%20-%20Ali%20Baba%20and%20Puzzles.cpp) |
| E | [`E - Interval Sweep.cpp`](./Contest%20%231/E%20-%20Interval%20Sweep.cpp) |
| F | [`F - Adding Bits.cpp`](./Contest%20%231/F%20-%20Adding%20Bits.cpp) |
| G | [`G - Katryoshka.cpp`](./Contest%20%231/G%20-%20Katryoshka.cpp) |
| H | [`H - Data Type Guessing.cpp`](./Contest%20%231/H%20-%20Data%20Type%20Guessing.cpp) |
| I | [`I - Lucky Numbers.cpp`](./Contest%20%231/I%20-%20Lucky%20Numbers.cpp) |

</details>

<details>
<summary>📂 <strong>Browse all 23 solutions in <code>Sheet_2 (Loops)</code></strong></summary>

| # | Problem File |
| :-: | :--- |
| A | [`A-1_to_N.cpp`](./Sheet_2%20%28Loops%29/A-1_to_N.cpp) |
| B | [`B-Even_Numbers.cpp`](./Sheet_2%20%28Loops%29/B-Even_Numbers.cpp) |
| C | [`C-Even,_Odd,_Positive_and_Negative.cpp`](./Sheet_2%20%28Loops%29/C-Even,_Odd,_Positive_and_Negative.cpp) |
| D | [`D-Fixed_Password.cpp`](./Sheet_2%20%28Loops%29/D-Fixed_Password.cpp) |
| E | [`E-Max.cpp`](./Sheet_2%20%28Loops%29/E-Max.cpp) |
| F | [`F-Multiplication_table.cpp`](./Sheet_2%20%28Loops%29/F-Multiplication_table.cpp) |
| G | [`G-Factorial.cpp`](./Sheet_2%20%28Loops%29/G-Factorial.cpp) |
| H | [`H-One_Prime.cpp`](./Sheet_2%20%28Loops%29/H-One_Prime.cpp) |
| I | [`I-Palindrome.cpp`](./Sheet_2%20%28Loops%29/I-Palindrome.cpp) |
| J | [`J-Primes from_1_to_n.cpp`](./Sheet_2%20%28Loops%29/J-Primes%20from_1_to_n.cpp) |
| K | [`K-Divisors.cpp`](./Sheet_2%20%28Loops%29/K-Divisors.cpp) |
| L | [`L-GCD.cpp`](./Sheet_2%20%28Loops%29/L-GCD.cpp) |
| M | [`M_Lucky_Numbers.cpp`](./Sheet_2%20%28Loops%29/M_Lucky_Numbers.cpp) |
| N | [`N-Numbers-Histogram.cpp`](./Sheet_2%20%28Loops%29/N-Numbers-Histogram.cpp) |
| O | [`O-Pyramid.cpp`](./Sheet_2%20%28Loops%29/O-Pyramid.cpp) |
| P | [`P-Shape-1.cpp`](./Sheet_2%20%28Loops%29/P-Shape-1.cpp) |
| Q | [`Q-Digits.cpp`](./Sheet_2%20%28Loops%29/Q-Digits.cpp) |
| R | [`R-Sequence-of-Numbers-and-Sum.cpp`](./Sheet_2%20%28Loops%29/R-Sequence-of-Numbers-and-Sum.cpp) |
| S | [`S-Sum-of-Consecutive-Odd-Numbers.cpp`](./Sheet_2%20%28Loops%29/S-Sum-of-Consecutive-Odd-Numbers.cpp) |
| T | [`T-Shape-2.cpp`](./Sheet_2%20%28Loops%29/T-Shape-2.cpp) |
| U | [`U-Some-Sums.cpp`](./Sheet_2%20%28Loops%29/U-Some-Sums.cpp) |
| V | [`V-PUM.cpp`](./Sheet_2%20%28Loops%29/V-PUM.cpp) |
| W | [`W-Shape3.cpp`](./Sheet_2%20%28Loops%29/W-Shape3.cpp) |

</details>

---

## 🛠️ Languages & Tools

| Component | Details Verified in Repository |
| :--- | :--- |
| **Language** | **C++** (`58 / 58` source files are `.cpp`) |
| **Standard Library Headers** | `<iostream>`, `<string>`, `<algorithm>`, `<iomanip>`, `<cmath>`, `<math.h>`, `<bitset>` |
| **Compiler-Specific Header** | `<bits/stdc++.h>` (GCC/libstdc++ umbrella header, used in **29 of 58** files: `Contest #1` `D`–`I` and all of `Sheet_2 (Loops)`) |
| **Recommended Compiler** | **GCC (`g++`)** — required out of the box for files using `<bits/stdc++.h>`, GCC variable-length arrays (`N-Numbers-Histogram.cpp`, `Q-Digits.cpp`), and implicit-`int` `main()` (`U-Some-Sums.cpp`, `V-PUM.cpp`) |
| **Build System / External Dependencies** | None — each file compiles independently |

---

## 🗂️ Project Structure

```text
Assiut-University-Training---Newcomers/
├── Contest #1/                          # 9 C++ solutions (A - I)
│   ├── A - Winter Sale.cpp
│   ├── B - Memo and Momo.cpp
│   ├── ...
│   └── I - Lucky Numbers.cpp
├── Sheet_1/                             # 26 C++ solutions (A - Z)
│   ├── A - Say Hello With C++.cpp
│   ├── B - Basic Data Types.cpp
│   ├── ...
│   └── Z - Hard Compare.cpp
├── Sheet_2 (Loops)/                     # 23 C++ solutions (A - W)
│   ├── A-1_to_N.cpp
│   ├── B-Even_Numbers.cpp
│   ├── ...
│   └── W-Shape3.cpp
├── docs/
│   └── code-review.md                   # Detailed factual code review & suggestions
├── LICENSE                              # Apache License 2.0
└── README.md
```

---

## 🚀 How to Use / Run a Solution

### 1. Clone the repository

```bash
git clone https://github.com/omarek386/Assiut-University-Training---Newcomers.git
cd Assiut-University-Training---Newcomers
```

### 2. Compile and run any solution with `g++`

Because several directory and file names contain spaces, parentheses, or `#`, always wrap the source path in quotes.

```bash
# Example 1: Sheet_1
g++ -std=c++17 -O2 "Sheet_1/A - Say Hello With C++.cpp" -o solution
./solution
```

```bash
# Example 2: Contest #1
g++ -std=c++17 -O2 "Contest #1/F - Adding Bits.cpp" -o solution
./solution
```

```bash
# Example 3: Sheet_2 (Loops)
g++ -std=c++17 -O2 "Sheet_2 (Loops)/A-1_to_N.cpp" -o solution
./solution
```

You can also pipe sample input directly from the terminal:

```bash
echo "Omar" | ./solution
# Output: Hello, Omar
```

> **Note:** On **Linux / macOS**, use `./solution`. On **Windows (MinGW-w64 / MSYS2)**, compile with `-o solution.exe` and run `.\solution.exe`. Using **GCC (`g++`)** is recommended because 29 solutions include `<bits/stdc++.h>`, 2 use GCC variable-length arrays, and 2 omit the `int` return type on `main()`.

---

## 🔍 Code Review Notes

A full, file-by-file audit of all 58 C++ source files (read-only — no code files were modified) is documented in [**`docs/code-review.md`**](./docs/code-review.md). Key factual observations are summarized below.

### Recurring Style & Patterns
- **Header transition:** `Sheet_1` (`A`–`Y`) and `Contest #1` (`A`–`C`) include explicit headers (`<iostream>`, `<math.h>`, `<algorithm>`, `<string>`), often as boilerplate even when unused. From `Contest #1/D` onward (**29 / 58 files**), solutions switch to `#include <bits/stdc++.h>`.
- **Single-function layout:** 57 of 58 solutions keep all logic in `main()`; only [`Sheet_2 (Loops)/U-Some-Sums.cpp`](./Sheet_2%20%28Loops%29/U-Some-Sums.cpp) defines a helper function (`gitSum`).
- **Stream I/O:** Standard `cin`/`cout` with `using namespace std;` across all files, and frequent `endl` inside loops (flushing output each iteration).
- **Iterative refinement visible in comments:** Commented-out prior drafts remain in 5 files (e.g., [`Sheet_2 (Loops)/C-Even,_Odd,_Positive_and_Negative.cpp`](./Sheet_2%20%28Loops%29/C-Even,_Odd,_Positive_and_Negative.cpp) refactored from an $O(N)$-space array to an $O(1)$-space streaming loop).

### Highlighted Edge-Case, Portability & Complexity Findings

| Category | Verified Example(s) | Factual Finding |
| :--- | :--- | :--- |
| **Logic / Edge Case** | [`Sheet_2 (Loops)/W-Shape3.cpp`](./Sheet_2%20%28Loops%29/W-Shape3.cpp) | Bottom half uses `for (int i = temp; i > temp; i++)` (never executes, so no leading spaces are printed) and starts `j` at `Numbers` instead of `Numbers - 1` |
| **Logic / Edge Case** | [`Contest #1/G - Katryoshka.cpp`](./Contest%20%231/G%20-%20Katryoshka.cpp) | Branch conditions (`e < m && e < b`, `e > m && m <= b`, `e > b && b <= m`) omit equality cases where `e == m` or `e == b` |
| **Off-by-One Bound** | [`Contest #1/H - Data Type Guessing.cpp`](./Contest%20%231/H%20-%20Data%20Type%20Guessing.cpp) | Checks `d <= 2147483648` instead of `2147483647` ($2^{31} - 1$) for signed 32-bit `int` max |
| **Boundary Input** | [`Sheet_2 (Loops)/H-One_Prime.cpp`](./Sheet_2%20%28Loops%29/H-One_Prime.cpp) | Loop starts at `i = 2; i < n`, so inputs `<= 1` skip the loop and print `YES` |
| **Portability** | [`U-Some-Sums.cpp`](./Sheet_2%20%28Loops%29/U-Some-Sums.cpp), [`V-PUM.cpp`](./Sheet_2%20%28Loops%29/V-PUM.cpp) | `main()` declared without `int` return type (`g++ -Wall` emits `-Wreturn-type`; rejected by strict ISO C++ compilers) |
| **Portability** | [`N-Numbers-Histogram.cpp`](./Sheet_2%20%28Loops%29/N-Numbers-Histogram.cpp), [`Q-Digits.cpp`](./Sheet_2%20%28Loops%29/Q-Digits.cpp) | Non-standard C++ variable-length arrays (`int Numbers[HowManyNum];`) |
| **Complexity** | [`H-One_Prime.cpp`](./Sheet_2%20%28Loops%29/H-One_Prime.cpp), [`J-Primes from_1_to_n.cpp`](./Sheet_2%20%28Loops%29/J-Primes%20from_1_to_n.cpp), [`K-Divisors.cpp`](./Sheet_2%20%28Loops%29/K-Divisors.cpp), [`L-GCD.cpp`](./Sheet_2%20%28Loops%29/L-GCD.cpp), [`R - Age in Days.cpp`](./Sheet_1/R%20-%20Age%20in%20Days.cpp) | Linear/quadratic loops where $O(\sqrt{N})$, $O(N \log \log N)$, $O(\log(\min(a,b)))$, or $O(1)$ formulas apply |

### Suggested Improvements *(Suggestions Only — No Code Modified)*
- **Suggestion:** Add explicit `int main()` to `U-Some-Sums.cpp` and `V-PUM.cpp`, and replace VLAs in `N-Numbers-Histogram.cpp` and `Q-Digits.cpp` with streaming loops ($O(1)$ space) or `std::vector<int>`.
- **Suggestion:** Fix edge cases in `W-Shape3.cpp` (bottom diamond spacing/width), `G - Katryoshka.cpp` (`min({e, m, b})`), `H - Data Type Guessing.cpp` (`INT_MAX = 2147483647`), and `H-One_Prime.cpp` (`n <= 1`).
- **Suggestion:** Replace `endl` inside tight loops with `'\n'`, prefer standard headers (`<cmath>`, `<cctype>`, `<numeric>`) when portability matters, and standardize file/folder naming (avoiding `#` and spaces).

See [**`docs/code-review.md`**](./docs/code-review.md) for the complete breakdown with exact file and line references.

---

## 👤 Author

**Omar Khalifa**

<p>
  <a href="https://github.com/omarek386">
    <img src="https://img.shields.io/badge/GitHub-omarek386-396685?style=for-the-badge&logo=github&logoColor=white&labelColor=21384A" alt="GitHub: omarek386" />
  </a>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Website-omarkhalifa.me-79ADAD?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=21384A" alt="Website: omarkhalifa.me" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=21384A" alt="LinkedIn: Omar Khalifa" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-79ADAD?style=for-the-badge&logo=gmail&logoColor=white&labelColor=21384A" alt="Email: omar@omarkhalifa.me" />
  </a>
</p>

- **GitHub:** [https://github.com/omarek386](https://github.com/omarek386)
- **Website:** [https://omarkhalifa.me](https://omarkhalifa.me)
- **LinkedIn:** [https://linkedin.omarkhalifa.me](https://linkedin.omarkhalifa.me)
- **Email:** [omar@omarkhalifa.me](mailto:omar@omarkhalifa.me)

---

## 📄 License

This repository is licensed under the **Apache License 2.0** — see the [`LICENSE`](./LICENSE) file for full details.

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=120&section=footer&text=Built%20with%20C%2B%2B%20%E2%80%A2%20Omar%20Khalifa&fontSize=16&fontColor=ffffff&fontAlignY=68" width="100%" alt="Footer Banner" />
</div>
