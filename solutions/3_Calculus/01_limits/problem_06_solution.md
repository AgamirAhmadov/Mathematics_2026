# Limits of Sequences and Functions

## Question

### Exercise 6. From a Sequence to a Function — Limit at Infinity
Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

> **Why this exercise:** deliberately transfers a technique from sequence limits to function limits.


## Solution

---

### 1. Compute the Limit by Factoring Out the Dominant Term

Identify the highest power of $x$ in the numerator and denominator, which is $x^2$. For $x \neq 0$, factor out $x^2$ from both polynomials (equivalently, divide every term by $x^2$):

$$
\lim_{x\to\infty}\frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \lim_{x\to\infty}\frac{x^2\left(3 - \dfrac{1}{x} + \dfrac{1}{x^2}\right)}{x^2\left(5 + \dfrac{4}{x} - \dfrac{2}{x^2}\right)}
$$

Cancel the common factor $x^2$:

$$
= \lim_{x\to\infty}\frac{3 - \dfrac{1}{x} + \dfrac{1}{x^2}}{5 + \dfrac{4}{x} - \dfrac{2}{x^2}}
$$

Apply the standard reciprocal limits $\lim_{x\to\infty} \dfrac{1}{x} = 0$ and $\lim_{x\to\infty} \dfrac{1}{x^2} = 0$ along with the quotient limit law (since the denominator approaches $5 \neq 0$):

$$
= \frac{3 - 0 + 0}{5 + 4(0) - 2(0)} = \frac{3}{5}
$$

- **Result:**
  $$
  \lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \frac{3}{5}
  $$

---

### 2. Comparison with Exercise 1: What Stays the Same vs. What Changes

| Aspect | Sequence Limit ($n \to \infty$, Exercise 1) | Function Limit ($x \to \infty$, Exercise 6) |
| :--- | :--- | :--- |
| **Domain of Variable** | Discrete natural numbers $n \in \mathbb{N}$ ($n = 1, 2, 3, \dots$) | Continuous real numbers $x \in \mathbb{R}$ (all sufficiently large reals) |
| **Direction of Infinity** | Only $+\infty$ (since $n \in \mathbb{N}$ grows positively) | Can distinguish $x \to +\infty$ and $x \to -\infty$ (though both give $\frac{3}{5}$ here) |
| **Domain Restrictions** | Polynomial denominator $2n^2 + 5n - 7 \neq 0$ for all $n \in \mathbb{N}$ | Real roots of $5x^2 + 4x - 2 = 0$ exist at $x = \frac{-2 \pm \sqrt{14}}{5}$, avoided once $\lvert x \rvert > 1$ |
| **Algebraic Technique** | Factor out highest power $n^2$ and cancel | Factor out highest power $x^2$ and cancel (identical algebra) |
| **Core Asymptotic Principle** | Lower-degree terms $\frac{1}{n}, \frac{1}{n^2} \to 0$; ratio approaches leading coefficients | Lower-degree terms $\frac{1}{x}, \frac{1}{x^2} \to 0$; ratio approaches leading coefficients |

#### What Stays the Same
1. **Identical Algebraic Simplification:** Factoring out the highest power ($n^2$ or $x^2$) and canceling it is purely an algebraic identity valid whenever the variable is nonzero.
2. **Dominance of Leading Terms:** For both discrete $n$ and continuous $x$, reciprocal powers $\frac{1}{x^k}$ ($k \ge 1$) vanish as the argument grows without bound, leaving the ratio of leading coefficients ($\frac{4}{2} = 2$ in Exercise 1; $\frac{3}{5}$ here) as the exact limit.
3. **Limit Laws:** Sum, difference, product, and quotient limit rules operate in the exact same way once each piece converges to a finite value with a nonzero denominator.

#### What Changes Moving from $n$ to $x$
1. **Continuous vs. Discrete Approach:** Instead of stepping through isolated integers $n = 1, 2, 3, \dots$, the variable $x$ ranges continuously over all real numbers beyond a threshold $M$ ($x > M$ or $\lvert x \rvert > M$).
2. **Two Possible Directions of Infinity:** For sequences, $n \to \infty$ always means $n \to +\infty$. For real functions, $x \to \infty$ can split into $x \to +\infty$ and $x \to -\infty$ (here, even powers $x^2$ have the same sign for large positive and negative $x$, so both directional limits equal $\frac{3}{5}$, defining the horizontal asymptote $y = \frac{3}{5}$).
3. **Real Singularities:** A rational function of $x$ may have real vertical asymptotes where the denominator equals zero (here at $x = \frac{-2 \pm \sqrt{14}}{5} \approx 0.348, -1.148$), whereas a sequence only evaluates at integer indices; however, for sufficiently large $\lvert x \rvert$, all real roots lie behind us and the function is smooth and well-defined.

---

### 3. Explanation & Reasoning

- **Explanation & Reasoning:**
  Transferring the dominant-term method from sequences to functions works because the asymptotic hierarchy of powers ($x^2 \gg x \gg 1$) depends on magnitude growth rather than whether the input takes integer or real values. Dividing numerator and denominator by $x^2$ isolates the finite ratio $\frac{3}{5}$ from vanishing $O(1/x)$ perturbations, establishing that the graph of $f(x) = \frac{3x^2-x+1}{5x^2+4x-2}$ approaches the horizontal asymptote $y = \frac{3}{5}$ as $x \to \pm\infty$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
