# Limits of Sequences and Functions

## Question

### Exercise 9. One-Sided Limits and an Asymptote
Analyze the left-hand and right-hand limits of

$$f(x)=\frac1{x-2}$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

> **Why this exercise:** teaches how to distinguish one-sided limits and connect them with the geometry of an asymptote.


## Solution

---

### 1. Left-Hand and Right-Hand Limits as $x \to 2$

Examine the behavior of the numerator and denominator of $f(x) = \dfrac{1}{x - 2}$ as $x$ approaches $2$ from each side:
- The numerator is constantly $1 > 0$.
- The denominator $x - 2$ approaches $0$, so its magnitude $\lvert x - 2 \rvert$ becomes arbitrarily small, causing $\lvert f(x) \rvert = \dfrac{1}{\lvert x - 2 \rvert}$ to grow without bound ($\to \infty$). The sign of $f(x)$ is determined entirely by the sign of $x - 2$.

1. **Left-Hand Limit ($x \to 2^-$):**
   When $x$ approaches $2$ from the left ($x < 2$, e.g., $x = 1.9, \, 1.99, \, 1.999$), we have $x - 2 < 0$ while $x - 2 \to 0^-$. Dividing positive $1$ by a tiny negative number yields a large negative number:
   $$\lim_{x\to 2^-}\frac{1}{x - 2} = -\infty$$

2. **Right-Hand Limit ($x \to 2^+$):**
   When $x$ approaches $2$ from the right ($x > 2$, e.g., $x = 2.1, \, 2.01, \, 2.001$), we have $x - 2 > 0$ while $x - 2 \to 0^+$. Dividing positive $1$ by a tiny positive number yields a large positive number:
   $$\lim_{x\to 2^+}\frac{1}{x - 2} = +\infty$$

---

### 2. Existence of the Two-Sided Limit

A two-sided limit $\lim_{x \to 2} f(x)$ exists as a finite real number if and only if both one-sided limits exist as finite real numbers and are equal.
