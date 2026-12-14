# Code Review Notes — Assiut University Training (Newcomers)

> **Scope:** Read-only audit of all **58 `.cpp` files** across `Sheet_1` (26), `Contest #1` (9), and `Sheet_2 (Loops)` (23), verified with `g++ 13.3.0 -std=c++17 -fsyntax-only -Wall -Wextra`. No source code files were modified.

---

## 1. Solution Style & Recurring Patterns

1. **Header evolution across sheets**
   - `Sheet_1` (`A`–`Y`) and `Contest #1` (`A`–`C`) include explicit headers (`<iostream>`, `<math.h>`, `<algorithm>`, `<string>`, `<iomanip>`). Many of these files repeat `<math.h>`, `<algorithm>`, and `<string>` as boilerplate even when none of their symbols are used (e.g., `Sheet_1/I` through `Y`, `Contest #1/A` through `C`).
   - `Sheet_1/Z - Hard Compare.cpp` is the only file using `<cmath>` and inline step-by-step comments.
   - Starting at `Contest #1/D - Ali Baba and Puzzles.cpp` through `Contest #1/I` and all 23 files in `Sheet_2 (Loops)`, **29 of 58 files** switch to `#include <bits/stdc++.h>`.
   - Redundant extra includes appear alongside `<bits/stdc++.h>` in `Contest #1/F`–`I` (`#include <bitset>`, unused) and `Sheet_2 (Loops)/G-Factorial.cpp` (`#include <math.h>`, unused).

2. **Global namespace & single-function structure**
   - All 58 files use `using namespace std;`.
   - 57 of 58 files place all logic inside `main()`. Only `Sheet_2 (Loops)/U-Some-Sums.cpp` extracts a helper function (`int gitSum(int m)`).

3. **Standard I/O habits**
   - Solutions use standard `cin` / `cout` without `ios::sync_with_stdio(false); cin.tie(nullptr);`.
   - Many loop-based solutions use `endl` inside loops (`Sheet_2 (Loops)`: `A`, `B`, `F`, `K`, `N`, `O`, `P`, `Q`, `R`, `S`, `T`, `V`, `W`), which flushes the output buffer on every line.

4. **Leftover commented-out attempts**
   - Five files retain commented-out drafts or debug statements:
     - `Sheet_1/M - Capital or Small or Digit.cpp` (line 10)
     - `Sheet_1/N - Char.cpp` (lines 10–17, leaving an empty `if` block on lines 11–14)
     - `Sheet_1/X - Two intervals.cpp` (lines 10–33)
     - `Contest #1/A - Winter Sale.cpp` (line 12)
     - `Sheet_2 (Loops)/C-Even,_Odd,_Positive_and_Negative.cpp` (lines 3–27, documenting a clean refactor from an $O(N)$-space array to an $O(1)$-space streaming loop)

5. **File & folder naming consistency**
   - `Sheet_1/` and `Contest #1/` use `Letter - Name.cpp` with spaces.
   - `Sheet_2 (Loops)/` mixes formats: `A-1_to_N.cpp`, `J-Primes from_1_to_n.cpp`, `M_Lucky_Numbers.cpp`, `N-Numbers-Histogram.cpp`, `W-Shape3.cpp`.
   - Spaces, parentheses, and `#` in directory names (`Contest #1`, `Sheet_2 (Loops)`) require shell quoting and URL encoding in Markdown links.

---

## 2. Compiler & Portability Findings

Running `g++ -std=c++17 -fsyntax-only -Wall -Wextra` across all 58 files exits with status `0` on GCC 13.3.0, producing 2 warnings and highlighting 4 portability issues:

| File | Line(s) | Observation |
| :--- | :---: | :--- |
| `Sheet_2 (Loops)/U-Some-Sums.cpp` | 13 | `main()` declared without `int` return type (`warning: ISO C++ forbids declaration of 'main' with no type [-Wreturn-type]`). Rejected by `-pedantic-errors`, Clang, and MSVC. |
| `Sheet_2 (Loops)/V-PUM.cpp` | 3 | `main()` declared without `int` return type (same `-Wreturn-type` warning). |
| `Sheet_2 (Loops)/N-Numbers-Histogram.cpp` | 8 | `int Numbers[HowManyNum];` uses a C99 variable-length array (VLA), a non-standard GCC extension in C++ that risks stack overflow for large inputs. |
| `Sheet_2 (Loops)/Q-Digits.cpp` | 7 | `int Numbers[HowManyNum];` uses a non-standard C++ VLA. |
| `Contest #1/D`–`I` & `Sheet_2 (Loops)/A`–`W` | 1 | `#include <bits/stdc++.h>` (29 files) is GCC/libstdc++-specific and unavailable by default on MSVC and Apple Clang. |
| `Sheet_1/E`–`Y`, `Contest #1/A`–`C`, `Sheet_2 (Loops)/G` | 2–4 | Uses C header `<math.h>` rather than C++ `<cmath>`. |

