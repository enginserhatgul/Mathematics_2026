## Question

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

### 1. Identifying Outer and Inner Functions and Their Derivatives

Write $f(x) = g(u(x))$ as a composition of two functions:

- **Outer function:** $g(u) = u^5$, with derivative

$$
g'(u) = 5u^4.
$$

- **Inner function:** $u(x) = 3x^2 - 2x + 1$, with derivative

$$
u'(x) = 6x - 2.
$$

### 2. Applying the Chain Rule

By the chain rule, $f'(x) = g'(u(x))\cdot u'(x)$:

$$
\begin{aligned}
f'(x) &= 5\left(3x^2 - 2x + 1\right)^4 \cdot (6x - 2) \\
      &= 10(3x - 1)(3x^2 - 2x + 1)^4.
\end{aligned}
$$

### 3. Origin of the Additional Factor $(6x-2)$

A small change $\Delta x$ in $x$ does not enter the fifth power directly; instead, it first causes a change $\Delta u \approx u'(x)\Delta x = (6x-2)\Delta x$ in the inner expression $u$. That intermediate change $\Delta u$ then produces an output change $\Delta f \approx g'(u)\Delta u = 5u^4 \Delta u$. Multiplying these two consecutive sensitivity factors yields $\frac{df}{dx} = \frac{df}{du}\cdot\frac{du}{dx}$, so the additional factor $u'(x) = 6x - 2$ accounts for how rapidly the inner expression varies with $x$.

