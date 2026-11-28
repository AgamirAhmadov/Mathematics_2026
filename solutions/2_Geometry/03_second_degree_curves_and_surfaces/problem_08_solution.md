# Second-Degree Curves and Surfaces

## Question

### Exercise 8. Sphere
Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

> **Why this exercise:** transfers the technique known from circles from two dimensions to three.


## Solution

---

### 1. Reduce to Canonical Form by Completing the Square

Start with the general second-degree equation in three variables:

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

Group the $x$-, $y$-, and $z$-terms together, and move the constant term to the right-hand side:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2
$$

Complete the square for each variable by adding $\left(\frac{b}{2}\right)^2$ to both sides:
- For $x^2 - 4x$: $\left(\frac{-4}{2}\right)^2 = (-2)^2 = 4$.
- For $y^2 + 2y$: $\left(\frac{2}{2}\right)^2 = 1^2 = 1$.
- For $z^2 - 6z$: $\left(\frac{-6}{2}\right)^2 = (-3)^2 = 9$.

Add $4$, $1$, and $9$ to both sides of the equation:

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9
$$

Factor each quadratic trinomial into a squared binomial and simplify the right-hand side:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

- **Canonical Form:**
  $$
  (x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 4^2
  $$

---

### 2. Identify the Center and Radius

Compare $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$ with the standard canonical equation of a sphere $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:

- **Center:** $C = (x_0, y_0, z_0) = (2, -1, 3)$
- **Radius:** $R = \sqrt{16} = 4$

---

### 3. Give Two Points on the Sphere and Check Them in the Equation

Obtain two simple points on the sphere by stepping $R = 4$ units along a coordinate axis from the center $C = (2, -1, 3)$:
- **Point 1 (step $+4$ along the $x$-axis):** $P_1 = (2 + 4, \; -1, \; 3) = (6, -1, 3)$
- **Point 2 (step $+4$ along the $z$-axis):** $P_2 = (2, \; -1, \; 3 + 4) = (2, -1, 7)$

#### Check for $P_1 = (6, -1, 3)$
- **In General Form ($x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$):**
  $$
  6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 46 - 46 = 0 \quad (\text{True})
  $$
- **In Canonical Form ($(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$):**
  $$
  (6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0^2 + 0^2 = 16 \quad (\text{True})
  $$

#### Check for $P_2 = (2, -1, 7)$
- **In General Form ($x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$):**
  $$
  2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2 = 4 + 1 + 49 - 8 - 2 - 42 - 2 = 54 - 54 = 0 \quad (\text{True})
  $$
- **In Canonical Form ($(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$):**
  $$
  (2 - 2)^2 + (-1 + 1)^2 + (7 - 3)^2 = 0^2 + 0^2 + 4^2 = 16 \quad (\text{True})
  $$

---

### 4. Explanation & Reasoning

- **Explanation & Reasoning:**
  In three-dimensional Euclidean space ($\mathbb{R}^3$), the squared distance from any point $(x, y, z)$ to a fixed center $(x_0, y_0, z_0)$ is $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2$. Completing the square independently in $x$, $y$, and $z$ absorbs the linear shift terms ($-4x$, $+2y$, $-6z$) into three perfect squares, directly revealing the sphere's center $(2, -1, 3)$ and consolidating the constant offset into $R^2 = 16$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
