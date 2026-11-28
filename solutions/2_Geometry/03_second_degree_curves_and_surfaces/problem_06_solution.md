# Second-Degree Curves and Surfaces

## Question

### Exercise 6. Shifted Ellipse
Reduce

$$4x^2+9y^2-16x+18y-11=0$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

> **Why this exercise:** reinforces completing the square and recognizing a shift of the coordinate system.


## Solution

---

### 1. Reduce to Canonical Form by Completing the Square

Start with the general second-degree equation:

$$4x^2 + 9y^2 - 16x + 18y - 11 = 0$$

Group the $x$-terms and $y$-terms together, and move the constant term to the right-hand side:

$$(4x^2 - 16x) + (9y^2 + 18y) = 11$$

Factor out the leading coefficients ($4$ from the $x$-group and $9$ from the $y$-group) before completing each square:

$$4(x^2 - 4x) + 9(y^2 + 2y) = 11$$

Complete the square inside each set of parentheses:
- For $x^2 - 4x$: $\left(\frac{-4}{2}\right)^2 = (-2)^2 = 4$. Adding $4$ inside the parentheses adds $4 \cdot 4 = 16$ to the left-hand side.
- For $y^2 + 2y$: $\left(\frac{2}{2}\right)^2 = 1^2 = 1$. Adding $1$ inside the parentheses adds $9 \cdot 1 = 9$ to the left-hand side.

Add $16$ and $9$ to the right-hand side to keep the equation balanced:

$$4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9$$

Rewrite each quadratic expression as a squared binomial and simplify the right-hand side:

$$4(x - 2)^2 + 9(y + 1)^2 = 36$$

Divide both sides by $36$ so that the right-hand side equals $1$:

$$\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = 1 \implies \frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$$

- **Canonical Form:**
  $$\frac{(x - 2)^2}{3^2} + \frac{(y + 1)^2}{2^2} = 1$$

---