---

## 3. Logic, Edge-Case & Precision Risks

| File | Line(s) | Factual Issue / Risk |
| :--- | :---: | :--- |
| `Sheet_2 (Loops)/W-Shape3.cpp` | 25–41 | In the inverted lower half of the diamond, `for (int i = temp; i > temp; i++)` is immediately false so zero leading spaces are printed, and `j` starts at `Numbers` instead of `Numbers - 1`, printing two extra `*` characters on every bottom row. |
| `Contest #1/G - Katryoshka.cpp` | 8–25 | The three branches check `e < m && e < b`, `e > m && m <= b`, and `e > b && b <= m`. Whenever `e == m` or `e == b` (for example `e == m == b` or `e == m < b`), none of the three branches run, skipping the `1 eye + 1 mouth + 1 body` combination. |
| `Contest #1/H - Data Type Guessing.cpp` | 8–11 | Line 11 checks `(-2147483648 <= d) && (d <= 2147483648)`. The maximum signed 32-bit `int` is `2147483647` ($2^{31} - 1$), not `2147483648` ($2^{31}$), misclassifying `2147483648` as `int`. Also, `double d = (a * b) / c` stores an integer-division result in `double` (and `a * b` can overflow 64-bit `long long` if inputs exceed 32-bit ranges). |
| `Contest #1/I - Lucky Numbers.cpp` | 8 | Evaluates `(a%10)%(a/10)==0 || (a/10)%(a%10)==0`. For 2-digit multiples of 10 (`10..90`), short-circuiting prevents division by zero because `0 % (a / 10) == 0` is true; however, any 1-digit input (`0..9`) triggers division by zero (`a / 10 == 0`). |
| `Sheet_1/M - Capital or Small or Digit.cpp` | 15 | `if ((int)a >= 65 && (int)a <= 122)` includes non-letter ASCII characters `91`–`96` (`[ \ ] ^ _ \``), printing `ALPHA` without a case label for those inputs. Same range check appears in `Sheet_1/N - Char.cpp` (line 15). |
| `Sheet_1/U - Float or int.cpp` | 8–14 | Uses 32-bit `float` and `(int)x`; limited to ~7 digits of precision, can display binary floating-point rounding artifacts in `floatx`, and overflows `(int)x` outside 32-bit signed `int` range. |
| `Sheet_1/W - Mathematical Expression.cpp` | 8, 35, 41 | Uses 32-bit `int` for `x`, `y`, `r`; large products `x * y` can overflow `int` (same for `Sheet_1/O - Calculator.cpp`, which also assumes `b != 0` on `/`). |
| `Sheet_1/Z - Hard Compare.cpp` | 10 | Uses `double` `log(A) * B > log(C) * D`; for nearly equal values, `double` rounding can flip strict comparisons (`long double` + `logl` reduces precision risk). |
| `Sheet_2 (Loops)/H-One_Prime.cpp` | 7–17 | Loop `for (int i = 2; i < n; i++)` never executes for `n <= 1`, leaving `counter == 0` and printing `YES` for `0`, `1`, or negative numbers. |
| `Sheet_2 (Loops)/I-Palindrome.cpp` | 8–16 | Parses input with `stoi` (`int` overflow risk for values $> 2^{31}-1$) and iterates `firstNumber.size()` times even if the string has leading zeros (shifting `reverse` by extra powers of 10). |
| `Sheet_2 (Loops)/L-GCD.cpp` | 5–12 | `gcd` is uninitialized; if `min(number1, number2) < 1`, the loop does not run and printing `gcd` is undefined behavior. |
| `Sheet_2 (Loops)/D-Fixed_Password.cpp` & `R-Sequence-of-Numbers-and-Sum.cpp` | 6 / 6–8 | Loops do not check `cin` stream status (`while (cin >> ...)`), so unexpected EOF before the sentinel value can cause an infinite loop. |
| `Sheet_2 (Loops)/V-PUM.cpp` | 6–16 | Outer `for (int i = 1; i <= n; i++)` is redundant: the inner `while (counter < n)` completes all `n` lines during `i = 1`, and remaining iterations are no-ops. |

