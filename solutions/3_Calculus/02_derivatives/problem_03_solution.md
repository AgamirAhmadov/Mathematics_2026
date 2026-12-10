# Derivatives

## Question

### Problem 3. The Product Rule — Why Is It Needed?
For

$$f(x)=(x^2+1)e^x$$

compute the derivative. Then compare the correct result with the incorrect idea

$$f'(x)\stackrel{?}{=}(2x)e^x$$

and explain which term is missing.

> **Why this problem:** it teaches the product rule by analyzing a common mistake.


## Solution

---

### 1. Identify the Structure and Apply the Product Rule

The function $f(x) = (x^2 + 1)e^x$ is the **product** of two non-constant differentiable functions of $x$:
- First factor: $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$.
- Second factor: $v(x) = e^x$, with derivative $v'(x) = e^x$.

Because differentiation is **not** multiplicative—that is, $(u \cdot v)' \neq u' \cdot v'$—we must use the **Product Rule**:

$$\frac{d}{dx}[u(x)v(x)] = u'(x)v(x) + u(x)v'(x)$$

Substitute $u(x)$, $u'(x)$, $v(x)$, and $v'(x)$ into the formula:

$$\begin{aligned} f'(x) &= \frac{d}{dx}(x^2 + 1) \cdot e^x + (x^2 + 1) \cdot \frac{d}{dx}(e^x) \\ &= (2x)e^x + (x^2 + 1)e^x \end{aligned}$$

Factor out the common exponential term $e^x$ to simplify:

$$f'(x) = \left(2x + x^2 + 1\right)e^x = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x$$

- **Result:**
  $$f'(x) = 2xe^x + (x^2 + 1)e^x = (x + 1)^2 e^x$$

---

### 2. Comparison with the Incorrect Idea and Identification of the Missing Term

Compare the true derivative directly against the naive candidate formula:

| Expression | Formula | Value at $x = 0$ | Sign Behavior |
| :--- | :--- | :--- | :--- |
| **Correct Derivative** | $f'(x) = \mathbf{2xe^x} + \mathbf{(x^2 + 1)e^x} = (x + 1)^2 e^x$ | $f'(0) = (0 + 1)^2 e^0 = \mathbf{1}$ | $f'(x) \ge 0$ everywhere (strictly increasing on $\mathbb{R}$, horizontal inflection at $x = -1$) |
| **Incorrect Idea** | $g(x) = 2xe^x$ | $g(0) = 2(0)e^0 = \mathbf{0}$ | Changes sign at $x = 0$ (falsely predicts a local minimum at $x = 0$) |

- **Which Term Is Missing:**
  The incorrect expression $(2x)e^x$ computes only $u'(x)v(x)$ and completely omits the second term:
  $$u(x)v'(x) = (x^2 + 1)e^x$$
  *(Equivalently, in expanded polynomial-exponential form, the missing piece is $x^2 e^x + e^x$.)*

---

### 3. Why the Product Rule Is Needed (Algebraic & Geometric Intuition)

1. **First-Principles (Increment) Explanation:**
   When $x$ increases by a small step $\Delta x$, *both* factors $u(x)$ and $v(x)$ change simultaneously:
   $$\Delta(uv) = (u + \Delta u)(v + \Delta v) - uv = (\Delta u)v + u(\Delta v) + (\Delta u)(\Delta v)$$
   Dividing by $\Delta x$ and taking the limit as $\Delta x \to 0$ eliminates the second-order corner term $\frac{\Delta u}{\Delta x}\Delta v \to u'(x) \cdot 0 = 0$, leaving **
