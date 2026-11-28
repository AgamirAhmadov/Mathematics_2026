# Second-Degree Curves and Surfaces

## Question

### Exercise 7. Classifying a Second-Degree Equation
Determine the type of object described by:

1. $4x^2+9y^2=36$,
2. $x^2-y^2=1$,
3. $x^2-4y=0$,
4. $x^2+y^2+1=0$.

In the last case, explain why there are no real points.

> **Why this exercise:** develops quick recognition of the curve type and checking whether real solutions exist.


## Solution

---

### 1. Equation 1: $4x^2 + 9y^2 = 36$ (Ellipse)

Divide both sides of the equation by $36$ to convert it into canonical form:

$$
\frac{4x^2}{36} + \frac{9y^2}{36} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1
$$

- **Object Type:** **Ellipse** centered at the origin $(0, 0)$.
- **Key Features:** Both $x^2$ and $y^2$ appear with positive coefficients and unequal denominators ($9 \neq 4$). Its semiaxis lengths are $a = \sqrt{9} = 3$ (along the $x$-axis) and $b = \sqrt{4} = 2$ (along the $y$-axis).

---

### 2. Equation 2: $x^2 - y^2 = 1$ (Equilateral / Rectangular Hyperbola)

The equation is already in canonical form $\dfrac{x^2}{1^2} - \dfrac{y^2}{1^2} = 1$:

- **Object Type:** **Hyperbola** (specifically a rectangular or equilateral hyperbola) centered at $(0, 0)$ opening left and right along the $x$-axis.
- **Key Features:** The squared terms $x^2$ and $y^2$ have opposite signs with $+1$ on the right-hand side. Its vertices are $(\pm 1, 0)$ and its perpendicular asymptotes are $y = \pm x$.

---

### 3. Equation 3: $x^2 - 4y = 0$ (Parabola)

Isolate the squared term $x^2$ to put the equation into canonical form:

$$
x^2 = 4y
$$

- **Object Type:** **Parabola** with vertex at $(0, 0)$ opening upward along the positive $y$-axis.
- **Key Features:** Only one variable ($x$) is squared while the other variable ($y$) is linear. Comparing with $x^2 = 4py$ gives $4p = 4 \implies p = 1 > 0$, placing the focus at $(0, 1)$ and directrix at $y = -1$.

---

### 4. Equation 4: $x^2 + y^2 + 1 = 0$ (Empty Set / Imaginary Circle)

Move the constant term $+1$ to the right-hand side:

$$
x^2 + y^2 = -1
$$

- **Object Type:** **Empty set ($\varnothing$)** in the real plane $\mathbb{R}^2$ (often referred to as an *imaginary circle* with no real locus).
- **Explanation of Why There Are No Real Points:**
  For every pair of real numbers $(x, y) \in \mathbb{R}^2$, the square of any real number is non-negative:
  $$
  x^2 \ge 0 \quad \text{and} \quad y^2 \ge 0
  $$
  Consequently, their sum must also be non-negative:
  $$
  x^2 + y^2 \ge 0
  $$
  Because the left-hand side $x^2 + y^2$ is always greater than or equal to $0$, it can never equal the negative number $-1$ (or equivalently, $x^2 + y^2 + 1 \ge 1 > 0$ for all real $x, y$). Therefore, no real ordered pair $(x, y)$ satisfies the equation.

---

### 5. Summary Classification and Explanation & Reasoning

| Equation | Canonical Form | Object Type | Defining Algebraic Clue |
| :--- | :--- | :--- | :--- |
| $4x^2 + 9y^2 = 36$ | $\dfrac{x^2}{9} + \dfrac{y^2}{4} = 1$ | Ellipse | Sum of positive squares with unequal denominators; RHS $= 1$ |
| $x^2 - y^2 = 1$ | $\dfrac{x^2}{1} - \dfrac{y^2}{1} = 1$ | Hyperbola | Difference of squares ($+x^2, -y^2$); RHS $= 1$ |
| $x^2 - 4y = 0$ | $x^2 = 4y$ | Parabola | One squared variable ($x^2$) and one linear variable ($y$) |
| $x^2 + y^2 + 1 = 0$ | $x^2 + y^2 = -1$ | Empty set ($\varnothing$) | Sum of non-negative squares forced equal to a negative constant |

- **Explanation & Reasoning:**
  Classifying a second-degree equation without cross terms requires checking two things in order: first, the **signs and degrees of the variable terms** (identifying ellipse, hyperbola, or parabola), and second, the **sign of the constant term** on the right-hand side to verify consistency with non-negativity of real squares ($u^2 \ge 0$). Whenever a positive definite sum such as $x^2 + y^2$ is set equal to a negative number, the algebraic form mimics a circle of imaginary radius $R = i$, leaving zero points in $\mathbb{R}^2$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
