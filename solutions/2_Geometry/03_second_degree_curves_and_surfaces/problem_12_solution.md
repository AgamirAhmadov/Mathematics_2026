# Second-Degree Curves and Surfaces

## Question

### Exercise 12. Recognizing a Surface from Cross-Sections
A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

> **Why this exercise:** reverses the usual reasoning: from geometry to an equation.


## Solution

---

### 1. Proposed Equation

A simple equation satisfying all three geometric conditions is the circular paraboloid:

$$
z = x^2 + y^2
$$

*(Any positive scaling $z = k(x^2 + y^2)$ with $k > 0$ also works; $k = 1$ gives the simplest canonical form.)*

---

### 2. Verification Against Each Given Property

1. **Cross-section $z = 0$ is a single point:**
   Substitute $z = 0$ into $z = x^2 + y^2$:
   $$
   x^2 + y^2 = 0
   $$
   Since $x^2 \ge 0$ and $y^2 \ge 0$ for all real $x$ and $y$, their sum equals $0$ if and only if $x = 0$ and $y = 0$. Thus, the slice at $z = 0$ is the single point $(0, 0, 0)$.

2. **For $z > 0$, horizontal cross-sections $z = c$ are circles with increasing radius:**
   Fix a constant height $z = c$ with $c > 0$:
   $$
   x^2 + y^2 = c
   $$
   In the horizontal plane $z = c$, this is a circle centered on the $Oz$ axis at $(0, 0, c)$ with radius:
   $$
   R(c) = \sqrt{c}
   $$
   Because $\sqrt{c}$ is strictly increasing for $c > 0$, the radius grows continuously as $z$ increases (and for $c < 0$, no real points satisfy $x^2 + y^2 = c < 0$).

3. **Vertical cross-sections through the $Oz$ axis are parabolas:**
   Any vertical plane containing the $Oz$ axis passes through the origin and can be written as $y = mx$ (including $x = 0$ as the limiting vertical plane). Substituting $y = mx$ into $z = x^2 + y^2$ gives:
   $$
   z = x^2 + (mx)^2 = (1 + m^2)x^2
   $$
   Because $1 + m^2 > 0$ for every real slope $m$, each vertical slice through the $Oz$ axis is an upward-opening parabola with vertex at $(0, 0, 0)$. In particular, $y = 0$ yields $z = x^2$ and $x = 0$ yields $z = y^2$.

---

### 3. Explanation & Reasoning

- **Explanation & Reasoning:**
  To make horizontal slices $z = c$ circular and symmetric around the $z$-axis, $x$ and $y$ must enter symmetrically through the radial combination $x^2 + y^2$. To make vertical slices through the $Oz$ axis parabolic rather than linear (as in a cone $z = \sqrt{x^2 + y^2}$, whose vertical slices are straight lines $|x|$ or $|y|$), the equation must relate $z$ linearly to the squared radial distance $x^2 + y^2$ rather than to its square root. Setting $z = x^2 + y^2$ achieves both requirements directly, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
