# Second-Degree Curves and Surfaces

## Question

### Exercise 10. Paraboloids
Compare

$$z=x^2+y^2$$

and

$$z=x^2-y^2.$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

> **Why this exercise:** teaches how to distinguish two basic types of paraboloids from their cross-sections.


## Solution

---

### 1. Surface 1: $z = x^2 + y^2$ (Circular / Elliptic Paraboloid)

Analyze the coordinate plane slices and horizontal level curves of $z = x^2 + y^2$:

1. **Vertical Cross-Section $x = 0$ (in the $yz$-plane):**
   $$z = 0^2 + y^2 \implies z = y^2$$
   This is an **upward-opening parabola** with vertex at the origin $(0, 0, 0)$ and axis of symmetry along the positive $z$-axis.

2. **Vertical Cross-Section $y = 0$ (in the $xz$-plane):**
   $$z = x^2 + 0^2 \implies z = x^2$$
   This is also an **upward-opening parabola** with vertex at $(0, 0, 0)$, opening in the exact same upward direction as the $x = 0$ slice.

3. **Horizontal Cross-Sections $z = c$ (planes parallel to the $xy$-plane):**
   $$x^2 + y^2 = c$$
   - **For $c > 0$:** A **circle** centered at $(0, 0, c)$ of radius $R = \sqrt{c}$. As $c$ increases, the circles widen continuously.
   - **For $c = 0$:** A **single point** at the vertex $(0, 0, 0)$.
   - **For $c < 0$:** **Empty set ($\varnothing$)**, because $x^2 + y^2 \ge 0$ for all real $(x, y)$, so no part of the surface exists below the $xy$-plane.

- **Qualitative Sketch ($z = x^2 + y^2$ — Bowl / Cup Shape):**
  ```text
              z
              ^
         . - ~|~ - .        <-- Circular level curve z = c > 0
       (      |      )
        ' - ._|_. - '
         \    |    /        <-- Upward parabolas (x = 0 and y = 0)
          \   |   /
           \  |  /
            ' * '           <-- Global minimum vertex (0,0,0)
