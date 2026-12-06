# Second-Degree Curves and Surfaces

## Question

### Exercise 9. Ellipsoid and Its Cross-Sections
Consider

$$\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $\vert{}c\vert{}<4$.

> **Why this exercise:** teaches how to understand a 3D surface through a family of simpler 2D cross-sections.


## Solution

---

### 1. Semiaxis Lengths of the Ellipsoid

Compare the given equation with the canonical equation of an ellipsoid centered at the origin $(0, 0, 0)$:

$$\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_0^2} = 1$$

Match the denominators under $x^2$, $y^2$, and $z^2$:
- $a^2 = 9 \implies a = \sqrt{9} = 3$ (semiaxis length along the $x$-axis)
- $b^2 = 4 \implies b = \sqrt{4} = 2$ (semiaxis length along the $y$-axis)
- $c_0^2 = 16 \implies c_0 = \sqrt{16} = 4$ (semiaxis length along the $z$-axis)

- **Results:**
  - **Semiaxis along $x$:** $a = 3$
  - **Semiaxis along $y$:** $b = 2$
  - **Semiaxis along $z$:** $c_0 = 4$

---

### 2. Description of the Cross-Section $z = 0$

Substitute $z = 0$ into the ellipsoid equation to find its intersection with the horizontal $xy$-plane:

$$\frac{x^2}{9} + \frac{y^2}{4} + \frac{0^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1$$

- **Geometric Description:**
  The cross-section $z = 0$ is an **ellipse** in the $xy$-plane centered at $(0, 0)$ with horizontal semiaxis $a = 3$ (vertices at $(\pm 3, 0, 0)$) and vertical semiaxis $b = 2$ (co-vertices at $(0, \pm 2, 0)$). Because $z = 0$ removes zero weight from the right-hand side, this equatorial slice is the largest horizontal cross-section of the ellipsoid.

---

### 3. Behavior of the Cross-Sections $z = c$ for $\lvert c \rvert < 4$

Substitute a general horizontal plane $z = c$ (with $\lvert c \rvert < 4$) into the ellipsoid equation and isolate the $x$- and $y$-terms on the left-hand side:

$$\frac{x^2}{9} + \frac{y^2}{4} + \frac{c^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}$$

Because $\lvert c \rvert < 4$, we have $c^2 < 16$, so the right-hand side $k(c) = 1 - \dfrac{c^2}{16}$ is strictly positive ($0 < 1 - \dfrac{c^2}{16} \le 1$). Divide both sides by $1 - \dfrac{c^2}{16}$ to write the slice in canonical ellipse form:

$$\frac{x^2}{9\left(1 - \dfrac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \dfrac{c^2}{16}\right)} = 1$$

From the denominators, the semiaxes of the horizontal slice at height $z = c$ are:

$$a(c) = 3\sqrt{1 - \frac{c^2}{16}}, \qquad b(c) = 2\sqrt{1 - \frac{c^2}{16}}$$

#### How the Cross-Sections Change as $\lvert c \rvert$ Increases from $0$ toward $4$

| Height $z = c$ | Right-Hand Side $1 - \dfrac{c^2}{16}$ | $x$-Semiaxis $a(c)$ | $y$-Semiaxis $b(c)$ | Cross-Section Geometry |
| :--- | :--- | :--- | :--- | :--- |
| $c = 0$ | $1$ | $3$ | $2$ | Largest (equatorial) ellipse |
| $0 < \lvert c \rvert < 4$ | $1 - \dfrac{c^2}{16} \in (0, 1)$ | $3\sqrt{1 - \dfrac{c^2}{16}}$ | $2\sqrt{1 - \dfrac{c^2}{16}}$ | Similar scaled-down ellipses (ratio $a(c)/b(c) = 3/2$) |
| $\lvert c \rvert \to 4^-$ | $\to 0^+$ | $\to 0^+$
