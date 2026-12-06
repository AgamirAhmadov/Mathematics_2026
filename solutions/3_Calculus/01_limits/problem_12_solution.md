# Limits of Sequences and Functions

## Question

### Exercise 12. Exponential Function Limit
Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

> **Why this exercise:** teaches how to recognize the classical pattern after a transformation.


## Solution

---

### 1. Identify the Indeterminate Form and Recall the Classical $e$-Limit

As $x \to 0$, the base $1 + 3x \to 1$ while the exponent $\frac{1}{x} \to \pm\infty$, producing the indeterminate exponential form $1^\infty$.

In **Exercise 5**, we established the discrete sequence limit:

$$
\lim_{n\to\infty}\left(1 + \frac{1}{n}\right)^n = e
$$

In the continuous setting, substituting $u = \frac{1}{n}$ (so $u \to 0^+$ as $n \to \infty$, and likewise $u \to 0$ in general) transforms that classical pattern into the continuous function limit:

$$
\lim_{u\to 0}(1 + u)^{1/u} = e \qquad \text{or equivalently} \qquad \lim_{t\to\infty}\left(1 + \frac{1}{t}\right)^t = e
$$

To use this pattern, the small quantity added to $1$ in the base and the denominator of the exponent must match identically.

---

### 2. Algebraic Transformation to Match the Classical Pattern

In $(1 + 3x)^{1/x}$, the perturbation in the base is $3x$, whereas the exponent is $\frac{1}{x}$ instead of $\frac{1}{3x}$. Rewrite the exponent $\frac{1}{x}$ by multiplying and dividing by $3$:

$$
\frac{1}{x} = \frac{3}{3x} = \frac{1}{3x} \cdot 3
$$

Apply the exponent rule $a^{b \cdot c} = (a^b)^c$ for $x \neq 0$ near $0$ (where $1 + 3x > 0$):

$$
(1 + 3x)^{1/x} = (1 + 3x)^{\frac{1}{3x} \cdot 3} = \left[(1 + 3x)^{\frac{1}{3x}}\right]^3
$$

---

### 3. Variable Substitution and Evaluation

Introduce the substitution $u = 3x$. Because $3x$ is continuous and nonzero for $x \neq 0$, we have:

$$
x \to 0 \iff u = 3x \to 0
$$

Rewrite the limit in terms of $u$:

$$
\lim_{x\to 0}(1 + 3x)^{1/x} = \lim_{x\to 0}\left[(1 + 3x)^{\frac{1}{3x}}\right]^3 = \lim_{u\to 0}\left[(1 + u)^{\frac{1}{u}}\right]^3
$$

Because the outer cubic power function $g(y) = y^3$ is continuous everywhere on $\mathbb{R}$, we can pass the limit inside the brackets:

$$
= \left[\lim_{u\to 0}(1 + u)^{\frac{1}{u}}\right]^3 = e^3
$$

*(Equivalently, using the large-variable form from Exercise 5 directly with $t = \frac{1}{3x}$, as $x \to 0^+$ we have $t \to +\infty$ and $\lim_{t\to+\infty}\left[\left(1 + \frac{1}{t}\right)^t\right]^3 = e^3$, with the identical limit $e^3$ as $x \to 0^-$.)*

- **Result:**
  $$
  \lim_{x\to 0}(1+3x)^{1/x} = e^3
  $$

---

### 4. Explanation & Reasoning

- **Explanation & Reasoning:**
  In any limit of the form $\lim_{x\to a} [1 + \alpha(x)]^{\beta(x)}$ where $\alpha(x) \to 0$ ($\alpha(x) \neq 0$) and $\beta(x) \to \pm\infty$, the result is governed by the product $\alpha(x)\beta(x)$ in the exponent: rewriting $[1 + \alpha(x)]^{\beta(x)} = \bigl([1 + \alpha(x)]^{1/\alpha(x)}\bigr)^{\alpha(x)\beta(x)}$ isolates the universal base limit $\lim_{\alpha\to 0}(1 + \alpha)^{1/\alpha} = e$ established in Exercise 5, while the residual exponent $\alpha(x)\beta(x) = (3x)\cdot\frac{1}{x} = 3$ determines the final power $e^3$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
