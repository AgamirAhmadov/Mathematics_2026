# Derivatives

## Question

### Problem 9. A Logarithm and the Chain Rule
For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

> **Why this problem:** it connects differentiation with sign analysis and the behavior of a function.


## Solution

---

### 1. Domain Check and Derivative Computation via the Chain Rule

First note that $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, so $f(x) = \ln(x^2 + 1)$ is defined and smooth across the entire real line $D(f) = (-\infty, +\infty)$.

Identify the two composite layers in $f(x) = g(u(x))$:
1. **Outer function:** $g(u) = \ln u$, with derivative $g'(u) = \dfrac{1}{u}$.
2. **Inner function:** $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$.

Apply the **Chain Rule** $\dfrac{d}{dx}\bigl[\ln(u(x))\bigr] = \dfrac{1}{u(x)} \cdot u'(x)$:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\bigl[\ln(x^2 + 1)\bigr] \\
      &= \frac{1}{x^2 + 1} \cdot \frac{d}{dx}(x^2 + 1) \\
      &= \frac{1}{x^2 + 1} \cdot 2x \\
      &= \frac{2x}{x^2 + 1}
\end{aligned}
$$

- **Result:**
  $$
  f'(x) = \frac{2x}{x^2 + 1}
  $$

---

### 2. Sign Analysis of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$

In the fraction $f'(x) = \dfrac{2x}{x^2 + 1}$, the denominator $x^2 + 1 \ge 1 > 0$ is **strictly positive** for every real number $x$. Therefore, the sign of $f'(x)$ matches the sign of the numerator $2x$:

| Region / Point | Sign of Numerator $2x$ | Sign of Denominator $x^2 + 1$ | Sign of $f'(x) = \dfrac{2x}{x^2 + 1}$ | Monotonicity / Tangent Slope |
| :--- | :--- | :--- | :--- | :--- |
| **$x < 0$** | Negative ($2x < 0$) | Positive ($> 0$) | **Negative ($f'(x) < 0$)** | Strictly decreasing on $(-\infty, 0)$; tangent lines slant downward to the right. |
| **$x = 0$** | Zero ($2(0) = 0$) | Positive ($0^2 + 1 = 1$) | **Zero ($f'(0) = 0$)** | Stationary point with horizontal tangent line $y = 0$ at $(0, 0)$. |
| **$x > 0$** | Positive ($2x > 0$) | Positive ($> 0$) | **Positive ($f'(x) > 0$)** | Strictly increasing on $(0, +\infty)$; tangent lines slant upward to the right. |

---

### 3. Qualitative Behavior of $f(x) = \ln(x^2 + 1)$ Around Zero

1. **Global & Local Minimum at $(0, 0)$:**
   At $x = 0$, $f(0) = \ln(0^2 + 1) = \ln(1) = 0$. Because $f'(x) < 0$ for all $x < 0$ and $f'(x) > 0$ for all $x > 0$, the graph decreases smoothly down to $(0, 0)$ on the left, levels off with a horizontal tangent ($f'(0) = 0$) right at the origin, and turns smoothly upward to the right—making $(0, 0)$ a **strict global minimum** ($f(x) \ge 0$ for all $x \in \mathbb{R}$).
2. **Even Symmetry Around the $y$-Axis:**
   Since $f(-x) = \ln((-x)^2 + 1) = \ln(x^2 + 1) = f(x)$, the graph is symmetric about the $y$-axis (and $f'(-x) = -f'(x)$ is odd, so slopes at $-x$ and $+x$ have equal magnitude and opposite signs).
3. **Local Parabolic Shape Near $x = 0$:**
   Using the standard logarithmic approximation $\ln(1 + u) \approx u$ for small $u = x^2 \approx 0$:
   $$
   f(x) = \ln(1 + x^2) \approx x^2 \qquad (\text{for } \lvert x \rvert \ll 1)
   $$
   Immediately around $x = 0$, the curve closely resembles the smooth upward-opening parabola $y = x^2$, sitting tangent to the $x$-axis at the origin before flattening out logarithmically as $\lvert x \rvert$ grows large (since $\lim_{\lvert x \rvert \to \infty} f'(x) = \lim_{\lvert x \rvert \to \infty} \frac{2x}{x^2 + 1} = 0$).

- **Explanation & Reasoning:**
  1. **Why the Chain Rule Was Used:** The natural logarithm acts on the inner quadratic $u(x) = x^2 + 1$ rather than $x$ alone, so differentiating $\ln u$ produces $\frac{1}{x^2 + 1}$, which must be multiplied by the inner rate of change $u'(x) = 2x$ to yield $f'(x) = \frac{2x}{x^2 + 1}$.
  2. **How the Derivative Explains the Graph:** Because $x^2 + 1$ is always strictly positive, the sign of the slope is controlled completely by $2x$—negative to the left of $0$, zero at $0$, and positive to the right of $0$—proving analytically that $f(x) = \ln(x^2 + 1)$ decreases to a smooth bowl-shaped global minimum at $(0, 0)$ and increases symmetrically thereafter, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
