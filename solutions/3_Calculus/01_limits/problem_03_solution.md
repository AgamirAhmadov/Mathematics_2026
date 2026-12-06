# Limits of Sequences and Functions

## Question

### Exercise 3. A Square Root and Removing an Indeterminate Form
Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

> **Why this exercise:** introduces conjugation as a deliberate technique for removing an indeterminate form.


## Solution

---

### 1. Identify the Indeterminate Form and Apply the Conjugate Expression

As $n \to \infty$, both $\sqrt{n^2 + 5n} \to +\infty$ and $n \to +\infty$, giving an indeterminate difference of the form $\infty - \infty$.

Multiply and divide the expression by its conjugate $\sqrt{n^2 + 5n} + n$ (which is strictly positive for all $n \ge 1$):

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \lim_{n\to\infty}\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n}
$$

Apply the difference-of-squares identity $(A - B)(A + B) = A^2 - B^2$ to the numerator:

$$
= \lim_{n\to\infty}\frac{\left(\sqrt{n^2+5n}\right)^2 - n^2}{\sqrt{n^2+5n}+n} = \lim_{n\to\infty}\frac{(n^2 + 5n) - n^2}{\sqrt{n^2+5n}+n} = \lim_{n\to\infty}\frac{5n}{\sqrt{n^2+5n}+n}
$$

---

### 2. Factor Out the Dominant Power of $n$ and Evaluate the Limit

Since $n > 0$ as $n \to \infty$, factor $n^2$ out from under the square root using $\sqrt{n^2} = n$:

$$
\sqrt{n^2+5n} = \sqrt{n^2\left(1 + \frac{5}{n}\right)} = n\sqrt{1 + \frac{5}{n}}
$$

Substitute this back into the denominator and divide numerator and denominator by $n$:

$$
\lim_{n\to\infty}\frac{5n}{n\sqrt{1 + \dfrac{5}{n}} + n} = \lim_{n\to\infty}\frac{5n}{n\left(\sqrt{1 + \dfrac{5}{n}} + 1\right)} = \lim_{n\to\infty}\frac{5}{\sqrt{1 + \dfrac{5}{n}} + 1}
$$

Apply the null-sequence limit $\lim_{n\to\infty} \dfrac{5}{n} = 0$:

$$
= \frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{1 + 1} = \frac{5}{2}
$$

- **Result:**
  $$
  \lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \frac{5}{2}
  $$

---

### 3. Why Conjugation Removes the Difficulty

- **Explanation & Reasoning:**
  In the original difference $\sqrt{n^2 + 5n} - n$, both terms grow at the same leading rate ($n$), so their dominant parts cancel asymptotically, leaving an indeterminate $\infty - \infty$ competition between two large quantities. Multiplying by $\dfrac{\sqrt{n^2+5n}+n}{\sqrt{n^2+5n}+n}$ accomplishes two things simultaneously:
  1. **Eliminates the square root in the numerator:** Using $(A - B)(A + B) = A^2 - B^2$ turns $\sqrt{n^2+5n} - n$ into $(n^2 + 5n) - n^2$, explicitly canceling the competing $n^2$ terms and leaving the clean linear numerator $5n$.
  2. **Replaces subtraction with addition in the denominator:** The new denominator $\sqrt{n^2+5n} + n$ adds two positive terms of order $n$ (forming an $\infty + \infty$ sum of rate $2n$), completely eliminating cancellation and turning the expression into a standard balanced-degree quotient $\frac{5n}{2n} \to \frac{5}{2}$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
