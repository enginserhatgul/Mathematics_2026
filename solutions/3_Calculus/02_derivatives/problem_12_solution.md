## Question

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

### 1. Differentiation Plan

1. **Top-level structure (whole expression):** $f(x) = u(x)v(x)$ is a product of $u(x) = (x^2+1)^3$ and $v(x) = e^x$, so start with the **product rule**: $f'(x) = u'(x)v(x) + u(x)v'(x)$.
2. **Factor rule:** Differentiating $v(x) = e^x$ is immediate ($v'(x)=e^x$), whereas $u(x) = (x^2+1)^3$ is a composite power (outer $w^3$, inner $x^2+1$), so computing $u'(x)$ requires the **chain rule**.
3. **Algebraic simplification:** Factor out the common factors $(x^2+1)^2$ and $e^x$ from both resulting terms.

### 2. Step-by-Step Calculation

Differentiate each factor:

$$
\begin{aligned}
u'(x) &= \frac{d}{dx}\left[(x^2+1)^3\right] = 3(x^2+1)^2\cdot\frac{d}{dx}(x^2+1) = 3(x^2+1)^2(2x) = 6x(x^2+1)^2, \\
v'(x) &= \frac{d}{dx}\left(e^x\right) = e^x.
\end{aligned}
$$

Combine using the product rule:

$$
f'(x) = 6x(x^2+1)^2 e^x + (x^2+1)^3 e^x.
$$

### 3. Factoring Out Common Factors

Factor out $(x^2+1)^2 e^x$ from both terms:

$$
\begin{aligned}
f'(x) &= (x^2+1)^2 e^x \bigl[6x + (x^2 + 1)\bigr] \\
      &= (x^2+1)^2(x^2 + 6x + 1)e^x.
\end{aligned}
$$

