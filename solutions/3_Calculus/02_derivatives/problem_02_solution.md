## Question

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Solution

### 1. Rewriting Using Power Notation

Using $\sqrt{x} = x^{1/2}$ and $\frac{1}{x^2} = x^{-2}$:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}.
$$

### 2. Domain of $f$

- The terms $\sqrt{x}$ and $x^{3/2} = (\sqrt{x})^3$ require $x \ge 0$.
- The term $\frac{3}{x^2}$ has $x^2$ in the denominator, requiring $x \neq 0$.

Intersecting both conditions gives the domain of $f$:

$$
D_f = (0,\,+\infty).
$$

### 3. Computing the Derivative

Differentiate term by term using the power rule $\frac{d}{dx}(x^r) = r x^{r-1}$ (for $x > 0$):

$$
\begin{aligned}
f'(x) &= 2\cdot\frac{1}{2}x^{\frac{1}{2}-1} - 3(-2)x^{-2-1} + \frac{3}{2}x^{\frac{3}{2}-1} \\
      &= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} \\
      &= \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}.
\end{aligned}
$$

### 4. Comparing the Domains of $f$ and $f'$

In $f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$, the terms $\frac{1}{\sqrt{x}}$ and $\frac{6}{x^3}$ require $x > 0$. Since $f$ is defined on the open interval $(0,+\infty)$ and is differentiable at every interior point $x > 0$:

$$
D_{f'} = (0,\,+\infty) = D_f.
$$

In this problem, the domain of $f'$ coincides with $D_f$ because $x=0$ was already excluded from $D_f$ by the term $-\frac{3}{x^2}$. *(By contrast, for $g(x)=\sqrt{x}$ alone, $0$ belongs to $D_g=[0,\infty)$ yet drops out of $D_{g'}=(0,\infty)$ because the derivative has $\sqrt{x}$ in the denominator.)*

