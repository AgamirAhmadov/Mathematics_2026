# Limits of Sequences and Functions

## Question

### Exercise 11. An n-th Root
Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

> **Why this exercise:** extends the idea of dominance to exponential expressions.


## Solution

---

### 1. Compute the Limit by Factoring Out the Dominant Exponential Term

Compare the two exponential terms inside the $n$-th root: $5^n$ and $2^n$. Because the base $5 > 2 > 0$, $5^n$ grows exponentially faster than $2^n$ as $n \to \infty$.

Factor out the dominant term $5^n$ from inside the $n$-th root:

$$
\lim_{n\to\infty}\sqrt[n]{5^n + 2^n} = \lim_{n\to\infty}\sqrt[n]{5^n\left(1 + \frac{2^n}{5^n}\right)} = \lim_{n\to\infty}\sqrt[n]{5^n\left(1 + \left(\frac{2}{5}\right)^n\right)}
$$

Apply the radical product rule $\sqrt[n]{A \cdot B} = \sqrt[n]{A}\cdot\sqrt[n]{B}$ (valid for positive terms) and simplify $\sqrt[n]{5^n} = 5$:

$$
= \lim_{n\to\infty} \left[ 5 \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} \right] = 5 \lim_{n\to\infty}\left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}}
$$

Now evaluate the inner expression as $n \to \infty$:
- Since $0 < \frac{2}{5} < 1$, the geometric ratio decays to zero: $\lim_{n\to\infty} \left(\frac{2}{5}\right)^n = 0$.
- Alternatively, we can bound the root directly using the Squeeze Theorem for all $n \ge 1$:
  $$
  5 = \sqrt[n]{5^n} < \sqrt[n]{5^n + 2^n} < \sqrt[n]{5^n + 5^n} = \sqrt[n]{2 \cdot 5^n} = 5 \cdot \sqrt[n]{2}
  $$
  Since $\lim_{n\to\infty} \sqrt[n]{2} = 1$, both the lower bound ($5$) and the upper bound ($5\sqrt[n]{2} \to 5 \cdot 1 = 5$) converge to $5$:

$$
= 5 \cdot 1 = 5
$$

- **Result:**
  $$
  \lim_{n\to\infty}\sqrt[n]{5^n+2^n} = 5
  $$

---

### 2. Which Term Dominates and Why the Transformation Differs from Polynomial Quotients

1. **Which Term Dominates:**
   The term **$5^n$** dominates $2^n$. As $n \to \infty$, their ratio $\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n$ shrinks exponentially fast to $0$. Consequently, $5^n + 2^n = 5^n\bigl(1 + (2/5)^n\bigr)$ behaves asymptotically like $5^n$ alone, and taking the $n$-th root recovers the dominant base $5$.

2. **Why the Transformation Looks Different from a Quotient of Polynomials:**
   - **No Denominator to Cancel Against:** In a rational quotient $\frac{P(n)}{Q(n)}$, factoring out $n^k$ from both top and bottom cancels $n^k$ directly via division ($\frac{n^k}{n^k} = 1$). Here, there is no fraction—instead, the $n$-th root $\sqrt[n]{\;\cdot\;}$ acts as the inverse operation to raising to the $n$-th power, extracting $\sqrt[n]{5^n} = 5$ outside the radical rather than canceling it.
   - **Exponential vs. Power Hierarchy:** For polynomials, dominance is determined by the largest **exponent** ($n^3 \gg n^2 \gg n$), and factoring leaves reciprocal powers $\frac{1}{n^k} \to 0$. For sums of exponentials $a^n + b^n$ ($a > b > 0$), all terms share the same exponent $n$, so dominance is determined by the largest **base** ($5 > 2$), and factoring leaves a decaying geometric sequence $\left(\frac{b}{a}\right)^n \to 0$.
   - **Action of the $n$-th Root on the Remainder:** Even if the leftover factor $(1 + (2/5)^n)$ were bounded by a constant like $2$, taking its $n$-th root $\sqrt[n]{2} = 2^{1/n} \to 1$ compresses any bounded positive multiplier to $1$, which is why the Squeeze Theorem bounds $5^n < 5^n + 2^n < 2 \cdot 5^n$ work so cleanly.

---

### 3. Explanation & Reasoning

- **Explanation & Reasoning:**
  In any sum of positive exponential terms with distinct bases, the term with the largest base ($5^n$) accounts for virtually $100\%$ of the sum for large $n$. Factoring $5^n$ out of the $n$-th root separates the dominant growth factor ($\sqrt[n]{5^n} = 5$) from a perturbation factor $\sqrt[n]{1 + (2/5)^n}$ that converges to $1$, generalizing the dominant-term principle from polynomial ratios to exponential radicals, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
