# Derivatives

## Question

### Problem 14. Continuity and Differentiability of a Piecewise Function
Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

> **Why this problem:** it requires an organized argument and a clear distinction between two concepts.


## Solution

---

### 1. Continuity Analysis at $x = 0$

A function $f$ is continuous at $x = 0$ if and only if $\lim_{x \to 0^-} f(x) = \lim_{x \to 0^+} f(x) = f(0)$.

Compute the function value and both one-sided limits at $x = 0$:
1. **Value at $x = 0$ (uses the top branch $x \ge 0$):**
   $$
   f(0) = 0^2 = 0
   $$
2. **Right-hand limit ($x \to 0^+$):**
   $$
   \lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} x^2 = 0^2 = 0
   $$
3. **Left-hand limit ($x \to 0^-$):**
   $$
   \lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (ax) = a \cdot 0 = 0
   $$

Because $\lim_{x \to 0^-} f(x) = \lim_{x \to 0^+} f(x) = f(0) = 0$ holds regardless of the value of $a$:

- **Result for Continuity:**
  $f(x)$ is **continuous at $x = 0$ for ALL real values $a \in \mathbb{R}$**.

---

### 2. One-Sided Derivatives at $x = 0$

Because $f(x)$ is defined by different formulas on opposite sides of $x = 0$, compute the right-hand derivative $f'_+(0)$ and left-hand derivative $f'_-(0)$ directly from the limit definition of the derivative using $f(0) = 0$:

1. **Right-hand derivative ($h \to 0^+$):**
   For $h > 0$, we have $0 + h = h > 0$, so $f(0 + h) = f(h) = h^2$:
   $$
   f'_+(0) = \lim_{h \to 0^+} \frac{f(0 + h) - f(0)}{h} = \lim_{h \to 0^+} \frac{h^2 - 0}{h} = \lim_{h \to 0^+} h = 0
   $$
   Thus, $f'_+(0) = 0$ exists for every $a \in \mathbb{R}$.

2. **Left-hand derivative ($h \to 0^-$):**
   For $h < 0$, we have $0 + h = h < 0$, so $f(0 + h) = f(h) = ah$:
   $$
   f'_-(0) = \lim_{h \to 0^-} \frac{f(0 + h) - f(0)}{h} = \lim_{h \to 0^-} \frac{ah - 0}{h} = \lim_{h \to 0^-} a = a
   $$
   Thus, $f'_-(0) = a$ exists for every $a \in \mathbb{R}$.

- **Comparison of One-Sided Derivatives:**
  - Both one-sided derivatives **exist for all $a \in \mathbb{R}$**, with $f'_-(0) = a$ and $f'_+(0) = 0$.
  - They **agree** ($f'_-(0) = f'_+(0)$) if and only if:
    $$
    a = 0
    $$

---

### 3. Differentiability at $x = 0$

A two-sided limit $\displaystyle f'(0) = \lim_{h \to 0} \frac{f(h) - f(0)}{h}$ exists if and only if both one-sided limits exist and are equal:

$$
f'_-(0) = f'_+(0) \iff a = 0
$$

- **When $a = 0$:** $f(x) = \begin{cases} x^2, & x \ge 0 \\ 0, & x < 0 \end{cases}$, so $f'_-(0) = f'_+(0) = 0$, giving $f'(0) = 0$ (horizontal tangent $y = 0$).
- **When $a \neq 0$:** $f'_-(0) = a \neq 0 = f'_+(0)$, so the two-sided difference quotient has no limit and $f'(0)$ **does not exist**.

- **Result for Differentiability:**
  $f(x)$ is **differentiable at $x = 0$ ONLY for $a = 0$** (with $f'(0) = 0$).

---

### 4. Summary Table & Why Continuity Alone Is Not Sufficient

| Parameter Case | Continuity at $x = 0$ | Left Slope $f'_-(0)$ | Right Slope $f'_+(0)$ | Differentiable at $x = 0$? | Geometric Shape at $(0, 0)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$a = 0$** | Continuous ($0 = 0 = 0$) | $0$ | $0$ | **Yes** ($f'(0) = 0$) | Smooth join; flat horizontal line $y = 0$ on left meets parabola $y = x^2$ tangentially at $(0, 0)$. |
| **$a \neq 0$** | Continuous ($0 = 0 = 0$) | $a \neq 0$ | $0$ | **No** ($f'_-(0) \neq f'_+(0)$) | **Sharp corner (kink)** at $(0, 0)$ where the slanted ray $y = ax$ meets the horizontal vertex of $y = x^2$ at a nonzero angle. |

- **Explanation & Reasoning:**
  1. **Logical Hierarchy (Differentiability $\implies$ Continuity, but NOT Conversely):** Differentiability at a point strictly requires continuity first (if a function jumps or has a hole, its difference quotient blows up), which is why every differentiable function is continuous; however, continuity is only a *necessary* condition, not a *sufficient* one.
  2. **Geometric Mechanism in This Problem:** Continuity merely guarantees that the two pieces **meet without a break** at $(0, 0)$—which happens for every $a \in \mathbb{R}$ because both $ax$ and $x^2$ pass through the origin. Differentiability imposes a stronger requirement: the two pieces must meet **smoothly with a single shared tangent slope** so that zooming in infinitely close on $(0, 0)$ makes the graph look like one straight line. Whenever $a \neq 0$, the left ray approaches $(0, 0)$ at nonzero slope $a$ while the right parabola arrives horizontally at slope $0$, creating a **corner** where no unique tangent line can exist, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