---

## 4. Time & Space Complexity Observations

| File | Current Complexity | Observation |
| :--- | :---: | :--- |
| `Sheet_1/R - Age in Days.cpp` | $O(\text{days} / 365)$ time | Uses repeated subtraction `while` loops instead of $O(1)$ division and modulo. |
| `Sheet_2 (Loops)/H-One_Prime.cpp` | $O(N)$ time | Checks every divisor up to $N - 1$ instead of stopping at $\lfloor\sqrt{N}\rfloor$. |
| `Sheet_2 (Loops)/J-Primes from_1_to_n.cpp` | $O(N^2)$ time | Inner loop tests all `j < i` without `break` on the first divisor and has a dead `if (i == 2)` check inside a loop that cannot run when `i == 2`. |
| `Sheet_2 (Loops)/K-Divisors.cpp` | $O(N)$ time | Scans all `1..N` instead of collecting divisor pairs in $O(\sqrt{N})$. |
| `Sheet_2 (Loops)/L-GCD.cpp` | $O(\min(a, b))$ time | Linear scan instead of Euclidean algorithm ($O(\log(\min(a, b)))$). |
| `Sheet_2 (Loops)/N-Numbers-Histogram.cpp` & `Q-Digits.cpp` | $O(N)$ space | Buffers all input elements in a VLA before processing, even though each item can be output immediately in $O(1)$ space. |

---

## 5. Suggested Improvements *(Suggestions Only)*

> All items below are **suggestions** for future cleanup; no repository source files were altered.

- **Suggestion — Fix strict ISO C++ compliance:**
  - Change `main()` to `int main()` in `Sheet_2 (Loops)/U-Some-Sums.cpp` and `Sheet_2 (Loops)/V-PUM.cpp`.
  - Replace VLAs (`int Numbers[HowManyNum];`) in `Sheet_2 (Loops)/N-Numbers-Histogram.cpp` and `Sheet_2 (Loops)/Q-Digits.cpp` with either `std::vector<int>` or single-pass streaming I/O ($O(1)$ space).
- **Suggestion — Resolve logic & boundary bugs:**
  - In `Sheet_2 (Loops)/W-Shape3.cpp`, align the bottom-half space counter (`0..Numbers - 1` spaces) and star count (`2 * j - 1` stars from `j = Numbers` down to `1`).
  - In `Contest #1/G - Katryoshka.cpp`, replace the manual three-way `if/else if` with `long long take = min({e, m, b});` before computing `min(e / 2, b)`.
  - In `Contest #1/H - Data Type Guessing.cpp`, use `INT_MIN` (`-2147483648LL`) and `INT_MAX` (`2147483647LL`) from `<climits>`, and compare integer values directly without routing through `double`.
  - In `Sheet_2 (Loops)/H-One_Prime.cpp`, guard `if (n <= 1)` to output `NO`.
  - In `Sheet_2 (Loops)/L-GCD.cpp`, initialize `gcd = 1` or use `std::gcd(number1, number2)` from `<numeric>` (C++17).
  - In `Sheet_2 (Loops)/D-Fixed_Password.cpp` and `R-Sequence-of-Numbers-and-Sum.cpp`, guard reads with `while (cin >> ...)`.
- **Suggestion — Improve algorithmic & I/O efficiency:**
  - Use $O(1)$ division/modulo in `Sheet_1/R - Age in Days.cpp`.
  - Use $O(\sqrt{N})$ trial division in `H-One_Prime.cpp` and a Sieve of Eratosthenes ($O(N \log \log N)$) in `J-Primes from_1_to_n.cpp`.
  - Replace `endl` inside loops with `'\n'` to avoid unnecessary output flushes.
  - Prefer `<cctype>` (`isdigit`, `isupper`, `islower`, `toupper`, `tolower`) in `Sheet_1/M` and `Sheet_1/N` over raw ASCII ranges.
- **Suggestion — Repository hygiene:**
  - Remove leftover commented-out code blocks and unused headers (`<bitset>`, `<math.h>`).
  - Standardize folder and file naming across sheets (e.g., `Sheet_01_Data_Types`, `Contest_01`, `Sheet_02_Loops`, and consistent `A_Problem_Name.cpp` filenames) to avoid shell-quoting and URL-encoding friction.
