# Second-Degree Curves and Surfaces

## Question

### Exercise 2. Circle by Completing the Square
Reduce

$$
x^2+y^2-6x+4y-3=0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

> **Why this exercise:** practices completing the square as a transition from a general equation to the geometry of the object.


## Solution

---

### 1. Reduce to Canonical Form by Completing the Square

Start with the general second-degree equation:

$$
x^2 + y^2 - 6x + 4y - 3 = 0
$$

Group the $x$-terms and $y$-terms together, and move the constant term to the right-hand side:

$$
(x^2 - 6x) + (y^2 + 4y) = 3
$$

Complete the square inside each group by adding $\left(\frac{b}{2}\right)^2$ to both sides:
- For $x^2 - 6x$: $\left(\frac{-6}{2}\right)^2 = (-3)^2 = 9$.
- For $y^2 + 4y$: $\left(\frac{4}{2}\right)^2 = 2^2 = 4$.

Add $9$ and $4$ to both sides of the equation:

$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4
$$

Factor each trinomial into a squared binomial and simplify the right-hand side:

$$
(x - 3)^2 + (y + 2)^2 = 16
$$

- **Canonical Form:**
  $$
  (x - 3)^2 + (y + 2)^2 = 4^2
  $$

---

### 2. Identify the Center and Radius

Compare $(x - 3)^2 + (y + 2)^2 = 16$ with the standard canonical equation of a circle $(x - h)^2 + (y - k)^2 = R^2$:

- **Center:** $C = (h, k) = (3, -2)$
- **Radius:** $R = \sqrt{16} = 4$

---

### 3. Substitute Two Simple Points into Both Forms of the Equation

Choose two cardinal points on the circle by moving $R = 4$ units horizontally or vertically from the center $(3, -2)$:
- **Point 1 (rightmost point):** $P_1 = (3 + 4, \; -2) = (7, -2)$
- **Point 2 (topmost point):** $P_2 = (3, \; -2 + 4) = (3, 2)$

#### Verification for $P_1 = (7, -2)$
- **In Canonical Form ($(x - 3)^2 + (y + 2)^2 = 16$):**
  $$
  (7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16 + 0 = 16 \quad (\text{True})
  $$
- **In General Form ($x^2 + y^2 - 6x + 4y - 3 = 0$):**
  $$
  7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 53 - 53 = 0 \quad (\text{True})
  $$

#### Verification for $P_2 = (3, 2)$
- **In Canonical Form ($(x - 3)^2 + (y + 2)^2 = 16$):**
  $$
  (3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 0 + 16 = 16 \quad (\text{True})
  $$
- **In General Form ($x^2 + y^2 - 6x + 4y - 3 = 0$):**
  $$
  3^2 + 2^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 21 - 21 = 0 \quad (\text{True})
  $$

- **Explanation & Reasoning:**
  In expanded general form, the linear terms $-6x$ and $+4y$ obscure the geometric location of the circle because they represent shifts away from the origin. Completing the square absorbs those linear terms into $(x - h)^2$ and $(y - k)^2$, directly revealing the translation to the center $(3, -2)$ and consolidating the constants into $R^2 = 16$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
