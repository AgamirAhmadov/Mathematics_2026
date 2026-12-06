# Limits of Sequences and Functions

## Question

### Exercise 13. Fundamental Trigonometric Limit
Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

> **Why this exercise:** teaches how to reduce new limits to one known pattern.


## Solution

---

### 1. First Limit: $\lim_{x\to 0} \dfrac{\sin 5x}{x}$

Direct substitution gives the indeterminate form $\dfrac{\sin 0}{0} = \dfrac{0}{0}$.

To match the fundamental pattern $\lim_{u\to 0} \dfrac{\sin u}{u} = 1$, the denominator must match the sine's argument $u = 5x$. Multiply and divide the expression by $5$ (for $x \neq 0$):

$$
\lim_{x\to 0}\frac{\sin 5x}{x} = \lim_{x\to 0}\left(5 \cdot \frac{\sin 5x}{5x}\right) = 5 \lim_{x\to 0}\frac{\sin 5x}{5x}
$$

Introduce the substitution $u = 5x$. Since $u = 5x$ is continuous and nonzero for $x \neq 0$, we have $x \to 0 \iff u \to 0$:

$$
= 5 \lim_{u\to 0}\frac{\sin u}{u} = 5 \cdot 1 = 5
$$

- **Result:**
  $$
  \lim_{x\to 0}\frac{\sin 5x}{x} = 5
  $$

---

### 2. Second Limit: $\lim_{x\to 0} \dfrac{\sin 2x}{\sin 3x}$

Direct substitution again gives $\dfrac{\sin 0}{\sin 0} = \dfrac{0}{0}$.

Both the numerator ($\sin 2x$) and the denominator ($\sin 3x$) need their own matching arguments ($2x$ and $3x$) to form two separate copies of the fundamental limit. Divide both the numerator and the denominator by $x$ (for $x \neq 0$), and then balance the constants $2$ and $3$:

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \lim_{x\to 0}\frac{\dfrac{\sin 2x}{x}}{\dfrac{\sin 3x}{x}} = \lim_{x\to 0}\frac{2 \cdot \dfrac{\sin 2x}{2x}}{3 \cdot \dfrac{\sin 3x}{3x}}
$$

Introduce the substitutions $u = 2x$ (where $u \to 0$ as $x \to 0$) in the numerator and $v = 3x$ (where $v \to 0$ as $x \to 0$) in the denominator. Since the denominator's limit $3 \cdot 1 = 3$ is nonzero, apply the quotient limit law:

$$
= \frac{2 \lim_{u\to 0}\dfrac{\sin u}{u}}{3 \lim_{v\to 0}\dfrac{\sin v}{v}} = \frac{2 \cdot 1}{3 \cdot 1} = \frac{2}{3}
$$

- **Result:**
  $$
  \lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \frac{2}{3}
  $$

---

### 3. Explanation & Reasoning

- **Explanation & Reasoning:**
  The fundamental limit $\lim_{u\to 0} \dfrac{\sin u}{u} = 1$ states that for very small angles $u$ measured in radians, $\sin u$ is asymptotically equivalent to its argument $u$ ($\sin u \sim u$). By multiplying and dividing by the inner coefficients ($5$, $2$, and $3$), we isolate each $\dfrac{\sin(kx)}{kx}$ block so it collapses cleanly to $1$, leaving only the ratio of the inner linear coefficients ($\frac{5}{1} = 5$ and $\frac{2}{3}$), formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
