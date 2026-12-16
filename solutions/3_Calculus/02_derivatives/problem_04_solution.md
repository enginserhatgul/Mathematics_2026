## Question

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Solution

### 1. Domain of $f$

The expression $\frac{x^2+1}{x-1}$ is defined wherever the denominator is nonzero:

$$
x - 1 \neq 0 \implies x \neq 1.
$$

Thus the domain is

$$
D_f = \mathbb{R}\setminus\{1\} = (-\infty,\,1)\cup(1,\,+\infty).
$$

### 2. Computing and Simplifying the Derivative

Apply the quotient rule $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ with $u(x) = x^2+1$ ($u'(x) = 2x$) and $v(x) = x-1$ ($v'(x) = 1$), for $x\neq 1$:

$$
\begin{aligned}
f'(x) &= \frac{2x(x-1) - (x^2+1)\cdot 1}{(x-1)^2} \\
      &= \frac{2x^2 - 2x - x^2 - 1}{(x-1)^2} \\
      &= \frac{x^2 - 2x - 1}{(x-1)^2}, \qquad x \neq 1.
\end{aligned}
$$

### 3. Why the Restriction $x\neq 1$ Remains Important

- **Undefined at $x=1$:** Neither $f$ nor $f'$ exists at $x=1$ because $(x-1)^2 = 0$ at $x=1$ (geometrically, $x=1$ is a vertical asymptote of $f$, so no tangent line exists there).
- **Splitting intervals of monotonicity:** Although $(x-1)^2 > 0$ for all $x\neq 1$ does not change the sign of $f'(x)$ across $x=1$, the graph jumps from $-\infty$ to $+\infty$ across the asymptote. Statements about increasing or decreasing behavior must therefore be made separately on the two disjoint intervals $(-\infty,1)$ and $(1,\infty)$, never across $x=1$.

