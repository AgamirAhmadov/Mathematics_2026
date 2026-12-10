# Derivatives

## Question

### Problem 8. Two Exponential Functions
For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

> **Why this problem:** it organizes two different mechanisms that produce additional factors.


## Solution

---

### 1. Compute the Derivative $f'(x)$

The function $f(x) = e^{2x - 3} + 5^x$ is the sum of two distinct exponential terms:
1. **First term ($e^{2x - 3}$):** A **composition** of the natural exponential function $g(u) = e^u$ with the linear inner exponent $u(x) = 2x - 3$, requiring the **Chain Rule** $\dfrac{d}{dx}\bigl(e^{u(x)}\bigr) = e^{u(x)} \cdot u'(x)$.
2. **Second term ($5^x$):** A **general exponential function** with constant base $a = 5 > 0$ ($a \neq 1$), differentiated via $\dfrac{d}{dx}(a^x) = a^x \ln a$.

Apply the **Sum Rule** and differentiate each term separately:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\left(e^{2x - 3}\right) + \frac{d}{dx}\left(5^x\right) \\
      &= e^{2x - 3} \cdot \frac{d}{dx}(2x - 3) + 5^x \ln 5 \\
      &= e^{2x - 3} \cdot 2 + 5^x \ln 5 \\
      &= 2e^{2x - 3} + 5^x \ln 5
\end{aligned}
$$

- **Result:**
  $$
  f'(x) = 2e^{2x - 3} + 5^x \ln 5
  $$

---

### 2. Sign & Geometric Insight

Because $e^{2x - 3} > 0$, $5^x > 0$, $2 > 0$, and $\ln 5 \approx 1.6094 > 0$ for all real $x \in \mathbb{R}$:
- $f'(x) = 2e^{2x - 3} + 5^x \ln 5 > 0$ everywhere on $\mathbb{R}$, meaning $f(x)$ is **strictly increasing** across the entire real line.
- At $x = 0$, the tangent slope is $f'(0) = 2e^{-3} + \ln 5 \approx 0.0996 + 1.6094 = 1.7090 > 0$.

---

### 3. Why $2$ Appears in the First Term and Why $\ln 5$ Appears in the Second

Although both terms produce an extra constant multiplier upon differentiation, those two multipliers come from **two fundamentally different mathematical mechanisms**:

| Term | Standard Form | Differentiation Mechanism | Extra Factor | Origin of the Extra Factor |
| :--- | :--- | :--- | :--- | :--- |
| **$e^{2x - 3}$** | $e^{u(x)}$ (natural base $e$, composite exponent $u = 2x - 3$) | **Chain Rule** ($\frac{d}{dx}[e^{u(x)}] = e^{u(x)}u'(x)$) | **$2$** | Rate of change of the inner linear exponent: $u'(x) = \frac{d}{dx}(2x - 3) = 2$. |
| **$5^x$** | $a^x$ (non-natural base $a = 5$, simple exponent $x$) | **Change of Base to $e$** ($5^x = e^{x \ln 5}$) | **$\ln 5$** | Conversion factor rescaling base $5$ into natural base $e$: $\frac{d}{dx}(x\ln 5) = \ln 5$. |

1. **Why the factor $2$ appears in $\dfrac{d}{dx}(e^{2x - 3}) = 2e^{2x - 3}$ (Chain Rule on the Exponent):**
   The natural exponential $e^u$ is uniquely defined by having a derivative equal to itself ($\frac{d}{du}(e^u) = e^u$). However, here the exponent is not $x$, but $u(x) = 2x - 3$, which grows **twice as fast** as $x$ ($\frac{du}{dx} = 2$). By the Chain Rule:
   $$
   \frac{d}{dx}\left(e^{2x - 3}\right) = \frac{d(e^u)}{du} \cdot \frac{du}{dx} = e^{2x - 3} \cdot 2
   $$
   The factor $2$ comes directly from differentiating the **inner function** $2x - 3$ (while the $-3$ shifts the exponent horizontally without changing its rate of change).

2. **Why the factor $\ln 5$ appears in $\dfrac{d}{dx}(5^x) = 5^x \ln 5$ (Base Conversion from $5$ to $e$):**
   The base $5$ is not the natural base $e \approx 2.71828$, so $\frac{d}{dx}(5^x) \neq 5^x$. Using the logarithmic identity $5 = e^{\ln 5}$, rewrite $5^x$ in base $e$:
   $$
   5^x = \left(e^{\ln 5}\right)^x = e^{(\ln 5)x}
   $$
   Now apply the Chain Rule with inner linear function $v(x) = (\ln 5)x$ (whose derivative is $v'(x) = \ln 5$):
   $$
   \frac{d}{dx}(5^x) = \frac{d}{dx}\left(e^{(\ln 5)x}\right) = e^{(\ln 5)x} \cdot \ln 5 = 5^x \ln 5
   $$
   Equivalently, from the limit definition of the derivative:
   $$
   \frac{d}{dx}(5^x) = \lim_{h\to 0}\frac{5^{x+h} - 5^x}{h} = 5^x \lim_{h\to 0}\frac{5^h - 1}{h} = 5^x \ln 5
   $$
   The factor $\ln 5$ is the **base-scaling constant** measuring the slope of $y = 5^x$ at $x = 0$ (since $5 > e$, $\ln 5 > 1$, so $5^x$ grows proportionally faster than $e^x$).

- **Explanation & Reasoning:**
  In $f(x) = e^{2x - 3} + 5^x$, the factor $2$ arises because the **exponent** is scaled ($2x - 3$ instead of $x$), whereas the factor $\ln 5$ arises because the **base** is non-natural ($5$ instead of $e$); rewriting $5^x = e^{x\ln 5}$ unifies both mechanisms under the Chain Rule, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
