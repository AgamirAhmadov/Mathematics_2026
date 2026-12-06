# Limits of Sequences and Functions

## Question

### Exercise 1. Dominant Terms in a Sequence
Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

> **Why this exercise:** introduces the idea of a dominant term and teaches how to simplify the behavior of expressions for large arguments.


## Solution

---

### 1. Compute the Limit by Factoring Out the Highest Power of $n$

The highest degree of $n$ appearing in both the numerator and the denominator is $n^2$. Factor out $n^2$ from both polynomials (equivalently, divide every term in the numerator and denominator by $n^2$ for $n \ge 1$):

$$
\lim_{n\to\infty}\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \lim_{n\to\infty}\frac{n^2\left(4 - \dfrac{3}{n} + \dfrac{1}{n^2}\right)}{n^2\left(2 + \dfrac{5}{n} - \dfrac{7}{n^2}\right)}
$$

Cancel the common factor $n^2$:

$$
= \lim_{n\to\infty}\frac{4 - \dfrac{3}{n} + \dfrac{1}{n^2}}{2 + \dfrac{5}{n} - \dfrac{7}{n^2}}
$$

Now apply the standard null-sequence limits $\lim_{n\to\infty} \dfrac{1}{n} = 0$ and $\lim_{n\to\infty} \dfrac{1}{n^2} = 0$ along with the quotient limit law (since the denominator approaches $2 \neq 0$):

$$
= \frac{4 - 3(0) + 0}{2 + 5(0) - 7(0)} = \frac{4}{2} = 2
$$

- **Result:**
  $$
  \lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = 2
  $$

---

### 2. Why the Highest-Degree Terms Determine the Result

- **Explanation & Reasoning:**
  As $n$ grows without bound ($n \to \infty$), different powers of $n$ grow at vastly different rates: $n^2$ grows much faster than $n^1$, which in turn grows faster than the constant $n^0 = 1$. Factoring out $n^2$ reveals each lower-degree term's **relative size** compared to the leading term:
  $$
  \frac{-3n}{n^2} = -\frac{3}{n} \to 0, \qquad \frac{1}{n^2} \to 0, \qquad \frac{5n}{n^2} = \frac{5}{n} \to 0, \qquad \frac{-7}{n^2} \to 0
  $$
  Because every lower-degree term becomes an arbitrarily small fraction of $n^2$ for sufficiently large $n$, the numerator behaves asymptotically like $4n^2$ and the denominator behaves asymptotically like $2n^2$. Their ratio therefore approaches the ratio of their leading coefficients, $\frac{4n^2}{2n^2} = \frac{4}{2} = 2$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
