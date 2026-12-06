# Second-Degree Curves and Surfaces

## Question

### Exercise 14. Cone and Cylinder
Compare

$$x^2+y^2=z^2$$

and

$$x^2+y^2=4.$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

> **Why this exercise:** teaches how to distinguish a cone from a cylinder by the behavior of their cross-sections.


## Solution

---

### 1. Surface 1: $x^2 + y^2 = z^2$ (Right Circular Double Cone)

Analyze the horizontal and vertical coordinate cross-sections of $x^2 + y^2 = z^2$:

1. **Horizontal Cross-Sections $z = c$ (planes parallel to the $xy$-plane):**
   $$x^2 + y^2 = c^2$$
   - **For $c \neq 0$:** A **circle** in the plane $z = c$ centered at $(0, 0, c)$ with radius $R_1(c) = \sqrt{c^2} = \lvert c \rvert$.
   - **For $c = 0$:** $x^2 + y^2 = 0$, which reduces to the **single apex (vertex) point** $(0, 0, 0)$.

2. **Vertical Cross-Section $x = 0$ (in the $yz$-plane):**
   $$0^2 + y^2 = z^2 \implies z^2 = y^2 \implies z = \pm y$$
   This consists of **two intersecting straight lines** ($z = y$ and $z = -y$) meeting at a $90^\circ$ angle at the origin $(0, 0, 0)$.

3. **Vertical Cross-Section $y = 0$ (in the $xz$-plane):**
   $$x^2 + 0^2 = z^2 \implies z^2 = x^2 \implies z = \pm x$$
   This also consists of **two intersecting straight lines** ($z = x$ and $z = -x$) crossing at $(0, 0, 0)$.

- **Qualitative Sketch ($x^2 + y^2 = z^2$ — Right Circular Double Cone):**
  ```text
               z
               ^
         . - ~ | ~ - .        <-- Circle at z = +c (R = |c|)
        (      |      )
         ' - ._|_. - '
          \    |    /
           \   |   /          <-- Slanted generator lines z = ±x, z = ±y
            \  |  /
  -----------+---*-----------> x, y   <-- Apex / vertex at (0, 0, 0)
            /  |  \
           /   |   \
          /    |    \
       . - ~ ~ | ~ ~ - .
      (        |        )     <-- Circle at z = -c (R = |c|)
       ' - . _ | _ . - '
               |
