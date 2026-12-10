# Derivatives

## Question

### Problem 12. Several Rules at Once
For

$$f(x)=(x^2+1)^3e^x$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

> **Why this problem:** it practices the order of decisions when combining familiar differentiation rules.


## Solution

---

### 1. Differentiation Plan (Order of Decisions)

Before computing any derivatives, analyze the top-down algebraic structure of $f(x) = (x^2 + 1)^3 e^x$:

1. **Top-Level Rule (Whole Expression — Product Rule):**
   At the outermost level, $f(x)$ is the **product** of two non-constant differentiable functions:
   $$u(x) = (x^2 + 1)^3 \qquad \text{and} \qquad v(x) = e^x$$
   Therefore, we begin with the **Product Rule**:
   $$f'(x) = \frac{d}{dx}\bigl[(x^2 + 1)^3\bigr] \cdot e^x + (x^2 + 1)^3 \cdot \frac{d}{dx}\bigl(e^x\bigr)$$

2. **Inner-Factor Rule (First Factor — Chain Rule):**
   To differentiate the first factor $u(x) = (x^2 + 1)^3$, notice that it is a **composite function** $g(w(x))$ with outer cube function $g(w) = w^3$ and inner quadratic $w(x) = x^2 + 1$. Therefore, we apply the **Chain Rule** (together with the power and sum rules) inside that step:
   $$u'(x) = \frac{d}{dx}\bigl[(x^2 + 1)^3\bigr] = 3(x^2 + 1)^2 \cdot \frac{d}{dx}(x^2 + 1) = 3(x^2 + 1)^2 \cdot 2x = 6x(x^2 + 1)^2$$

3. **Second-Factor Rule (Exponential Rule):**
   The second factor $v(x) = e^x$ is the standard natural exponential function, whose derivative is simply:
   $$v'(x) = \frac{d}{dx}\bigl(e^x\bigr) = e^x$$

4. **Final Algebraic Organization (Factoring):**
   Once both terms of the product rule are expanded, extract the greatest common factors $(x^2 + 1)^2$ and $e^x$ to write $f'(x)$ in clean factored form.

---

### 2. Compute the Derivative $f'(x)$ Step by Step

Execute the plan from Step 1:

$$\begin{aligned} f'(x) &= \frac{d}{dx}\Bigl[(x^2 + 1)^3 e^x\Bigr] \\ &= \frac{d}{dx}\bigl[(x^2 + 1)^3\bigr] \cdot e^x + (x^2 + 1)^3 \cdot \frac{d}{dx}\bigl(e^x\bigr) && \text{(Product Rule)} \\ &= \Bigl[3(x^2 + 1)^2 \cdot \frac{d}{dx}(x^2 + 1)\Bigr] e^x + (x^2 + 1)^3 e^x && \text{(Chain Rule on } (x^2 + 1)^3\text{)} \\ &= \bigl[3(x^2 + 1)^2 \cdot 2x\bigr] e^x + (x^2 + 1)^3 e^x && \text{(Power \& Sum Rules)} \\ &= 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x \end{aligned}$$

---

### 3. Organize the Result by Factoring Out Common Factors

Inspect the two terms in $6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x$:
- Both terms share the factor **$(x^2 + 1)^2$** (the lower power of $x^2 + 1$).
- Both terms share the exponential factor **$e^x$**.

Factor out
