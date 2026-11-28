# Vectors

## Question

### Exercise 10. Parallelogram and Triangle Areas
For $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$, first construct the side vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$ from the given points, then use a cross product to find the parallelogram and triangle areas, and explain the factor $1/2$.


## Solution

---

### 1. Construct the Side Vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Using $A = (0, 0, 0)$ as the common initial vertex, subtract the coordinates of $A$ from $B$ and $C$:

$$
\overrightarrow{AB} = B - A = (2 - 0, \; 1 - 0, \; 0 - 0) = (2, 1, 0)
$$

$$
\overrightarrow{AC} = C - A = (1 - 0, \; 3 - 0, \; 2 - 0) = (1, 3, 2)
$$

---

### 2. Compute the Cross Product $\overrightarrow{AB} \times \overrightarrow{AC}$

Evaluate the determinant formed by the standard basis vectors and the components of $\overrightarrow{AB}$ and $\overrightarrow{AC}$:

$$
\overrightarrow{AB} \times \overrightarrow{AC} = \begin{vmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
2 & 1 & 0 \\
1 & 3 & 2
\end{vmatrix}
$$

Expand along the first row:

$$
\overrightarrow{AB} \times \overrightarrow{AC} = \mathbf{i}\big((1)(2) - (0)(3)\big) - \mathbf{j}\big((2)(2) - (0)(1)\big) + \mathbf{k}\big((2)(3) - (1)(1)\big)
$$

$$
\overrightarrow{AB} \times \overrightarrow{AC} = \mathbf{i}(2 - 0) - \mathbf{j}(4 - 0) + \mathbf{k}(6 - 1) = (2, -4, 5)
$$

---

### 3. Find the Parallelogram and Triangle Areas

The magnitude (Euclidean length) of the cross product equals the area of the parallelogram spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$:

$$
\text{Area}_{\text{parallelogram}} = \|\overrightarrow{AB} \times \overrightarrow{AC}\| = \sqrt{2^2 + (-4)^2 + 5^2} = \sqrt{4 + 16 + 25} = \sqrt{45} = 3\sqrt{5}
$$

The area of triangle $\triangle ABC$ is half the area of the parallelogram:

$$
\text{Area}_{\text{triangle}} = \frac{1}{2}\|\overrightarrow{AB} \times \overrightarrow{AC}\| = \frac{1}{2}(3\sqrt{5}) = \frac{3\sqrt{5}}{2}
$$

- **Results:**
  - **Parallelogram Area:** $3\sqrt{5}$
  - **Triangle Area:** $\frac{3\sqrt{5}}{2}$

---

### 4. Explanation of the Factor $1/2$

- **Explanation & Reasoning:**
  In three-dimensional space, the adjacent side vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$ span a parallelogram whose fourth vertex lies at $A + \overrightarrow{AB} + \overrightarrow{AC}$. Drawing the diagonal segment $\overline{BC}$ across this parallelogram splits it into two congruent triangles ($\triangle ABC$ and its reflected counterpart), each having the exact same base and altitude. Consequently, the area of $\triangle ABC$ is precisely half the area of the full parallelogram, accounting for the factor $\frac{1}{2}$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
