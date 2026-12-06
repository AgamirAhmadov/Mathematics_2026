# Second-Degree Curves and Surfaces

## Question

### Exercise 13. Intersection of a Sphere and a Plane
Given the sphere

$$x^2+y^2+z^2=25$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

> **Why this exercise:** connects a surface equation with the geometry of its intersection.


## Solution

---

### 1. Intersection Curve and Radius at $z = 3$

The given sphere $x^2 + y^2 + z^2 = 25$ is centered at the origin $(0, 0, 0)$ with radius $R_{\text{sphere}} = \sqrt{25} = 5$.

Substitute $z = 3$ into the sphere's equation:

$$x^2 + y^2 + 3^2 = 25 \implies x^2 + y^2 + 9 = 25 \implies x^2 + y^2 = 16$$

- **Equation of the Intersection Curve:**
  In the horizontal plane $z = 3$, the intersection is defined by the system:
  $$\begin{cases} x^2 + y^2 = 16 \\ z = 3 \end{cases}$$
- **Geometric Type & Radius:**
  This is a **circle** lying in the plane $z = 3$, centered at $(0, 0, 3)$, with radius:
  $$r = \sqrt{16} = 4$$

---

### 2. Behavior of the Cross-Section $z = c$ Depending on $c$

Substitute a general horizontal plane $z = c$ into the sphere's equation:

$$x^2 + y^2 + c^2 = 25 \implies x^2 + y^2 = 25 - c^2$$

Because $x^2 + y^2 \ge 0$ for all real coordinates $(x, y)$, the sign of $25 - c^2$ divides the behavior of the intersection into three distinct cases:

| Condition on $c$ | Value of $25 - c^2$ | Geometric Description of Intersection | Center & Radius |
| :--- | :--- | :--- | :--- |
| **$\lvert c \rvert < 5$** ($-5 < c < 5$) | $25 - c^2 > 0$ (strictly positive) | **Circle** in the plane $z = c$ ($x^2 + y^2 = 25 - c^2$) | Center $(0, 0, c)$, radius $r(c) = \sqrt{25 - c^2}$ |
| **$\lvert c \rvert = 5$** ($c = \pm 5$) | $25 - c^2 = 0$ | **Single point** (plane is tangent to the sphere at its poles) | Center $(0, 0, 5)$ or $(0, 0, -5)$, degenerate radius $r = 0$ |
| **$\lvert c \rvert > 5$** ($c < -5$ or $c > 5$) | $25 - c^2 < 0$ (strictly negative) | **No real intersection** (empty set $\varnothing$; plane misses the sphere) | None (no real solutions to $x^2 + y^2 < 0$) |

---

### 3. Geometric Interpretation & Explanation & Reasoning

1. **Right-Triangle Relation (Pythagorean Theorem):**
   For any plane $z = c$ with $\lvert c \rvert < 5$, the perpendicular distance from the sphere's center $(0, 0, 0)$ to the cutting plane is $\lvert c \rvert$, and the distance from $(0, 0, 0)$ to any point $(x, y, c)$ on the intersection circle is the sphere's radius $R = 5$. These form a right triangle with hypotenuse $5$ and legs $\lvert c \rvert$ and $r(c)$, giving:
   $$r(c)^2 + c^2 = 5^2 \implies r(c) = \sqrt{25 - c^2}$$
   At $c = 3$, this produces the classic $3\text{–}4\text{–}5$ right triangle ($3^2 + 4^2 = 5^2 \implies r = 4$).

2. **Variation of the Slice from Equator to Poles:**
   - **Equatorial Maximum ($c = 0$):** The plane $z = 0$ passes directly through the center of the sphere, producing the **great circle** $x^2 + y^2 = 25$ of maximum radius $r(0) = 5$.
   - **Shrinking Parallel Circles ($0 < \lvert c \rvert < 5$):** As $\lvert c \rvert$ moves away from $0$ toward $5$, the right-hand side $25 - c^2$ decreases continuously, so the cross-sectional circle shrinks symmetrically in both the upper and lower hemispheres.
   - **
