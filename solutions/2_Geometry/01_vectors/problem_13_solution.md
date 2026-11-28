# Vectors

## Question

### Exercise 13. Coplanarity of Four Points
For $A=(0,0,0)$, $B=(1,2,0)$, $C=(0,1,1)$, and $D=(2,5,1)$, construct the displacement vectors $\overrightarrow{AB}$, $\overrightarrow{AC}$, and $\overrightarrow{AD}$, compute the normal vector $\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$, test whether $\overrightarrow{AD} \cdot \vec{n} = 0$, and justify why this criterion determines whether the four points are coplanar.


## Solution

---

### 1. Construct the Displacement Vectors $\overrightarrow{AB}$, $\overrightarrow{AC}$, and $\overrightarrow{AD}$

Using $A = (0, 0, 0)$ as the common reference point, subtract the coordinates of $A$ from $B$, $C$, and $D$:

$$
\overrightarrow{AB} = B - A = (1 - 0, \; 2 - 0, \; 0 - 0) = (1, 2, 0)
$$

$$
\overrightarrow{AC} = C - A = (0 - 0, \; 1 - 0, \; 1 - 0) = (0, 1, 1)
$$

$$
\overrightarrow{AD} = D - A = (2 - 0, \; 5 - 0, \; 1 - 0) = (2, 5, 1)
$$

---

### 2. Compute the Normal Vector $\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$

Evaluate the cross product of $\overrightarrow{AB}$ and $\overrightarrow{AC}$ to obtain a vector perpendicular to the plane spanned by $A$, $B$, and $C$:

$$
\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC} = \begin{vmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
1 & 2 & 0 \\
0 & 1 & 1
\end{vmatrix}
$$

Expand along the first row:

$$
\vec{n} = \mathbf{i}\big((2)(1) - (0)(1)\big) - \mathbf{j}\big((1)(1) - (0)(0)\big) + \mathbf{k}\big((1)(1) - (2)(0)\big)
$$

$$
\vec{n} = \mathbf{i}(2 - 0) - \mathbf{j}(1 - 0) + \mathbf{k}(1 - 0) = (2, -1, 1)
$$

- **Normal Vector:**
  $$
  \vec{n} = (2, -1, 1)
  $$

---

### 3. Test Whether $\overrightarrow{AD} \cdot \vec{n} = 0$

Compute the dot product (equivalently, the scalar triple product $\overrightarrow{AD} \cdot (\overrightarrow{AB} \times \overrightarrow{AC})$) between $\overrightarrow{AD} = (2, 5, 1)$ and $\vec{n} = (2, -1, 1)$:

$$
\overrightarrow{AD} \cdot \vec{n} = (2)(2) + (5)(-1) + (1)(1) = 4 - 5 + 1 = 0
$$

- **Result:**
  - Since $\overrightarrow{AD} \cdot \vec{n} = 0$, the vector $\overrightarrow{AD}$ is orthogonal to $\vec{n}$, so $D$ lies in the plane determined by $A$, $B$, and $C$. Therefore, **$A$, $B$, $C$, and $D$ are coplanar**.

---

### 4. Justification of the Coplanarity Criterion

- **Explanation & Reasoning:**
  The non-collinear points $A$, $B$, and $C$ (since $\overrightarrow{AB} = (1, 2, 0)$ and $\overrightarrow{AC} = (0, 1, 1)$ are not scalar multiples of each other) define a unique plane $\Pi$ through $A$. By definition of the cross product, $\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$ is perpendicular to both $\overrightarrow{AB}$ and $\overrightarrow{AC}$, and hence perpendicular to every direction lying inside $\Pi$.

  A fourth point $D$ lies on the plane $\Pi$ if and only if the displacement vector $\overrightarrow{AD}$ lies within $\Pi$ (or is zero). Because a vector lies in $\Pi$ precisely when it is perpendicular to the plane's normal vector $\vec{n}$, the condition $\overrightarrow{AD} \cdot \vec{n} = 0$ is both necessary and sufficient for coplanarity. Geometrically, the scalar triple product $\lvert \overrightarrow{AD} \cdot (\overrightarrow{AB} \times \overrightarrow{AC}) \rvert$ equals the volume of the parallelepiped spanned by $\overrightarrow{AB}$, $\overrightarrow{AC}$, and $\overrightarrow{AD}$; a zero value means the three vectors are linearly dependent and flatten into a single plane with zero volume, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
