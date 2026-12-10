# Derivatives

## Question

### Problem 2. Powers, Roots, and the Domain
For

$$f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

> **Why this problem:** it teaches how to rewrite different forms so that the power rule can be applied and how to keep track of the domain.


## Solution

---

### 1. Rewrite the Function Using Rational and Negative Powers

Use the standard exponent identities $\sqrt[m]{x^k} = x^{k/m}$ and $\dfrac{1}{x^n} = x^{-n}$ to convert every radical and reciprocal into a pure power form $c \cdot x^p$:
- $\sqrt{x} = x^{1/2}$
- $\dfrac{3}{x^2} = 3x^{-2}$
- $x^{3/2}$ is already in power form.

- **Rewritten Power Form:**
  $$f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$$

---

### 2. Determine the Domain of $f(x)$

Examine the real-number restrictions imposed by each term of $f(x) = 2\sqrt{x} - \dfrac{3}{x^2} + x^{3/2}$:
1. **Square-root terms ($\sqrt{x} = x^{1/2}$ and $x^{3/2} = (\sqrt{x})^3$):** Even roots require a non-negative radicand, so $x \ge 0$.
2. **Reciprocal term ($-\dfrac{3}{x^2}$):** Division by zero is undefined, so $x^2 \neq 0 \implies x \neq 0$.

Intersecting both conditions ($x \ge 0$ and $x \neq 0$) eliminates the endpoint $x = 0$:

- **Domain of $f$:**
  $$D(f) = (0, +\infty) = \{x \in \mathbb{R} : x > 0\}$$

---

### 3. Compute the Derivative $f'(x)$

Because $f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$ is now a sum/difference of constant multiples of power functions $x^p$, apply the **sum/difference rule**, **constant multiple rule**, and **power rule** $\dfrac{d}{dx}(x^p) = p\,x^{p-1}$ to each
