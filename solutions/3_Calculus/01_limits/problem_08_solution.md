# Limits of Sequences and Functions

## Question

### Exercise 8. A Square Root in a Function Limit
Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

> **Why this exercise:** reinforces transferring the same algebraic technique between two types of limits.


## Solution

---

### 1. Check Direct Substitution (Indeterminate Form)

First test substituting $x = 4$ directly into the numerator and denominator:
- Numerator: $\sqrt{4} - 2 = 2 - 2 = 0$
- Denominator: $4 - 4 = 0$

This produces the indeterminate form $\frac{0}{0}$, showing that the root $\sqrt{x} - 2$ is hiding the same vanishing factor $(x - 4)$ present in the denominator.

---

### 2. Rationalize the Numerator and Cancel the Common Factor

Multiply both the numerator and the denominator by the conjugate of the numerator, $\sqrt{x} + 2$ (which is strictly positive near $x = 4$, specifically $\sqrt{4} + 2 = 4 \neq 0$):

$$
\lim_{x\to 4}\frac{\sqrt{x}-2}{x-4} = \lim_{x\to 4}\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)}
$$

Apply the difference-of-squares identity $(A - B)(A + B) = A^2 - B^2$ to the numerator:

$$
= \lim_{x\to 4}\frac{(\sqrt{x})^2 - 2^2}{(x-4)(\sqrt{x}+2)} = \lim_{x\to 4}\frac{x - 4}{(x-4)(\sqrt{x}+2)}
$$

Because $x \to 4$ considers values of $x$ strictly approaching $4$ ($x \neq 4$), we have $x - 4 \neq 0$ and can cancel the common factor $(x - 4)$:

$$
= \lim_{x\to 4}\frac{1}{\sqrt{x}+2}
$$

Now evaluate the limit by direct substitution (since $f(x) = \sqrt{x}$ is continuous at $x = 4$):

$$
= \frac{1}{\sqrt{4} + 2} = \frac{1}{2 + 2} = \frac{1}{4}
$$

- **Result:**
  $$
  \lim_{x\to 4}\frac{\sqrt{x}-2}{x-4} = \frac{1}{4}
  $$

---

### 3. Comparison with Exercise 3 ($\lim_{n\to\infty} (\sqrt{n^2+5n} - n) = \frac{5}{2}$)

| Aspect | Exercise 3 (Sequence Limit at $\infty$) | Exercise 8 (Function Limit at $x = 4$) |
| :--- | :--- | :--- |
| **Original Expression** | $\sqrt{n^2 + 5n} - n$ | $\dfrac{\sqrt{x} - 2}{x - 4}$ |
| **Type of Indeterminacy** | $\infty - \infty$ (difference of two diverging terms) | $\frac{0}{0}$ (quotient of two vanishing terms) |
| **Conjugate Multiplier** | $\dfrac{\sqrt{n^2 + 5n} + n}{\sqrt{n^2 + 5n} + n}$ | $\dfrac{\sqrt{x} + 2}{\sqrt{x} + 2}$ |
| **Algebraic Transformation** | $(\sqrt{n^2+5n})^2 - n^2 = 5n$ (cancels dominant $n^2$) | $(\sqrt{x})^2 - 2^2 = x - 4$ (reveals factor $x - 4$) |
| **Denominator Behavior** | Turns into positive sum $\sqrt{n^2+5n} + n \sim 2n$ | Gains nonzero factor $\sqrt{x} + 2 \to 4$ |
| **Final Step** | Divide out dominant power $n$ to get $\frac{5}{2}$ | Cancel vanishing factor $(x - 4)$ to get $\frac{1}{4}$ |

---

### 4. Explanation & Reasoning

- **Explanation & Reasoning:**
  Although Exercise 3 involves a sequence at infinity ($\infty - \infty$) and Exercise 8 involves a function at a finite point ($\frac{0}{0}$), both limits stall because a square root traps a linear term inside a radical, preventing direct algebraic cancellation. Multiplying by the conjugate $A + B$ exploits the identity $(A - B)(A + B) = A^2 - B^2$ to square away the radical in the numerator—eliminating the $n^2$ cancellation in Exercise 3 and exposing the hidden $(x - 4)$ factor in Exercise 8—while replacing subtraction with addition ($A + B > 0$) in the denominator so that no new zero or cancellation is introduced, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
