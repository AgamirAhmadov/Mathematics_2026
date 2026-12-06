# Second-Degree Curves and Surfaces

## Question

### Exercise 11. Two Similar Surfaces
Compare

$$x^2+y^2-z^2=1$$

and

$$x^2+y^2-z^2=-1.$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

> **Why this exercise:** teaches how to recognize the shape of a surface from cross-sections instead of from a memorized catalog of names.


## Solution

---

### 1. Horizontal Cross-Section Analysis ($z = c$)

For any horizontal plane $z = c$, substitute $z = c$ into each equation to rewrite the slice in the form $x^2 + y^2 = R^2$:

1. **Surface 1 ($x^2 + y^2 - z^2 = 1$ — Hyperboloid of One Sheet):**
   $$x^2 + y^2 = 1 + c^2$$
   Because $1 + c^2 \ge 1 > 0$ for **all** real numbers $c \in \mathbb{R}$, every horizontal plane intersects the surface in a **circle** of radius:
   $$R_1(c) = \sqrt{1 + c^2}$$

2. **Surface 2 ($x^2 + y^2 - z^2 = -1$ — Hyperboloid of Two Sheets):**
   $$x^2 + y^2 = c^2 - 1$$
   A real circle exists only when $c^2 - 1 \ge 0$ (meaning $\lvert c \rvert \ge 1$):
   - When $\lvert c \rvert > 1$, the slice is a **circle** of radius $R_2(c) = \sqrt{c^2 - 1}$.
   - When $\lvert c \rvert = 1$ ($c = \pm 1$), $x^2 + y^2 = 0$, giving a **single point** ($R_2 = 0$).
   - When $\lvert c \rvert < 1$, $c^2 - 1 < 0$, so the cross-section is **empty ($\varnothing$)**.

#### Comparison Table for Selected Heights $z = c$

| Height $z = c$ | Surface 1: $x^2 + y^2 = 1 + c^2$ | Radius $R_1(c)$ | Surface 2: $x^2 + y^2 = c^2 - 1$ | Radius $R_2(c)$ |
| :--- | :--- | :--- | :--- | :--- |
| $c = 0$ | Exists (smallest waist circle) | $R_1(0) = \sqrt{1} = 1$ | **Does not exist** ($\varnothing$, $x^2 + y^2 = -1$) | None |
| $c = \pm\frac{1}{2}$ | Exists (circle) | $R_1(\pm\frac{1}{2}) = \sqrt{\frac{5}{4}} = \frac{\sqrt{5}}{2}$ | **Does not exist** ($\varnothing$, $x^2 + y^2 = -\frac{3}{4}$) | None |
| $c = \pm 1$ | Exists (circle) | $R_1(\pm 1) = \sqrt{2}$ | Exists (**single vertex point**) | $R_2(\pm 1) = 0$ |
| $c = \pm 2$ | Exists (circle) | $R_1(\pm 2) = \sqrt{5}$ | Exists (circle) | $R_2(\pm 2) = \sqrt{3}$ |
| $c = \pm 3$ | Exists (circle) | $R_1(\pm 3) = \sqrt{10}$ | Exists (circle) | $R_2(\pm 3) = \sqrt{8} = 2\sqrt{2}$ |

---

### 2. Qualitative Difference Between the Two Surfaces

1. **Connectedness & Gap Around $z = 0$:**
   - **Surface 1 ($x^2 + y^2 - z^2 = 1$)** is a **single connected surface** (one sheet). Horizontal circular slices exist at *every* height $c \in (-\infty, +\infty)$, narrowing to a minimum **neck (waist)** circle of radius $R_1(0) = 1$ in the $xy$-plane ($z = 0$) and flaring smoothly outward in both the $+z$ and $-z$ directions.
   - **Surface 2 ($x^2 + y^2 - z^2 = -1$)** is **disconnected into two separate sheets** separated by an empty gap $-1 < z < 1$. No real points of the surface lie between $z = -1$ and $z = 1$; instead, an upper bowl-like sheet begins at the vertex $(0, 0, 1)$ and opens upward for $z \ge 1$, while a symmetric lower sheet begins at the vertex $(0, 0, -1)$ and opens downward for $z \le -1$.

2. **Vertical Profile & Asymptotic Cone:**
   - Slicing either surface with a vertical plane through the $z$-axis (such as $y = 0$) yields a hyperbola: $x^2 - z^2 = 1$ (opening horizontally along $x$, vertices at $(\pm 1, 0, 0)$) for Surface 1, versus $z^2 - x^2 = 1$ (opening vertically along $z$, vertices at $(0, 0, \pm 1)$) for Surface 2.
   - Far from the origin ($\lvert c \rvert \gg 1$), both radii $R_1(c) = \sqrt{c^2 + 1}$ and $R_2(c) = \sqrt{c^2 - 1}$ approach $\lvert c \rvert$, meaning both surfaces hug the exact same asymptotic double cone $x^2 + y^2 = z^2$ from opposite sides (Surface 1 outside the cone, Surface 2 inside the upper and lower nappes).

---

### 3. Qualitative Sketches

#### Surface 1: $x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet — Connected with Waist at $z = 0$)

```text
                z
                ^
       . - ~ ~ ~|~ ~ ~ - .      <-- Wide circle at z = +c (R = sqrt(1 + c^2))
      (         |         )
       ' - . _ _|_ _ . - '
         \      |      /
          ) - ~ * ~ - (         <-- Narrowest waist circle at z = 0 (R = 1)
         /      |      \
       . - ~ ~ ~|~ ~ ~ - .
      (         |         )     <-- Wide circle at z = -c (R = sqrt(1 + c^2))
       ' - . _ _|_ _ . - '
                |
