# Derivatives

## Question

### Problem 4. A Quotient and Domain Control
For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

> **Why this problem:** it practices the quotient rule together with domain control.


## Solution

---

### 1. Determine the Domain of $f(x)$

The function $f(x) = \dfrac{x^2 + 1}{x - 1}$ is a rational function (a ratio of two polynomials). Polynomials are defined for all real numbers, so the only restriction arises from preventing division by zero in the denominator:

$$
x - 1 = 0 \implies x = 1
$$

- **Domain of $f$:**
  $$
  D(f) = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty)
  $$

---

### 2. Compute and Simplify the Derivative $f'(x)$

Because $f(x) = \dfrac{u(x)}{v(x)}$ is a quotient of two non-constant differentiable functions—with numerator $u(x) = x^2 + 1$ ($u'(x) = 2x$) and denominator $v(x) = x - 1$ ($v'(x) = 1$)—apply the **Quotient Rule**:

$$
\frac{d}{dx}\left[\frac{u(x)}{v(x)}\right] = \frac{u'(x)v(x) - u(x)v'(x)}{[v(x)]^2} \qquad (v(x) \neq 0)
$$

Substitute $u(x)$, $u'(x)$, $v(x)$, and $v'(x)$ into the formula:

$$
\begin{aligned}
f'(x) &= \frac{\dfrac{d}{dx}(x^2 + 1) \cdot (x - 1) - (x^2 + 1) \cdot \dfrac{d}{dx}(x - 1)}{(x - 1)^2} \\
      &= \frac{2x(x - 1) - (x^2 + 1)(1)}{(x - 1)^2}
\end{aligned}
$$

Expand the numerator and combine like terms:

$$
\begin{aligned}
f'(x) &= \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2} \\
      &= \frac{x^2 - 2x - 1}{(x - 1)^2}
\end{aligned}
$$

*(Optional verification via polynomial long division: writing $\dfrac{x^2 + 1}{x - 1} = x + 1 + \dfrac{2}{x - 1}$ and differentiating term by term gives $1 - \dfrac{2}{(x - 1)^2} = \dfrac{(x - 1)^2 - 2}{(x - 1)^2} = \dfrac{x^2 - 2x - 1}{(x - 1)^2}$, confirming the quotient rule result.)*

- **Result:**
  $$
  f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2} \qquad (x \neq 1)
  $$

---

### 3. Sign Analysis & Critical Points (Geometric Insight)

Because the denominator $(x - 1)^2 > 0$ for all $x \neq 1$, the sign of the slope $f'(x)$ is governed entirely by the numerator $x^2 - 2x - 1 = 0$:

$$
x = \frac{2 \pm \sqrt{(-2)^2 - 4(1)(-1)}}{2} = \frac{2 \pm \sqrt{8}}{2} = 1 \pm \sqrt{2}
$$

| Interval / Point | Sign of Numerator $x^2 - 2x - 1$ | Sign of Denominator $(x - 1)^2$ | Sign of $f'(x)$ | Geometric Behavior of $f(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| $(-\infty, 1 - \sqrt{2})$ | $+$ | $+$ | **$> 0$** | Strictly increasing |
| $x = 1 - \sqrt{2} \approx -0.414$ | $0$ | $+$ | **$0$** | Local maximum (horizontal tangent) |
| $(1 - \sqrt{2}, 1)$ | $-$ | $+$ | **$< 0$** | Strictly decreasing toward $-\infty$ |
| **$x = 1$** | $-2$ | **$0$** | **Undefined** | Vertical asymptote (no point or tangent) |
| $(1, 1 + \sqrt{2})$ | $-$ | $+$ | **$< 0$** | Strictly decreasing from $+\infty$ |
| $x = 1 + \sqrt{2} \approx 2.414$ | $0$ | $+$ | **$0$** | Local minimum (horizontal tangent) |
| $(1 + \sqrt{2}, +\infty)$ | $+$ | $+$ | **$> 0$** | Strictly increasing |

---

### 4. Why the Restriction $x \neq 1$ Remains Important

- **Explanation & Reasoning:**
  1. **Differentiability Requires Prior Continuity and Definition:** A derivative $f'(a) = \lim_{h\to 0}\frac{f(a+h) - f(a)}{h}$ can exist only at points $a$ where $f(a)$ is actually defined and continuous. Since $x = 1 \notin D(f)$, the domain of the derivative $D(f')$ can never extend beyond $D(f) = \mathbb{R} \setminus \{1\}$.
  2. **Algebraic Visibility in the Derivative Formula:** Even though the numerator of $f'(x)$ evaluates to $1^2 - 2(1) - 1 = -2 \neq 0$ at $x = 1$, the denominator $(x - 1)^2$ vanishes at $x = 1$, leaving $f'(1)$ undefined ($\frac{-2}{0}$).
  3. **Geometric Meaning (Vertical Asymptote) & Avoiding False Monotonicity Claims:** Because $\lim_{x\to 1^-} f(x) = -\infty$ and $\lim_{x\to 1^+} f(x) = +\infty$, the line $x = 1$ is a vertical asymptote splitting the graph into two disconnected branches. Keeping $x \neq 1$ explicit prevents the classic error of claiming "$f$ is decreasing on $(1 - \sqrt{2}, 1 + \sqrt{2})$" across the jump—in reality, $f$ decreases on $(1 - \sqrt{2}, 1)$ and separately on $(1, 1 + \sqrt{2})$, leaping from $-\infty$ to $+\infty$ across the excluded point $x = 1$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
