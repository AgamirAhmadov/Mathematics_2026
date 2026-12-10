```markdown
# Derivatives

## Question

### Problem 15. The Difference Quotient as a Check of the Derivative
Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the geometric meaning of the derivative.

> **Why this problem:** it connects analytical differentiation rules with numerical approximation and the secant-to-tangent limit interpretation of the derivative.


## Solution

---

### 1. Choice of Function, Point $x_0$, and Exact Analytical Derivative $f'(x_0)$

Choose the polynomial function from **Problem 10**:

$$
f(x) = x^2 - 3x + 1
$$

and select the point **$x_0 = 2$** (a point in $D(f) = \mathbb{R}$ where $f$ is smooth and differentiable).

1. **Compute the general derivative $f'(x)$ using differentiation rules:**
   Applying the **sum/difference rule**, **constant multiple rule**, and **power rule**:
   $$
   f'(x) = \frac{d}{dx}\left(x^2 - 3x + 1\right) = 2x - 3
   $$

2. **Evaluate the exact derivative at $x_0 = 2$:**
   $$
   f'(2) = 2(2) - 3 = 4 - 3 = 1
   $$

- **Exact Analytical Value:**
  $$
  f'(2) = 1
  $$

---

### 2. Numerical Calculation of the Difference Quotient for $h = 1$, $0.1$, and $0.01$

First compute the anchor function value at $x_0 = 2$:

$$
f(2) = (2)^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

*(Note: Algebraically, for this quadratic function, the difference quotient simplifies cleanly to $\dfrac{f(2+h) - f(2)}{h} = \dfrac{[(2+h)^2 - 3(2+h) + 1] - (-1)}{h} = \dfrac{h + h^2}{h} = 1 + h$ for $h \neq 0$, which lets us verify every numerical evaluation explicitly.)*

Now evaluate $\dfrac{f(2 + h) - f(2)}{h}$ step by step for each requested step size $h$:

1. **For $h = 1$ ($x_0 + h = 3$):**
   $$
   f(2 + 1) = f(3) = (3)^2 - 3(3) + 1 = 9 - 9 + 1 = 1
   $$
   $$
   \frac{f(3) - f(2)}{1} = \frac{1 - (-1)}{1} = \frac{2}{1} = 2
   $$

2. **For $h = 0.1$ ($x_0 + h = 2.1$):**
   $$
   f(2 + 0.1) = f(2.1) = (2.1)^2 - 3(2.1) + 1 = 4.41 - 6.3 + 1 = -0.89
   $$
   $$
   \frac{f(2.1) - f(2)}{0.1} = \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1
   $$

3. **For $h = 0.01$ ($x_0 + h = 2.01$):**
   $$
   f(2 + 0.01) = f(2.01) = (2.01)^2 - 3(2.01) + 1 = 4.0401 - 6.03 + 1 = -0.9899
   $$
   $$
   \frac{f(2.01) - f(2)}{0.01} = \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01
   $$

---

### 3. Comparison Table: Difference Quotients vs. Exact Derivative $f'(2) = 1$

| Step Size $h$ | Second Point $\bigl(2 + h, \; f(2 + h)\bigr)$ | Difference Quotient $\dfrac{f(2 + h) - f(2)}{h}$ | Exact Derivative $f'(2)$ | Absolute Error $\left\lvert \dfrac{f(2 + h) - f(2)}{h} - f'(2) \right\rvert$ |
| :--- | :--- | :--- | :--- | :--- |
| **$h = 1$** | $(3, \; 1)$ | **$2$** | $1$ | $\lvert 2 - 1 \rvert = 1$ |
| **$h = 0.1$** | $(2.1, \; -0.89)$ | **$1.1$** | $1$ | $\lvert 1.1 - 1 \rvert = 0.1$ |
| **$h = 0.01$** | $(2.01, \; -0.9899)$ | **$1.01$** | $1$ | $\lvert 1.01 - 1 \rvert = 0.01$ |
| **$h \to 0$ (Limit)** | Approaches $(2, \; -1)$ | **$\lim_{h \to 0}(1 + h) = 1$** | **$1$** | **$0$** |

As $h$ shrinks by a factor of $10$ at each step ($1 \to 0.1 \to 0.01$), the difference quotient values ($2 \to 1.1 \to 1.01$) converge linearly toward the exact derivative $f'(2) = 1$, with the approximation error shrinking proportionally to $h$ itself.

---

### 4. Geometric Consistency & Explanation & Reasoning

- **Explanation & Reasoning:**
  1. **Secant Slope to Tangent Slope (Geometric Consistency):** For any nonzero increment $h$, the ratio $\dfrac{f(x_0 + h) - f(x_0)}{h}$ is the exact **slope of the secant line** joining the fixed point $P(2, -1)$ on the parabola to the nearby point $Q\bigl(2 + h, f(2 + h)\bigr)$. Because $y = x^2 - 3x + 1$ curves upward (is concave up), every secant line to the right of $x_0 = 2$ ($h > 0$) tilts slightly steeper than the tangent line at $P$, giving secant slopes $2 > 1.1 > 1.01 > 1$. As $h \to 0$, the moving point $Q$ slides along the curve directly into $P(2, -1)$, rotating the secant line smoothly into a single limiting position—the **tangent line** $y = x - 3$—so its slope must converge to a single finite number, $m_{\tan} = f'(2) = 1$.
  2. **Why Numerical Verification Matters:** Computing $\dfrac{f(x_0 + h) - f(x_0)}{h}$ for small $h$ provides an independent sanity check on symbolic differentiation rules: because $f'(x_0)$ is defined as $\lim_{h \to 0}\frac{f(x_0 + h) - f(x_0)}{h}$, any correct application of the power, product, quotient, or chain rules must agree closely with the difference quotient for small $h$ (and, conversely, if a function had a corner or jump at $x_0$, the difference quotient would fail to approach a single value), formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).

```
