# Limits of Sequences and Functions

## Question

### Exercise 14. A $0/0$ Limit with Trigonometry
Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

> **Why this exercise:** requires combining two known tools in one argument.


## Solution

---

### 1. Identify the Indeterminate Form

Direct substitution of $x = 0$ gives:

$$
\frac{1 - \cos 0}{0^2} = \frac{1 - 1}{0} = \frac{0}{0}
$$

Because $1 - \cos x$ vanishes at $x = 0$ to second order ($x^2$), we transform $1 - \cos x$ into a squared sine expression so we can apply the fundamental limit $\lim_{u\to 0} \dfrac{\sin u}{u} = 1$.

---

### 2. Method 1: Using the Half-Angle Trigonometric Identity

Recall the double-angle identity for cosine:

$$
\cos(2\theta) = 1 - 2\sin^2\theta \implies 1 - \cos(2\theta) = 2\sin^2\theta
$$

Setting $\theta = \dfrac{x}{2}$ gives the half-angle identity:

$$
1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)
$$

Substitute this identity into the limit:

$$
\lim_{x\to 0}\frac{1 - \cos x}{x^2} = \lim_{x\to 0}\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}
$$

Rewrite $x^2$ in the denominator as $4\left(\frac{x}{2}\right)^2$ so that each factor of $\sin\left(\frac{x}{2}\right)$ is paired with a matching factor of $\frac{x}{2}$:

$$
= \lim_{x\to 0}\frac{2\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2} = \frac{2}{4}\lim_{x\to 0}\left[\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right]^2 = \frac{1}{2}\lim_{x\to 0}\left[\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right]^2
$$

Introduce the substitution $u = \dfrac{x}{2}$ (so $x \to 0 \iff u \to 0$) and apply the fundamental trigonometric limit $\lim_{u\to 0} \dfrac{\sin u}{u} = 1$:

$$
= \frac{1}{2}\left(\lim_{u\to 0}\frac{\sin u}{u}\right)^2 = \frac{1}{2}(1)^2 = \frac{1}{2}
$$

---

### 3. Method 2 (Alternative): Conjugation and the Pythagorean Identity

Multiply numerator and denominator by $1 + \cos x$ (which approaches $1 + 1 = 2 \neq 0$ as $x \to 0$) and apply $1 - \cos^2 x = \sin^2 x$:

$$
\lim_{x\to 0}\frac{1 - \cos x}{x^2} = \lim_{x\to 0}\frac{(1 - \cos x)(1 + \cos x)}{x^2(1 + \cos x)} = \lim_{x\to 0}\frac{1 - \cos^2 x}{x^2(1 + \cos x)} = \lim_{x\to 0}\frac{\sin^2 x}{x^2(1 + \cos x)}
$$

Separate the factors and evaluate each limit using $\lim_{x\to 0} \dfrac{\sin x}{x} = 1$ and $\lim_{x\to 0} \cos x = 1$:

$$
= \left(\lim_{x\to 0}\frac{\sin x}{x}\right)^2 \cdot \lim_{x\to 0}\frac{1}{1 + \cos x} = (1)^2 \cdot \frac{1}{1 + 1} = \frac{1}{2}
$$

- **Result:**
  $$
  \lim_{x\to 0}\frac{1-\cos x}{x^2} = \frac{1}{2}
  $$

---

### 4. Explanation & Reasoning

- **Explanation & Reasoning:**
  The fundamental limit $\lim_{u\to 0} \dfrac{\sin u}{u} = 1$ applies directly to $\sin u$ rather than $1 - \cos x$. Using either the half-angle identity $1 - \cos x = 2\sin^2(x/2)$ or the conjugate/Pythagorean identity $(1 - \cos x)(1 + \cos x) = \sin^2 x$ converts the vanishing cosine difference into a **squared sine**, explaining why $1 - \cos x$ shrinks quadratically like $\frac{1}{2}x^2$ near $x = 0$ and balances the $x^2$ denominator to yield the finite limit $\frac{1}{2}$, formatted cleanly for GitHub rendering in accordance with [hints.md](https://github.com/AgamirAhmadov/Mathematics_2026/blob/main/hints.md).
