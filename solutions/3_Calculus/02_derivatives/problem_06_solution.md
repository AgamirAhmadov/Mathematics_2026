# Derivatives

## Question

### Problem 6. Product Rule and Trigonometry
For

$$f(x)=x\sin x+\cos x$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

> **Why this problem:** it combines the product rule with trigonometric derivatives and geometric interpretation.


## Solution

---

### 1. Identify the Structure and Compute the Derivative $f'(x)$

The function $f(x) = x\sin x + \cos x$ is a sum of two terms:
1. **First term ($x \sin x$):** A **product** of two non-constant differentiable functions, $u(x) = x$ and $v(x) = \sin x$, requiring the **Product Rule** $(uv)' = u'v + uv'$.
2. **Second term ($\cos x$):** A basic trigonometric function with derivative $\dfrac{d}{dx}(\cos x) = -\sin x$.

Apply the **Sum Rule**, **Product Rule**, and standard trigonometric derivatives ($\frac{d}{dx}(\sin x) = \cos x$ and $\frac{d}{dx}(\cos x) = -\sin x$):

$$\begin{aligned} f'(x) &= \frac{d}{dx}(x\sin x) + \frac{d}{dx}(\cos x) \\ &= \left[\frac{d}{dx}(x) \cdot \sin x + x \cdot \frac{d}{dx}(\sin x)\right] + (-\sin x) \\ &= (1 \cdot \sin x + x \cdot \cos x) - \sin x \\ &= \sin x + x\cos x - \sin x \end{aligned}$$

Combine like terms—the $+\sin x$ from differentiating $x$ in the product cancels cleanly with the $-\sin x$ from differentiating $\cos x$:

$$f'(x) = x\cos x$$

- **Result:**
  $$f'(x) = x\cos x$$

---

### 2. Compute $f'(0)$ and Interpret the Tangent Line Direction

Substitute $x = 0$ into the simplified derivative $f'(x) = x\cos x$:

$$f'(0) = 0 \cdot \cos(0) = 0 \cdot 1 = 0$$

Also evaluate the function value at $x = 0$ to locate the point of tangency:

$$f(0) = 0 \cdot \sin(0) + \cos(0) = 0 + 1 = 1$$

- **Geometric Interpretation of the Tangent Line at $(0, 1)$:**
  - Because $f'(0) = 0$, the slope of the tangent line to the
