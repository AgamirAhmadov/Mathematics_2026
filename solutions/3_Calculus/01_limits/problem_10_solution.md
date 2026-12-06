# Limits of Sequences and Functions

## Question

### Exercise 10. Continuity of a Piecewise Function
Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

> **Why this exercise:** organizes the definition of continuity as agreement among three quantities.


## Solution

---

### 1. The Three-Part Criterion for Continuity at $x = 2$

By definition, a function $f(x)$ is continuous at $x = 2$ if and only if all three of the following quantities exist, are finite, and are equal:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2)
$$

Evaluate each of these three quantities separately from the appropriate branch of the piecewise definition.

---

### 2. Compute Each of the Three Quantities

1. **Function Value at $x = 2$ ($f(2)$):**
   Because $x = 2$ satisfies the condition $x \ge 2$, use the second branch $f(x) = x^2 - 1$:
   $$
   f(2) = 2^2 - 1 = 4 - 1 = 3
   $$

2. **Right-Hand Limit ($x \to 2^+$):**
   When $x$ approaches $2$ from the right ($x > 2$), $x$ lies strictly in the domain $x \ge 2$, so we again use the polynomial branch $x^2 - 1$:
   $$
   \lim_{x\to 2^+} f(x) = \lim_{x\to 2^+} (x^2 - 1) = 2^2 - 1 = 3
   $$

3. **Left-Hand Limit ($x \to 2^-$):**
   When $x$ approaches $2$ from the left ($x < 2$), $x$ lies strictly in the domain $x < 2$, so we use the linear branch $ax + 1$:
   $$
   \lim_{x\to 2^-} f(x) = \lim_{x\to 2^-} (ax + 1) = a(2) + 1 = 2a + 1
   $$

---

### 3. Explicit Comparison and Solving for $a$

Compare the three evaluated expressions side by side:

| Quantity | Active Formula | Evaluated Expression |
| :--- | :--- | :--- |
| **Left-Hand Limit** ($\lim_{x\to 2^-} f(x)$) | $ax + 1$ ($x < 2$) | $2a + 1$ |
| **Right-Hand Limit** ($\lim_{x\to 2^+} f(x)$) | $x^2 - 1$ ($x \ge 2$) | $3$ |
| **Function Value** ($f(2)$) | $x^2 - 1$ ($x \ge 2$) | $3$ |

Notice that the right-hand limit and the function value already agree ($\lim_{x\to 2^+} f(x) = f(2) = 3$), making $f(x)$ right-continuous at $x = 2$ for every $a \in \mathbb{R}$. To achieve full two-sided continuity, the left-hand limit must match this shared value:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2)
$$

$$
2a + 1 = 3
$$

Subtract $1$ from both sides and divide by $2$:

$$
2a = 2 \implies a = 1
$$

- **Result:**
  $$
  a = 1
  $$
  When $a = 1$, we have $\lim_{x\to 2^-} f(x) = 2(1) + 1 = 3$, $\lim_{x\to 2^+} f(x) = 3$, and $f(2) = 3$, so all three quantities equal $3$.

---

### 4. Explanation & Reasoning

- **Explanation & Reasoning:**
  At a boundary point where a piecewise function switches formulas, each side is governed by a separate polynomial expression (which is already continuous on its own open interval). Continuity at the junction $x = 2$ requires gluing the two pieces together without a jump or a missing point: the incoming height from the left ($\lim_{x\to 2^-} f(x) = 2a + 1$), the outgoing height to the right ($\lim_{x\to 2^+} f(x) = 3$), and the pinned point at the boundary itself ($f(2) = 3$) must all coincide at the single value $3$, uniquely fixing the slope parameter at $a = 1$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
