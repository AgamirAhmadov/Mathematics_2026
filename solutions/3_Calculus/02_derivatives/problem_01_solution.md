# Derivatives

## Question

### Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line
For

$$
f(x)=3x^5-2x^3+7x-4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

> **Why this problem:** it reinforces the power rule and connects the value of the derivative at a point with the geometric meaning of the tangent slope.


## Solution

---

### 1. Find the Derivative $f'(x)$

Because $f(x) = 3x^5 - 2x^3 + 7x - 4$ is a linear combination of power functions, apply three basic differentiation rules step by step:
1. **Sum and Difference Rule:** $\dfrac{d}{dx}[u(x) \pm v(x)] = u'(x) \pm v'(x)$ allows us to differentiate each term separately.
2. **Constant Multiple Rule:** $\dfrac{d}{dx}[c \cdot u(x)] = c \cdot u'(x)$ lets us pull constant coefficients ($3$, $-2$, and $7$) outside the derivative.
3. **Power Rule & Constant Rule:** $\dfrac{d}{dx}(x^n) = n x^{n-1}$ for any real exponent $n$, and $\dfrac{d}{dx}(c) = 0$ for any constant term.

Differentiating term by term:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\left(3x^5 - 2x^3 + 7x - 4\right) \\
      &= 3\frac{d}{dx}(x^5) - 2\frac{d}{dx}(x^3) + 7\frac{d}{dx}(x^1) - \frac{d}{dx}(4) \\
      &= 3(5x^4) - 2(3x^2) + 7(1x^0) - 0 \\
      &= 15x^4 - 6x^2 + 7
\end{aligned}
$$

- **Result:**
  $$
  f'(x) = 15x^4 - 6x^2 + 7
  $$

---

### 2. Evaluate $f'(0)$ and $f'(1)$ and Determine Their Signs

Substitute $x = 0$ and $x = 1$ into the derivative formula $f'(x) = 15x^4 - 6x^2 + 7$:

1. **At $x = 0$:**
   $$
   f'(0) = 15(0)^4 - 6(0)^2 + 7 = 0 - 0 + 7 = 7
   $$
   - **Sign:** $f'(0) = 7 > 0$ (**positive**).

2. **At $x = 1$:**
   $$
   f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16
   $$
   - **Sign:** $f'(1) = 16 > 0$ (**positive**).

---

### 3. Geometric Meaning for the Tangent Lines at $x = 0$ and $x = 1$

Geometrically, the value $f'(a)$ equals the exact **slope** $m_{\tan}$ of the tangent line to the graph $y = f(x)$ at the point $(a, f(a))$:

| Point $x = a$ | Point on Graph $(a, f(a))$ | Derivative $f'(a)$ | Sign | Tangent Line Slope & Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **$x = 0$** | $(0, -4)$ | $f'(0) = 7$ | Positive ($> 0$) | Tangent line $y = 7x - 4$ rises steeply to the right ($7$ units up per $1$ unit right); $f$ is strictly increasing at $x = 0$. |
| **$x = 1$** | $(1, 4)$ | $f'(1) = 16$ | Positive ($> 0$) | Tangent line $y = 16(x - 1) + 4 = 16x - 12$ rises more than twice as steeply ($16$ units up per $1$ unit right); $f$ is increasing even faster at $x = 1$. |

- **Explanation & Reasoning:**
  1. **Why These Rules Were Used:** A polynomial is built solely by scaling and adding integer powers $x^n$. Because differentiation is a linear operator, the sum/difference and constant-multiple rules break the polynomial into individual monomials, and the power rule lowers each exponent by $1$ while dropping the constant shift $-4$ (since a vertical shift does not tilt the graph).
  2. **What the Positive Signs Say About the Graph:** Because both $f'(0) = 7 > 0$ and $f'(1) = 16 > 0$ are strictly positive, the tangent lines at $(0, -4)$ and $(1, 4)$ both slant upward from left to right, meaning the function $f(x)$ is increasing at both locations—and because $16 > 7$, the curve climbs significantly more steeply at $x = 1$ than at $x = 0$ (in fact, completing the square gives $f'(x) = 15(x^2 - \frac{1}{5})^2 + \frac{32}{5} > 0$, showing that the slope is strictly positive everywhere on $\mathbb{R}$), formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
