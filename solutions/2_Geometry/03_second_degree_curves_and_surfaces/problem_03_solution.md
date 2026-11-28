# Second-Degree Curves and Surfaces

## Question

### Exercise 3. Ellipse
For

$$\frac{x^2}{25}+\frac{y^2}{9}=1,$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

> **Why this exercise:** teaches how to read the size and orientation of an ellipse without additional conceptual machinery.


## Solution

---

### 1. Semiaxis Lengths

Compare the given equation with the canonical equation of an ellipse centered at the origin $(0, 0)$:

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$$

Match the denominators under $x^2$ and $y^2$:
- $a^2 = 25 \implies a = \sqrt{25} = 5$ (horizontal semiaxis along the $x$-axis)
- $b^2 = 9 \implies b = \sqrt{9} = 3$ (vertical semiaxis along the $y$-axis)

- **Results:**
  - **Horizontal semiaxis length ($x$-direction):** $a = 5$
  - **Vertical semiaxis length ($y$-direction):** $b = 3$

---

### 2. Intercepts with the Coordinate Axes

1. **Intercepts with the $x$-axis (set $y = 0$):**
   $$\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies x^2 = 25 \implies x = \pm 5$$
   The $x$-intercepts (major vertices) are **$(-5, 0)$** and **$(5, 0)$**.

2. **Intercepts with the $y$-axis (set $x = 0$):**
   $$\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3$$
   The $y$-intercepts (co-vertices) are **$(0, -3)$** and **$(0, 3)$**.

---

### 3. Sketch of the Ellipse

```text
                y
                ^
                |         (0,3)
                |       .-~~~~~-.
                |     /     |     \
  <-------------+----*------+------*-------------> x
             (-5,0)   \   (0,0)   /   (5,0)
                |       '-_____-'
                |         (0,-3)
                |
