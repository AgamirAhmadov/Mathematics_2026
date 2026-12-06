# Second-Degree Curves and Surfaces

## Question

### Exercise 5. Hyperbola and Asymptotes
For

$$\frac{x^2}{16}-\frac{y^2}{9}=1,$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

> **Why this exercise:** shows the role of asymptotes in understanding the global shape of a hyperbola.


## Solution

---

### 1. Intercepts with the $x$-Axis

Compare $\dfrac{x^2}{16} - \dfrac{y^2}{9} = 1$ with the canonical horizontal hyperbola equation $\dfrac{x^2}{a^2} - \dfrac{y^2}{b^2} = 1$, which gives $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$.

To find the $x$-intercepts (vertices), set $y = 0$:

$$\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies \frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = \pm 4$$

*(Note: Setting $x = 0$ yields $-\frac{y^2}{9} = 1 \implies y^2 = -9$, confirming there are no real $y$-intercepts.)*

- **Results:**
  - The $x$-intercepts (vertices) are **$(-4, 0)$** and **$(4, 0)$**.

---

### 2. Equations of the Asymptotes

Replace the constant $1$ on the right-hand side of the canonical equation with $0$ and solve for $y$:

$$\frac{x^2}{16} - \frac{y^2}{9} = 0 \implies \frac{y^2}{9} = \frac{x^2}{16} \implies y^2 = \frac{9}{16}x^2 \implies y = \pm\frac{3}{4}x$$

- **Results:**
  - The two asymptotes are the lines **$y = \dfrac{3}{4}x$** and **$y = -\dfrac{3}{4}x$**.

---

### 3. Sketch of the Hyperbola and Asymptotes

Draw the central reference rectangle bounded by $x = \pm 4$ and $y = \pm 3$, extend its diagonals as the asymptotes $y = \pm\frac{3}{4}x$, and draw the left branch opening leftward from vertex $V_1(-4, 0)$ and the right branch opening rightward from vertex $V_2(4, 0)$ so both branches hug the asymptotes as $\lvert x \rvert$ increases:

```text
                      y
                      ^
        \             |             /       <-- Asymptotes: y = ±(3/4)x
         \            |            /
     .    \           |           /    .
      \    \      +---+---+      /    /
       \    \     |   |   |     /    /
  <-----*----\----+---+---*----/----*------> x
     V1(-4,0) \   | (0,0) |   /  V2(4,0)
       /    /     |   |   |     \    \
      /    /      +---+---+      \    \
     '    /           |           \    '
         /            |            \
        /             |             \
