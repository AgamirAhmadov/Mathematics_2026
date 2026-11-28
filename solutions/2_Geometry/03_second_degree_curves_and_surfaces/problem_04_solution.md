# Second-Degree Curves and Surfaces

## Question

### Exercise 4. Parabola
For

$$y^2=12x,$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x=3$ and use them to make a sketch.

> **Why this exercise:** teaches how to move from the equation of a parabola to its basic geometry.


## Solution

---

### 1. Identify the Vertex, Axis of Symmetry, and Opening Direction

Compare $y^2 = 12x$ with the canonical horizontal parabola equation $y^2 = 4px$ (or $(y - k)^2 = 4p(x - h)$):

- **Vertex:** Because there are no shift terms subtracted from $x$ or $y$, the vertex sits at the origin **$V = (0, 0)$**.
- **Axis of Symmetry:** Since $y$ is the squared variable, replacing $y$ with $-y$ leaves the equation unchanged ($(-y)^2 = y^2 = 12x$). Therefore, the parabola is symmetric across the **$x$-axis** (the line $y = 0$).
- **Opening Direction:** Matching $4p = 12$ gives the focal parameter $p = 3 > 0$. Furthermore, because $y^2 \ge 0$ for all real $y$, the equation $12x = y^2 \ge 0$ forces $x \ge 0$. Thus, the parabola **opens to the right** (along the positive $x$-axis), with focus at $F = (p, 0) = (3, 0)$ and directrix $x = -3$.

---

### 2. Find Points on the Parabola for $x = 3$

Substitute $x = 3$ into the parabola equation $y^2 = 12x$:

$$y^2 = 12(3) = 36 \implies y = \pm\sqrt{36} = \pm 6$$

- **Points at $x = 3$:**
  - Upper point: **$P_1 = (3, 6)$**
  - Lower point: **$P_2 = (3, -6)$**

*(Note: Because $x = 3 = p$, the segment connecting $(3, -6)$ and $(3, 6)$ passes directly through the focus $(3, 0)$ and forms the latus rectum of length $4p = 12$.)*

---

### 3. Sketch of the Parabola

Plot the vertex $V = (0, 0)$ and the two symmetric anchor points $(3, 6)$ and $(3, -6)$:

```text
           y
           ^
           |          * (3,6)
           |        /
           |      /
           |    /
  ---------+---*------*-----------> x
           | (0,0)  (3,0)
           |    \
           |      \
           |        \
           |          * (3,-6)
