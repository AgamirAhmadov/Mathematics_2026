# Vectors

## Question

### Exercise 11. Orthogonal Vector Decomposition
Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$, verify that $u = u_{\parallel} + u_{\perp}$ and $u_{\perp} \cdot v = 0$, and explain why these two conditions are independent.


## Solution

---

### 1. Compute the Parallel Component $u_{\parallel}$

The component of $\vec{u} = (3, 4)$ parallel to $\vec{v} = (1, 2)$ is given by the orthogonal projection of $\vec{u}$ onto $\vec{v}$:

$$
\vec{u}_{\parallel} = \mathrm{proj}_{\vec{v}} \vec{u} = \frac{\vec{u} \cdot \vec{v}}{\vec{v} \cdot \vec{v}}\vec{v}
$$

1. **Compute the dot products $\vec{u} \cdot \vec{v}$ and $\vec{v} \cdot \vec{v}$:**
   $$
   \vec{u} \cdot \vec{v} = (3)(1) + (4)(2) = 3 + 8 = 11
   $$
   $$
   \vec{v} \cdot \vec{v} = 1^2 + 2^2 = 1 + 4 = 5
   $$

2. **Evaluate $\vec{u}_{\parallel}$:**
   $$
   \vec{u}_{\parallel} = \frac{11}{5}(1, 2) = \left(\frac{11}{5}, \; \frac{22}{5}\right)
   $$

---

### 2. Compute the Perpendicular Component $u_{\perp}$

Subtract the parallel component $\vec{u}_{\parallel}$ from the original vector $\vec{u}$ to isolate the orthogonal component $\vec{u}_{\perp}$:

$$
\vec{u}_{\perp} = \vec{u} - \vec{u}_{\parallel} = (3, 4) - \left(\frac{11}{5}, \; \frac{22}{5}\right) = \left(\frac{15}{5} - \frac{11}{5}, \; \frac{20}{5} - \frac{22}{5}\right) = \left(\frac{4}{5}, \; -\frac{2}{5}\right)
$$

- **Decomposition Result:**
  - **Parallel component:** $\vec{u}_{\parallel} = \left(\frac{11}{5}, \frac{22}{5}\right)$
  - **Perpendicular component:** $\vec{u}_{\perp} = \left(\frac{4}{5}, -\frac{2}{5}\right)$

---

### 3. Verify Both Conditions

1. **Reconstruction Condition ($u = u_{\parallel} + u_{\perp}$):**
   $$
   \vec{u}_{\parallel} + \vec{u}_{\perp} = \left(\frac{11}{5}, \; \frac{22}{5}\right) + \left(\frac{4}{5}, \; -\frac{2}{5}\right) = \left(\frac{15}{5}, \; \frac{20}{5}\right) = (3, 4) = \vec{u} \quad (\text{Verified})
   $$

2. **Orthogonality Condition ($u_{\perp} \cdot v = 0$):**
   $$
   \vec{u}_{\perp} \cdot \vec{v} = \left(\frac{4}{5}, \; -\frac{2}{5}\right) \cdot (1, 2) = \left(\frac{4}{5}\right)(1) + \left(-\frac{2}{5}\right)(2) = \frac{4}{5} - \frac{4}{5} = 0 \quad (\text{Verified})
   $$

---

### 4. Explanation of Why the Two Conditions Are Independent

- **Explanation & Reasoning:**
  The two checks verify distinct geometric properties that do not imply one another:
  1. **Reconstruction ($u = u_{\parallel} + u_{\perp}$) tests completeness (conservation of the vector):** Infinitely many pairs of vectors sum to $\vec{u}$ (for example, $(1, 2) + (2, 2) = (3, 4)$), yet almost none of those pairs split $\vec{u}$ along orthogonal directions. Thus, summing back to $\vec{u}$ proves that no part of $\vec{u}$ was lost or altered, without guaranteeing perpendicularity.
  2. **Orthogonality ($u_{\perp} \cdot v = 0$) tests direction only:** Infinitely many vectors are perpendicular to $\vec{v} = (1, 2)$ (any scalar multiple of $(2, -1)$ satisfies the dot-product test), even if they are not derived from $\vec{u}$ at all. Thus, zero dot product proves right-angle orientation relative to $\vec{v}$, without guaranteeing that $\vec{u}_{\parallel}$ and $\vec{u}_{\perp}$ recombine to form $\vec{u}$.

  Together, both conditions confirm that $\vec{u}$ has been decomposed uniquely into a piece along $\vec{v}$ and a piece perpendicular to $\vec{v}$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
