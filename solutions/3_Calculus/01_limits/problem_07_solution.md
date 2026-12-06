# Limits of Sequences and Functions

## Question

### Exercise 7. Limit at a Point and Canceling a Factor
Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

> **Why this exercise:** separates the concept of a limit from the value of a function at a point.


## Solution

---

### 1. Check Direct Substitution (Indeterminate Form)

First test substituting $x = 3$ directly into the numerator and denominator:
- Numerator: $3^2 - 4(3) + 3 = 9 - 12 + 3 = 0$
- Denominator: $3 - 3 = 0$

This produces the indeterminate form $\frac{0}{0}$, which tells us that $x = 3$ is a shared root of both polynomials and that $(x - 3)$ is a common factor we can factor out and cancel.

---

### 2. Factor the Numerator and Cancel $(x - 3)$

Factor the quadratic expression $x^2 - 4x + 3$ by finding two numbers that multiply to $+3$ and add to $-4$ (namely $-3$ and $-1$):

$$
x^2 - 4x + 3 = (x - 3)(x - 1)
$$

Substitute the factored form into the limit. Because the limit $x \to 3$ examines values of $x$ strictly approaching $3$ ($x \neq 3$), we have $x - 3 \neq 0$, allowing us to divide out the common factor $(x - 3)$:

$$
\lim_{x\to 3}\frac{x^2 - 4x + 3}{x - 3} = \lim_{x\to 3}\frac{(x - 3)(x - 1)}{x - 3} = \lim_{x\to 3}(x - 1)
$$

Now evaluate the limit of the simplified linear function $g(x) = x - 1$ by direct substitution:

$$
\lim_{x\to 3}(x - 1) = 3 - 1 = 2
$$

- **Result:**
  $$
  \lim_{x\to 3}\frac{x^2-4x+3}{x-3} = 2
  $$

---

### 3. Why the Function's Value at $x = 3$ Is Not Needed

- **Explanation & Reasoning:**
  By definition, the limit $\lim_{x \to a} f(x)$ depends **only** on the values of $f(x)$ at points $x$ arbitrarily close to $a$ in a deleted neighborhood ($0 < \lvert x - a \rvert < \delta$), and **never** on what happens at $x = a$ itself:
  1. **Punctured Domain Requirement ($x \neq 3$):** For $f(x) = \dfrac{x^2 - 4x + 3}{x - 3}$, $f(3)$ is completely undefined because division by zero is not permitted. However, for every $x \neq 3$, $f(x)$ agrees identically with the continuous line $g(x) = x - 1$.
  2. **Removable Discontinuity (Hole):** Geometrically, the graph of $f(x)$ is the straight line $y = x - 1$ with a single missing point ("hole") at $(3, 2)$. Whether $(3, 2)$ is missing, filled in at $(3, 2)$, or redefined to a completely different height such as $f(3) = 100$, the points on the curve approaching $x = 3$ from both sides still converge to the exact same height $y = 2$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
