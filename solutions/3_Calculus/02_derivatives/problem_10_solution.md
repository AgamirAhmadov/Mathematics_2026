# Derivatives

## Question

### Problem 10. The Tangent Line as an Application of the Derivative
For

$$
f(x)=x^2-3x+1
$$

find the equation of the tangent line at the point with $x=2$. Give the point of tangency, the value $f'(2)$, the equation of the line, and verify that the point lies on the obtained tangent line.

> **Why this problem:** it combines the derivative and the equation of a line into a complete geometric problem.


## Solution

---

### 1. Find the Point of Tangency at $x = 2$

Evaluate the function $f(x) = x^2 - 3x + 1$ at $x_0 = 2$ to obtain the $y$-coordinate $y_0 = f(2)$:

$$
y_0 = f(2) = (2)^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

- **Point of Tangency:**
  $$
  P = (2, -1)
  $$

---

### 2. Compute the Derivative $f'(x)$ and Evaluate $f'(2)$

Differentiate the polynomial $f(x) = x^2 - 3x + 1$ term by term using the **sum/difference rule**, **constant multiple rule**, and **power rule**:

$$
f'(x) = \frac{d}{dx}\left(x^2 - 3x + 1\right) = 2x - 3 + 0 = 2x - 3
$$

Substitute $x = 2$ into $f'(x) = 2x - 3$ to find the slope $m_{\tan}$ of the tangent line at $P(2, -1)$:

$$
m_{\tan} = f'(2) = 2(2) - 3 = 4 - 3 = 1
$$

- **Value of the Derivative at $x = 2$:**
  $$
  f'(2) = 1
  $$

---

### 3. Find the Equation of the Tangent Line

Use the point-slope form of a straight line passing through $(x_0, y_0) = (2, -1)$ with slope $m_{\tan} = f'(2) = 1$:

$$
y - y_0 = f'(x_0)(x - x_0)
$$

Substitute $x_0 = 2$, $y_0 = -1$, and $f'(2) = 1$:

$$
\begin{aligned}
y - (-1) &= 1 \cdot (x - 2) \\
y + 1 &= x - 2 \\
y &= x - 3
\end{aligned}
$$

- **Equation of the Tangent Line:**
  $$
  y = x - 3
  $$

---

### 4. Verify That the Point of Tangency Lies on the Tangent Line

Substitute the coordinates of the point of tangency $(x, y) = (2, -1)$ into the obtained line equation $y = x - 3$:

$$
\begin{aligned}
\text{Left-hand side:} \quad y &= -1 \\
\text{Right-hand side:} \quad x - 3 &= 2 - 3 = -1
\end{aligned}
$$

Since $\text{LHS} = \text{RHS} = -1$, the point $(2, -1)$ lies on the tangent line $y = x - 3$.

*(Algebraic intersection check: setting the parabola equal to the line gives $x^2 - 3x + 1 = x - 3 \iff x^2 - 4x + 4 = 0 \iff (x - 2)^2 = 0$, confirming a double root at $x = 2$—the exact algebraic signature of tangency.)*

---

### Summary & Explanation & Reasoning

| Required Component | Result | Role in Geometric Construction |
| :--- | :--- | :--- |
| **Point of Tangency** | $(2, -1)$ | Anchors the line to the parabola $y = x^2 - 3x + 1$ at $x = 2$. |
| **Derivative Value $f'(2)$** | $1$ | Sets the instantaneous rate of change and tangent slope $m_{\tan} = 1$ ($45^\circ$ upward tilt). |
| **Tangent Line Equation** | $y = x - 3$ | Linear approximation $L(x) = f(2) + f'(2)(x - 2)$ best matching the curve near $x = 2$. |
| **Incidence Verification** | $-1 = 2 - 3$ (True) | Confirms the line passes directly through $(2, -1)$ rather than merely running parallel to it. |

- **Explanation & Reasoning:**
  Constructing a tangent line requires two geometric ingredients: a **location** on the curve, given by evaluating the original function $(2, f(2)) = (2, -1)$, and a **direction**, given by evaluating the derivative $f'(2) = 1$ (computed via the power rule because $f$ is a quadratic polynomial). Combining these in the point-slope formula $y - f(2) = f'(2)(x - 2)$ produces $y = x - 3$, which touches the upward-opening parabola $y = x^2 - 3x + 1$ cleanly at $(2, -1)$ with slope $1$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
