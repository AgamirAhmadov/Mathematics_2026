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

### 2. Center and Semiaxis Lengths

Compare the canonical equation $\dfrac{(x - 2)^2}{3^2} + \dfrac{(y + 1)^2}{2^2} = 1$ with the standard shifted ellipse equation $\dfrac{(x - x_0)^2}{a^2} + \dfrac{(y - y_0)^2}{b^2} = 1$:

- **Center of the Ellipse:**
  $$C = (x_0, y_0) = (2, -1)$$
  *(Read directly from $x - x_0 = x - 2 \implies x_0 = 2$ and $y - y_0 = y - (-1) \implies y_0 = -1$.)*

- **Semiaxis Lengths:**
  - **Horizontal semi-major axis** (parallel to the $x$-axis): $a = \sqrt{9} = 3$
  - **Vertical semi-minor axis** (parallel to the $y$-axis): $b = \sqrt{4} = 2$

---

### 3. Substitution Check at the Center $(2, -1)$

Substitute $x = 2$ and $y = -1$ directly into the original left-hand side $F(x, y) = 4x^2 + 9y^2 - 16x + 18y - 11$:

$$
\begin{aligned}
F(2, -1) &= 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 \\
         &= 4(4) + 9(1) - 32 - 18 - 11 \\
         &= 16 + 9 - 32 - 18 - 11 \\
         &= 25 - 61 \\
         &= -36
\end{aligned}
$$

- **Result of Substitution:**
  Substituting the center $(2, -1)$ into the original left-hand side gives **$-36$** (not $0$, confirming that the center does not lie on the ellipse itself).

---

### 4. Explanation & Reasoning (Why $-36$ Is Consistent with the Canonical Equation)

- **Explanation & Reasoning:**
  Completing the square rewrites the original left-hand side algebraically as an exact identity valid for all $(x, y) \in \mathbb{R}^2$:
  $$4x^2 + 9y^2 - 16x + 18y - 11 \equiv 4(x - 2)^2 + 9(y + 1)^2 - 36$$
  At the center $(x, y) = (2, -1)$, both squared translation terms $(x - 2)^2$ and $(y + 1)^2$ vanish simultaneously, leaving the global minimum value $-36$ of the left-hand side. Dividing the identity by $36$ connects the two forms directly:
  $$\frac{4x^2 + 9y^2 - 16x + 18y - 11}{36} = \frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} - 1$$
  Evaluating at $(2, -1)$ yields $\frac{-36}{36} = -1$, which matches $0 + 0 - 1 = -1$ in the canonical form—confirming that the center sits at the origin $(0, 0)$ of the shifted coordinate system $(u, v) = (x - 2, y + 1)$ and that the positive right-hand side $+36$ (normalized to $+1$) represents the exact amount needed to lift $-36$ up to $0$ on the boundary of the ellipse, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
