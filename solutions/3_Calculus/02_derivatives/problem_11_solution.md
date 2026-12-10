# Derivatives

## Question

### Problem 11. Derivative from the Definition
Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

> **Why this problem:** it shows the origin of the power rule and the direct connection between the derivative and a limit.


## Solution

---

### 1. Compute $f'(x)$ Directly from the Limit Definition

Start with the given function $f(x) = x^2$ and substitute $x + h$ into $f$ to obtain the shifted value $f(x + h)$:

$$
f(x + h) = (x + h)^2 = x^2 + 2xh + h^2
$$

Form the difference quotient $\dfrac{f(x + h) - f(x)}{h}$ for $h \neq 0$:

$$
\begin{aligned}
\frac{f(x + h) - f(x)}{h} &= \frac{(x^2 + 2xh + h^2) - x^2}{h} \\
                            &= \frac{2xh + h^2}{h}
\end{aligned}
$$

Factor $h$ out of the numerator and cancel the common factor $h$ (valid because inside the limit $h \to 0$ we strictly consider $h \neq 0$):

$$
\frac{h(2x + h)}{h} = 2x + h \qquad (h \neq 0)
$$

Now take the limit as $h \to 0$:

$$
f'(x) = \lim_{h \to 0}\frac{f(x + h) - f(x)}{h} = \lim_{h \to 0}(2x + h) = 2x + 0 = 2x
$$

- **Result:**
  $$
  f'(x) = 2x
  $$

---

### 2. Indicate Where the Limit Is Used in the Calculation

Notice how the calculation splits cleanly into two distinct phases—**algebraic simplification** first, and **taking the limit** at the final step:

| Step | Expression | Operation Performed | Role of the Limit $h \to 0$ |
| :--- | :--- | :--- | :--- |
| **1. Difference Quotient** | $\dfrac{(x + h)^2 - x^2}{h}$ | Algebraic expansion | Direct substitution $h = 0$ gives the indeterminate form $\frac{0}{0}$ (secant slope collapses to a single point). |
| **2. Cancellation** | $\dfrac{h(2x + h)}{h} = 2x + h$ | Algebraic factoring ($h \neq 0$) | **Not yet taken**—the definition $h \to 0$ guarantees $h \neq 0$, which legally permits dividing top and bottom by $h$. |
| **3. Evaluation** | $\lim_{h \to 0}(2x + h) = 2x$ | **Limit is used here** | Letting $h$ approach $0$ sends the residual secant-error term $+h$ to $0$, turning the secant slope $2x + h$ into the exact tangent slope $2x$. |

---

### 3. Comparison with the Power Rule & Explanation & Reasoning

Applying the **Power Rule** $\dfrac{d}{dx}(x^n) = n x^{n-1}$ directly with exponent $n = 2$ yields:

$$
\frac{d}{dx}(x^2) = 2x^{2 - 1} = 2x^1 = 2x
$$

Both methods produce the **exact same formula**, $f'(x) = 2x$:

- **Explanation & Reasoning:**
  1. **Origin of the Power Rule:** The power rule $\frac{d}{dx}(x^2) = 2x$ is not an arbitrary shortcut—it is the pre-packaged result of expanding $(x + h)^2 = x^2 + 2xh + h^2$, canceling $x^2$, dividing by $h$, and taking $h \to 0$. More generally, for any positive integer $n$, expanding $(x + h)^n = x^n + n x^{n-1}h + \binom{n}{2}x^{n-2}h^2 + \dots + h^n$ leaves $n x^{n-1}$ as the sole term independent of $h$ after dividing by $h$, while every higher-order term still contains a positive power of $h$ that vanishes when $h \to 0$.
  2. **Geometric Meaning of the Limit Step:** Before taking the limit, $2x + h$ represents the exact **slope of the secant line** passing through $(x, x^2)$ and $(x + h, (x + h)^2)$. The limit $\lim_{h \to 0}(2x + h) = 2x$ is the precise mathematical step where the second point slides infinitely close to the first, collapsing the secant line into the **tangent line** with slope $2x$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
