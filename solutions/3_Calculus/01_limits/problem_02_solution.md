# Limits of Sequences and Functions

## Question

### Exercise 2. Different Growth Rates
Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

> **Why this exercise:** teaches how to compare growth rates and recognize qualitatively different cases.


## Solution

---

### 1. First Limit: $\lim_{n\to\infty} \dfrac{3n+1}{n^2+4}$ (Denominator Grows Faster)

Identify the highest power of $n$ across the rational expression, which is $n^2$ in the denominator. Divide both the numerator and the denominator by $n^2$ (for $n \ge 1$):

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4} = \lim_{n\to\infty}\frac{\dfrac{3n}{n^2} + \dfrac{1}{n^2}}{\dfrac{n^2}{n^2} + \dfrac{4}{n^2}} = \lim_{n\to\infty}\frac{\dfrac{3}{n} + \dfrac{1}{n^2}}{1 + \dfrac{4}{n^2}}
$$

Apply the null-sequence limits $\lim_{n\to\infty} \dfrac{1}{n} = 0$ and $\lim_{n\to\infty} \dfrac{1}{n^2} = 0$ along with the quotient limit law (since the denominator approaches $1 \neq 0$):

$$
= \frac{3(0) + 0}{1 + 4(0)} = \frac{0}{1} = 0
$$

- **Result:**
  $$
  \lim_{n\to\infty}\frac{3n+1}{n^2+4} = 0
  $$

---

### 2. Second Limit: $\lim_{n\to\infty} \dfrac{2n^3-n}{5n^2+1}$ (Numerator Grows Faster)

Factor out the highest power of $n$ from the numerator ($n^3$) and from the denominator ($n^2$) separately to isolate the dominant ratio:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = \lim_{n\to\infty}\frac{n^3\left(2 - \dfrac{1}{n^2}\right)}{n^2\left(5 + \dfrac{1}{n^2}\right)} = \lim_{n\to\infty}\left[ n \cdot \frac{2 - \dfrac{1}{n^2}}{5 + \dfrac{1}{n^2}} \right]
$$

Analyze each factor as $n \to \infty$:
- The rational factor converges to a positive finite constant:
  $$
  \lim_{n\to\infty}\frac{2 - \dfrac{1}{n^2}}{5 + \dfrac{1}{n^2}} = \frac{2 - 0}{5 + 0} = \frac{2}{5} > 0
  $$
- The leading power factor grows without bound:
  $$
  \lim_{n\to\infty} n = +\infty
  $$

Multiplying an unboundedly growing positive sequence ($n \to +\infty$) by a sequence approaching a positive constant ($\frac{2}{5}$) produces unbounded positive growth:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty
$$

- **Result:**
  $$
  \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty
  $$

---

### 3. Comparison of the Two Cases and General Degree Rule

| Case | Numerator Degree $p$ | Denominator Degree $q$ | Asymptotic Behavior | Limit as $n \to \infty$ |
| :--- | :--- | :--- | :--- | :--- |
| **$\dfrac{3n+1}{n^2+4}$** | $p = 1$ | $q = 2$ ($p < q$) | $\dfrac{3n}{n^2} = \dfrac{3}{n} \to 0$ | **$0$** |
| **$\dfrac{2n^3-n}{5n^2+1}$** | $p = 3$ | $q = 2$ ($p > q$) | $\dfrac{2n^3}{5n^2} = \dfrac{2}{5}n \to +\infty$ | **$+\infty$** |

#### General Observation for Rational Functions $\dfrac{P(n)}{Q(n)}$

Let $P(n) = a_p n^p + \dots + a_0$ ($a_p \neq 0$) be a polynomial of degree $p$ and $Q(n) = b_q n^q + \dots + b_0$ ($b_q \neq 0$) be a polynomial of degree $q$. For large $n$, the quotient behaves asymptotically like the ratio of its leading terms $\dfrac{a_p}{b_q} n^{p-q}$:

1. **Denominator dominates ($p < q$):** The exponent $p - q < 0$ leaves a positive power of $n$ in the denominator, driving the fraction to **$0$** regardless of the leading coefficients.
2. **Balanced degrees ($p = q$):** The powers $n^p$ and $n^q$ cancel completely, so the sequence converges to the finite nonzero ratio of leading coefficients **$\dfrac{a_p}{b_q}$**.
3. **Numerator dominates ($p > q$):** The exponent $p - q > 0$ leaves a positive power of $n$ in the numerator, so the sequence diverges to **$+\infty$** (if $\dfrac{a_p}{b_q} > 0$) or **$-\infty$** (if $\dfrac{a_p}{b_q} < 0$).

- **Explanation & Reasoning:**
  In polynomial expressions as $n \to \infty$, higher powers of $n$ overwhelm lower powers at an accelerating rate. Comparing the degrees $p$ and $q$ immediately determines whether the denominator's growth crushes the ratio to zero ($p < q$), matches the numerator to stabilize at a finite constant ($p = q$), or fails to contain the numerator's unbounded expansion ($p > q$), formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
