# Derivatives

## Question

### Problem 13. A Multi-Layer Composition
For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

> **Why this problem:** it develops the chain rule as a method for working with multiple layers.


## Solution

---

### 1. Map the Function Layers from Input to Output

Trace how a numerical input $x$ moves forward through the composition $f(x) = e^{\sin(x^2)}$:

$$
x \xrightarrow{\;u = x^2\;} x^2 \xrightarrow{\;v = \sin u\;} \sin(x^2) \xrightarrow{\;w = e^v\;} e^{\sin(x^2)}
$$

Define each intermediate stage explicitly:
1. **Stage 1 (innermost):** $u(x) = x^2$, with derivative $\dfrac{du}{dx} = 2x$.
2. **Stage 2 (middle):** $v(u) = \sin u$, with derivative $\dfrac{dv}{du} = \cos u = \cos(x^2)$.
3. **Stage 3 (outermost):** $w(v) = e^v$, with derivative $\dfrac{dw}{dv} = e^v = e^{\sin(x^2)}$.

---

### 2. Compute $f'(x)$ by Differentiating from the Outside In

By the multi-step **Chain Rule**, the total rate of change $\dfrac{df}{dx}$ is the product of the rates of change across every layer:

$$
\frac{df}{dx} = \frac{dw}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}
$$

Peel off the outer exponential layer first, then the sine layer, and finally the inner square:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\Bigl[e^{\sin(x^2)}\Bigr] \\
      &= e^{\sin(x^2)} \cdot \frac{d}{dx}\bigl[\sin(x^2)\bigr] && \text{(outermost layer: } e^v\text{)} \\
      &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot \frac{d}{dx}\bigl(x^2\bigr) && \text{(middle layer: } \sin u\text{)} \\
      &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x && \text{(innermost layer: } x^2\text{)} \\
      &= 2x\cos(x^2)e^{\sin(x^2)}
\end{aligned}
$$

- **Result:**
  $$
  f'(x) = 2x\cos(x^2)e^{\sin(x^2)}
  $$

---

### 3. Sign Analysis & Behavior Around $x = 0$

Notice that $e^{\sin(x^2)} > 0$ for every $x \in \mathbb{R}$ because the real exponential function is strictly positive everywhere. Near $x = 0$ (where $x^2$ is small and $\cos(x^2) \approx 1 > 0$), the sign of $f'(x) = 2x\cos(x^2)e^{\sin(x^2)}$ is governed by $2x$:
- For small $x < 0$: $f'(x) < 0$ ($f$ decreases toward $x = 0$).
- At $x = 0$: $f'(0) = 2(0)\cos(0)e^{\sin(0)} = 0$ (horizontal tangent line $y = e^0 = 1$ at $(0, 1)$).
- For small $x > 0$: $f'(x) > 0$ ($f$ increases away from $x = 0$).

Because $f(x) = e^{\sin(x^2)}$ is even ($f(-x) = f(x)$), $(0, 1)$ is a **local minimum**, while away from the origin the sign oscillates whenever $\cos(x^2) = 0$ (i.e., $x^2 = \frac{\pi}{2} + k\pi$ for integers $k \ge 0$, where $\sin(x^2)$ reaches $\pm 1$ and $e^{\sin(x^2)}$ reaches its local extrema $e^{\pm 1}$).

---

### 4. Why Differentiation Moves Through the Layers in Reverse Order

- **Explanation & Reasoning:**
  1. **Evaluation Order vs. Differentiation Order:** Evaluating $f(x) = e^{\sin(x^2)}$ for a given number $x$ runs **left-to-right** (inside-out): first compute $u = x^2$, then $v = \sin u$, and finally $w = e^v$. Differentiation runs **right-to-left** (outside-in) because we only know a basic derivative formula for the **outermost** operation acting on the whole expression at that moment:
     - First, the entire expression has the form $e^{\text{(something)}}$, so the only rule that sees the whole function is $\frac{d}{dv}(e^v) = e^v$, leaving $\frac{d}{dx}[\sin(x^2)]$ as the remaining subproblem.
     - Next, $\sin(x^2)$ has the form $\sin\text{(something)}$, so $\frac{d}{du}(\sin u) = \cos u$ peels off the sine, leaving $\frac{d}{dx}(x^2)$ as the innermost piece.
     - Finally, $x^2$ is an elementary power function, differentiated directly to $2x$.
  2. **Why Multiplication Connects the Reverse Steps:** Each step multiplies by the derivative of the next deeper layer ($\frac{dw}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}$), chaining together how a change in $x$ propagates through $x^2$, then through $\sin(x^2)$, and finally scales the output of $e^{\sin(x^2)}$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
