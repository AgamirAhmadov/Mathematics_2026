# Limits of Sequences and Functions

## Question

### Exercise 5. The Classical Limit Leading to the Number $e$
Compute

$$\lim_{n\to\infty}\left(1+\frac1n\right)^n.$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

> **Why this exercise:** connects a central limit with intuition based on concrete terms of a sequence.


## Solution

---

### 1. Value of the Classical Limit

By the standard definition of Euler's number $e$, the sequence $a_n = \left(1 + \dfrac{1}{n}\right)^n$ converges to the irrational constant $e$:

$$\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.718281828\ldots$$

*(Note: Directly substituting $n \to \infty$ produces the indeterminate exponential form $1^\infty$, because the base $1 + \frac{1}{n}$ approaches $1$ from above while the exponent $n$ grows without bound. Neither the base shrinking toward $1$ nor the exponent growing toward $\infty$ wins completely; their competing effects balance out at the finite limit $e$.)*

---

### 2. Numerical Values for Increasing $n$

Compute $a_n = \left(1 + \dfrac{1}{n}\right)^n$ for several increasing values of $n$ and compare each term with $e \approx 2.71828$:

| $n$ | Exact Expression $\left(1 + \dfrac{1}{n}\right)^n$ | Decimal Approximation | Difference from $e$ ($e - a_n$) |
| :--- | :--- | :--- | :--- |
| $1$ | $(1 + 1)^1 = 2^1$ | $2.00000$ | $\approx 0.71828$ |
| $2$ | $\left(1 + \frac{1}{2}\right)^2 = \left(\frac{3}{2}\right)^2 = \frac{9}{4}$ | $2.25000$ | $\approx 0.46828$ |
| $5$ | $\left(1 + \frac{1}{5}\right)^5 = \left(\frac{6}{5}\right)^5 = \frac{7776}{3125}$ | $2.48832$ | $\approx 0.22996$ |
| $10$ | $\left(1 + \frac{1}{10}\right)^{10} = (1.1)^{10}$ | $\approx 2.59374$ | $\approx 0.12454$ |
| $100$ | $\left(1 + \frac{1}{100}\right)^{100} = (1.01)^{100}$ | $\approx 2.70481$ | $\approx 0.01347$ |
| $1000$ | $\left(1 + \frac{1}{1000}\right)^{1000} = (1.001)^{1000}$ | $\approx 2.71692$ | $\approx 0.00136$ |

- **Comparison with the Limit:**
  1. **Monotonic upward approach:** Every computed term is strictly less than $e$, and the values increase steadily as $n$ grows ($2 < 2.25 < 2.48832 < 2.59374 < 2.70481 < 2.71692 < e$).
  2. **Slow convergence rate:** The gap $e - a_n$ shrinks inversely with $n$ (roughly $\frac{e}{2n}$), so even at $n = 1000$, the sequence agrees with $e \approx 2.71828$ only up to two decimal places ($2.71$).

---

### 3. Why a Few Numerical Values Do Not Constitute a Proof

- **Explanation & Reasoning:**
  A limit describes the asymptotic behavior of a sequence across **all** arbitrarily large indices ($n > N$), whereas any finite table checks only a tiny, bounded subset of terms. Specifically, finite numerical checks fail as a mathematical proof for three reasons:
  1. **Behavior beyond tested values is unconstrained:** A sequence can climb steadily for the first thousand or million terms and then diverge to $+\infty$, oscillate, or settle at a different value (for example, $b_n = \left(1 + \frac{1}{n}\right)^n + \frac{n}{10^{100}}$ matches $a_n$ to $97$ decimal places at $n = 1000$ yet diverges to $+\infty$ as $n \to \infty$).
  2. **Boundedness vs. exact limit value:** Even if numerical data suggests a ceiling near $2.72$, calculations alone cannot distinguish convergence to $e \approx 2.7182818\dots$ from convergence to a nearby rational number like $2.7183$ or $2.72$.
  3. **Need for deductive guarantees:** Proving $\lim_{n\to\infty} \left(1 + \frac{1}{n}\right)^n = e$ requires general algebraic and analytic arguments valid for **all** $n \in \mathbb{N}$—such as expanding via the binomial theorem to prove that $a_n$ is strictly increasing and bounded above by $3$ (the monotone convergence theorem), formatted cleanly for GitHub rendering in accordance with [hints.md](
