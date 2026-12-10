# Derivatives

## Question

### Problem 5. The Chain Rule as Working Through Layers
For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

> **Why this problem:** it teaches how to recognize the structure of a composition instead of memorizing the rule as a meaningless pattern.


## Solution

---

### 1. Identify the Outer and Inner Function Layers

The function $f(x) = (3x^2 - 2x + 1)^5$ is a composite function $f(x) = g(u(x))$ built from two nested operations:
1. **Inner function (first step — polynomial inside the parentheses):**
   $$
   u(x) = 3x^2 - 2x + 1
   $$
2. **Outer function (second step — raising that intermediate value to the 5th power):**
   $$
   g(u) = u^5
   $$

Check the composition: substituting $u = u(x)$ into $g(u)$ recovers $g(u(x)) = (3x^2 - 2x + 1)^5 = f(x)$.

---

### 2. Compute the Derivatives of Both Layers

Differentiate each layer with respect to its own input variable using the power, constant multiple, and sum/difference rules:
1. **Derivative of the outer function with respect to $u$:**
   $$
   g'(u) = \frac{d}{du}\left(u^5\right) = 5u^4
   $$
2. **Derivative of the inner function with respect to $x$:**
   $$
   u'(x) = \frac{d}{dx}\left(3x^2 - 2x + 1\right) = 6x - 2 = 2(3x - 1)
   $$

---

### 3. Combine the Results According to the Chain Rule

Apply the **Chain Rule**:

$$
f'(x) = \frac{d}{dx}\bigl[g(u(x))\bigr] = g'(u(x)) \cdot u'(x)
$$

Evaluate the outer derivative $g'(u) = 5u^4$ at the inner expression $u = 3x^2 - 2x + 1$, and multiply by the inner derivative $u'(x) = 6x - 2$:

$$
\begin{aligned}
f'(x) &= 5\left(3x^2 - 2x + 1\right)^4 \cdot (6x - 2) \\
      &= 5\left(3x^2 - 2x + 1\right)^4 \cdot 2(3x - 1) \\
      &= 10(3x - 1)\left(3x^2 - 2x + 1\right)^4
\end{aligned}
$$

- **Result:**
  $$
  f'(x) = 5(3x^2 - 2x + 1)^4(6x - 2) = 10(3x - 1)(3x^2 - 2x + 1)^4
  $$

---

### 4. Sign Analysis & Quick Verification at $x = 0$

Notice that the discriminant of the inner quadratic $3x^2 - 2x + 1$ is $\Delta = (-2)^2 - 4(3)(1) = -8 < 0$, so $3x^2 - 2x + 1 > 0$ everywhere on $\mathbb{R}$, and its fourth power $(3x^2 - 2x + 1)^4 > 0$ is strictly positive for all $x \in \mathbb{R}$. Thus the sign of $f'(x)$ depends solely on the linear factor $10(3x - 1)$:
- For $x < \frac{1}{3}$: $f'(x) < 0$ ($f$ is strictly decreasing).
- At $x = \frac{1}{3}$: $f'\!\left(\frac{1}{3}\right) = 0$ (global minimum at the vertex of the inner parabola).
- For $x > \frac{1}{3}$: $f'(x) > 0$ ($f$ is strictly increasing).

**Quick Verification at $x = 0$:**
- From our chain-rule formula: $f'(0) = 10(3(0) - 1)(0 - 0 + 1)^4 = 10(-1)(1) = -10$.
- By expanding the lowest-degree terms of $(1 - 2x + 3x^2)^5$ via the binomial theorem:
  $$
  f(x) = \bigl(1 + (-2x + 3x^2)\bigr)^5 = 1 + 5(-2x + 3x^2) + \mathcal{O}(x^2) = 1 - 10x + \mathcal{O}(x^2)
  $$
  The linear coefficient near $x = 0$ is $-10$, confirming $f'(0) = -10$.

---

### 5. Origin of the Additional Factor & Explanation & Reasoning

- **Explanation & Reasoning:**
  1. **Why the Chain Rule Was Used:** The independent variable $x$ is not raised directly to the $5$th power; instead, $x$ first passes through the inner polynomial $u = 3x^2 - 2x + 1$, and that intermediate output $u$ is then raised to the $5$th power by $g(u) = u^5$. Differentiating only the outer power would give $5(3x^2 - 2x + 1)^4$, which measures $\frac{dg}{du}$—the rate of change of $f$ *per unit change in $u$*, not per unit change in $x$.
  2. **Origin of the Additional Factor $(6x - 2)$:** Using Leibniz notation makes the scaling transparent:
     $$
     \frac{df}{dx} = \frac{dg}{du} \cdot \frac{du}{dx}
     $$
     When $x$ nudges by a small amount $\Delta x$, the inner polynomial changes by $\Delta u \approx u'(x)\,\Delta x = (6x - 2)\,\Delta x$, and the outer fifth power amplifies that change by $\Delta g \approx g'(u)\,\Delta u = 5u^4 \cdot (6x - 2)\,\Delta x$. The additional factor $u'(x) = 6x - 2$ is therefore the **local sensitivity (amplification rate)** converting a change in $x$ into a change in $u$ before the outer $5$th-power layer acts on it, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
