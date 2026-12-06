# Limits of Sequences and Functions

## Question

### Exercise 15. Observation Versus Proof
Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

> **Why this exercise:** teaches how to distinguish intuition and observation from mathematical argument.


## Solution

---

### 1. Chosen Sequence and Function from the Set

To illustrate both behavior at infinity and behavior at a finite removable discontinuity, select two representative examples solved earlier in this set:
1. **Sequence (from Exercise 3):**
   $$a_n = \sqrt{n^2 + 5n} - n \qquad (n \in \mathbb{N}), \qquad \text{analytical limit: } \lim_{n\to\infty} a_n = \frac{5}{2} = 2.5$$
2. **Function (from Exercise 7):**
   $$f(x) = \frac{x^2 - 4x + 3}{x - 3} \qquad (x \neq 3), \qquad \text{analytical limit: } \lim_{x\to 3} f(x) = 2$$

---

### 2. Part I: Numerical Values and Sketch for the Sequence $a_n = \sqrt{n^2 + 5n} - n$

#### Numerical Table for Increasingly Large $n$

Compute $a_n = \sqrt{n^2 + 5n} - n$ across several orders of magnitude of $n$:

| $n$ | Radical $\sqrt{n^2 + 5n}$ | Computed Term $a_n = \sqrt{n^2 + 5n} - n$ | Distance to Analytical Limit ($2.5 - a_n$) |
| :--- | :--- | :--- | :--- |
| $1$ | $\sqrt{6} \approx 2.44949$ | $\approx 1.44949$ | $\approx 1.05051$ |
| $10$ | $\sqrt{150} \approx 12.24745$ | $\approx 2.24745$ | $\approx 0.25255$ |
| $100$ | $\sqrt{10500} \approx 102.46951$ | $\approx 2.46951$ | $\approx 0.03049$ |
| $1000$ | $\sqrt{1005000} \approx 1002.49688$ | $\approx 2.49688$ | $\approx 0.00312$ |
| $10000$ | $\sqrt{100050000} \approx 10002.49969$ | $\approx 2.49969$ | $\approx 0.00031$ |

- **Observed Trend:** The terms increase steadily from below toward $2.5$, closing the gap by roughly a factor of $10$ each time $n$ increases by a factor of $10$.

#### Sketch of the Sequence $a_n$

```text
    a_n
     ^
 2.5 + - - - - - - - - - - - - - - - - - - - - - - -  y = 5/2 (horizontal asymptote)
     |                 * (100, 2.47)     * (1000, 2.50)
     |       * (10, 2.25)
 1.5 + * (1, 1.45)
     |
   0 +-------+---------+-----------------+---------> n (log-like scale)
     0       10       100              1000
