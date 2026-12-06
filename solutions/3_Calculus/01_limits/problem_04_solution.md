# Limits of Sequences and Functions

## Question

### Exercise 4. Powers and Oscillation
Analyze

$$\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.$$

For each sequence, describe the type of behavior and justify your answer.

> **Why this exercise:** organizes the basic types of sequence behavior and shows that oscillation does not always rule out convergence.


## Solution

---

### 1. Sequence 1: $a_n = \left(\dfrac{2}{3}\right)^n$ (Exponential Decay to Zero)

Let $r = \dfrac{2}{3}$. Because $0 < r < 1$, repeated multiplication by a positive fraction strictly less than $1$ shrinks every term relative to the previous one:

$$\left(\frac{2}{3}\right)^{n+1} = \frac{2}{3}\left(\frac{2}{3}\right)^n < \left(\frac{2}{3}\right)^n$$

Since $0 < \frac{2}{3} < 1$, the geometric sequence is strictly decreasing, bounded below by $0$, and approaches $0$ as $n$ increases:

$$\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0$$

- **Behavior Type:** **Convergent to $0$** (monotonically decreasing null sequence).

---

### 2. Sequence 2: $b_n = \left(\dfrac{3}{2}\right)^n$ (Unbounded Exponential Growth)

Let $r = \dfrac{3}{2} = 1 + \dfrac{1}{2}$. Because $r > 1$, each step multiplies by a number strictly greater than $1$, enlarging the sequence without bound:

$$\left(\frac{3}{2}\right)^{n+1} = \frac{3}{2}\left(\frac{3}{2}\right)^n > \left(\frac{3}{2}\right)^n$$

By Bernoulli's inequality, for $n \ge 1$:

$$\left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2} \xrightarrow{n\to\infty} +\infty$$

- **Behavior Type:** **Divergent to $+\infty$** (strictly increasing, unbounded sequence; limit does not exist in $\mathbb{R}$).

---

### 3. Sequence 3: $c_n = (-1)^n$ (Bounded Persistent Oscillation)

The terms alternate between $-1$ and $+1$ for every index $n$:

$$c_1 = -1, \quad c_2 = 1, \quad c_3 = -1, \quad c_4 = 1, \quad \dots$$

Even though the sequence stays bounded between $-1$ and $+1$ ($\lvert c_n \rvert = 1$ for all $n$), the distance between consecutive terms is always $\lvert c_{n+1} - c_n \rvert = 2$. Because the values never settle near a single number (the even subsequence converges to $1$ while the odd subsequence converges to $-1$), $\lim_{n\to\infty} (-1)^n$ does not exist.

- **Behavior Type:** **Divergent by bounded oscillation** (neither converges to a finite limit nor diverges to $\pm\infty$).

---

### 4. Sequence 4: $d_n = \dfrac{(-1)^n}{n}$ (Damped / Convergent Oscillation to Zero)

Here the alternating sign $(-1)^n$ still flips between negative (for odd $n$) and positive (for even $n$):

$$d_1 = -1, \quad d_2 = \frac{1}{2}, \quad d_3 = -\frac{1}{3}, \quad d_4 = \frac{1}{4}, \quad \dots$$

However, the magnitude of every term shrinks to $0$ as $n \to \infty$:

$$\lvert d_n \rvert = \left\lvert\frac{(-1)^n}{n}\right\rvert = \frac{1}{n} \xrightarrow{n\to\infty} 0$$

By the squeeze theorem (since $-\dfrac{1}{n} \le \dfrac{(-1)^n}{n} \le \dfrac{1}{n}$ and $\pm\dfrac{1}{n} \to 0$):

$$\lim_{n\to\infty}\frac{(-1)^n}{n} = 0$$

- **Behavior Type:** **Convergent to $0$** (alternating / damped oscillatory sequence whose amplitude decays to zero).

---

### 5. Summary Comparison and Explanation & Reasoning

| Sequence | Formula | Bounded? | Monotonic? | Limit as $n \to \infty$ | Behavior Classification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $a_n$ | $\left(\frac{2}{3}\right)^n$ | Yes ($0 < a_n \le \frac{2}{3}$) | Strictly decreasing | $0$ | Convergent ($0$) |
| $b_n$ | $\left(\frac{3}{2}\right)^n$ | No (unbounded above) | Strictly increasing | $+\infty$ (diverges) | Divergent to $+\infty$ |
| $c_n$ | $(-1)^n$ | Yes ($-1 \le c_n \le 1$) | No (alternates) | Does not exist | Divergent (bounded oscillation) |
| $d_n$ | $\frac{(-1)^n}{n}$ | Yes ($-1 \le d_n \le \frac{1}{2}$) | No (alternates, amplitude decreases) | $0$ | Convergent ($0$, damped oscillation) |

- **Explanation & Reasoning:**
  Comparing $c_n = (-1)^n$ and $d_n = \dfrac{(-1)^n}{n}$ shows that sign oscillation
