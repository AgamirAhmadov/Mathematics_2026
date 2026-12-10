# Derivatives

## Question

### Problem 7. A Trigonometric Composition
For

$$f(x)=\sin(x^2+1)$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

> **Why this problem:** it reinforces the chain rule in a different type of composition.


## Solution

---

### 1. Identify the Outer Function, Inner Function, and Inner Derivative

The function $f(x) = \sin(x^2 + 1)$ is a composite function $f(x) = g(u(x))$ in which a quadratic expression feeds into the sine function:

1. **Outer function:**
   $$g(u) = \sin u, \qquad \text{with outer derivative } g'(u) = \frac{d}{du}(\sin u) = \cos u$$
2. **Inner function:**
   $$u(x) = x^2 + 1$$
3. **Derivative of the inner function:**
   $$u'(x) = \frac{d}{dx}(x^2 + 1) = 2x + 0 = 2x$$

---

### 2. Compute the Derivative $f'(x)$ Using the Chain Rule

Apply the **Chain Rule** $\dfrac{d}{dx}\bigl[g(u(x))\bigr] = g'(u(x)) \cdot u'(x)$:

$$\begin{aligned} f'(x) &= \frac{d}{dx}\bigl[\sin(x^2 + 1)\bigr] \\ &= \cos(x^2 + 1) \cdot \frac{d}{dx}(x^2 + 1) \\ &= \cos(x^2 + 1) \cdot 2x \\ &= 2x\cos(x^2 + 1) \end{aligned}$$

- **Result:**
  $$f'(x) = 2x\cos(x^2 + 1)$$

---

### 3. Evaluate $f'(0)$ and Determine Its Sign

Substitute $x = 0$ into $f'(x) = 2x\cos(x^2 + 1)$:

$$f'(0) = 2(0)\cos(0^2 + 1) = 0 \cdot \cos(1) = 0$$

- **Sign of $f'(0)$:**
  Since $f'(0) = 0$, the derivative at $x = 0$ is **zero (neither positive nor negative)**.

---

### 4. Geometric Interpretation & Local Sign Check Around $x = 0$

Check how $f'(x) = 2x\cos(x^2 + 1)$ behaves immediately to the
