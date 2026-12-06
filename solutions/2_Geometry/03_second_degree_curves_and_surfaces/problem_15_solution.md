# Second-Degree Curves and Surfaces

## Question

### Exercise 15. Recognition and Sketch Without a Given Name
Consider the two equations:

$$4x^2+9y^2-8x+36y+4=0,$$

$$4x^2+y^2=z^2.$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

> **Why this exercise:** tests transfer of the two main mechanisms of the set—moving to canonical form and recognizing an object through cross-sections—without allowing the easiest example to be chosen.


## Solution

---

### Part I: First Equation — $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

#### 1. Reduction to Canonical Form by Completing the Square

Group the $x$-terms and $y$-terms together, and move the constant $+4$ to the right-hand side:

$$(4x^2 - 8x) + (9y^2 + 36y) = -4$$

Factor out the leading coefficients ($4$ from the $x$-group and $9$ from the $y$-group):

$$4(x^2 - 2x) + 9(y^2 + 4y) = -4$$

Complete the square inside each set of parentheses:
- For $x^2 - 2x$: $\left(\frac{-2}{2}\right)^2 = (-1)^2 = 1$. Adding $1$ inside adds $4 \cdot 1 = 4$ to the left-hand side.
- For $y^2 + 4y$: $\left(\frac{4}{2}\right)^2 = 2^2 = 4$. Adding $4$ inside adds $9 \cdot 4 = 36$ to the left-hand side.

Balance the right-hand side by adding $4$ and $36$:

$$4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) = -4 + 4 + 36$$

$$4(x - 1)^2 + 9(y + 2)^2 = 36$$

Divide both sides by $36$ to normalize the right-hand side to $1$:

$$\frac{4(x - 1)^2}{36} + \frac{9(y + 2)^2}{36} = 1 \implies \frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1$$

- **Canonical Form:**
  $$\frac{(x - 1)^2}{3^2} + \frac{(y + 2)^2}{2^2} = 1$$

#### 2. Curve Recognition and Most Important Features

- **Curve Type:** **Shifted Ellipse** (both squared terms have positive coefficients with unequal denominators $9 \neq 4$, and the right-hand side is $1$).
- **Center:** $C = (1, -2)$.
- **Semiaxis Lengths & Orientation:**
  - Horizontal semiaxis (major axis parallel to $x$-axis): $a = \sqrt{9} = 3$.
  - Vertical semiaxis (minor axis parallel to $y$-axis): $b = \sqrt{4} = 2$.
- **Vertices and Co-Vertices:**
  - Major vertices: $(1 \pm 3, -2) \implies (-2, -2)$ and $(4, -2)$.
  - Co-vertices: $(1, -2 \pm 2) \implies (1, -4)$ and $(1, 0)$ (tangent to the $x$-axis at $(1, 0)$).
- **Focal Distance and Foci:**
  $$c = \sqrt{a^2 - b^2} = \sqrt{9 - 4} = \sqrt{5} \implies F_{1,2} = \left(1 \pm \sqrt{5}, \; -2\right)$$

#### 3. Sketch of the Shifted Ellipse

```text
                  y
                  ^
                  |     (1,0)
  ----------------+-------*-----------------> x
                  |   .-~~~~~-.
                  |  /    |    \
         (-2,-2)  *--*----C-----*--* (4,-2)   C = (1,-2), F1,2 = (1 ± sqrt(5), -2)
                  |  \    |    /
                  |   '-_____-'
                  |     (1,-4)
