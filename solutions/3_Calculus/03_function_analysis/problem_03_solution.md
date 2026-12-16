## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

## Solution

### 1. Domain and Intercepts

The denominator $x - 2$ vanishes at $x = 2$, so the domain is

$$
D_f = \mathbb{R}\setminus\{2\} = (-\infty,\,2)\cup(2,\,+\infty).
$$

- **Zero ($x$-intercept):** Set $f(x) = 0 \implies x + 1 = 0 \implies x = -1$, giving $(-1,\,0)$.
- **$y$-intercept:** $f(0) = \frac{0+1}{0-2} = -\frac{1}{2}$, giving $\left(0,\,-\frac{1}{2}\right)$.

### 2. Asymptotes

- **Vertical asymptote ($x = 2$):** As $x\to 2$, the numerator $x+1 \to 3 > 0$ while the denominator $x-2\to 0$:

$$
\lim_{x\to 2^-}\frac{x+1}{x-2} = -\infty, \qquad \lim_{x\to 2^+}\frac{x+1}{x-2} = +\infty.
$$

Thus $x = 2$ is a vertical asymptote.

- **Horizontal asymptote ($y = 1$):** Divide numerator and denominator by $x$ (or rewrite $\frac{x+1}{x-2} = 1 + \frac{3}{x-2}$):

$$
\lim_{x\to\pm\infty}\frac{x+1}{x-2} = \lim_{x\to\pm\infty}\left(1 + \frac{3}{x-2}\right) = 1.
$$

Thus $y = 1$ is a horizontal asymptote at both ends (approached from below on $(-\infty, 2)$ and from above on $(2, +\infty)$).

### 3. Monotonicity

Differentiate $f(x) = \frac{x+1}{x-2}$ using the quotient rule for $x \neq 2$:

$$
f'(x) = \frac{1\cdot(x-2) - (x+1)\cdot 1}{(x-2)^2} = \frac{-3}{(x-2)^2}.
$$

Since $(x-2)^2 > 0$ and $-3 < 0$, we have $f'(x) < 0$ throughout the domain $D_f$. Therefore:

- $f$ is **strictly decreasing** on $(-\infty, 2)$,
- $f$ is **strictly decreasing** on $(2, +\infty)$,
- $f$ has no critical points and no local extrema.

### 4. Sketch

```text
             y
             ^     |
             |     |*
             |     | *
  y = 1 -----+-----|--*--*-------- (horizontal asymptote y = 1)
       *  *  |     |
   (-1,0)*---+-----+--------------> x
            *|  (0,-1/2)
             |    *|
             |    *|  x = 2 (vertical asymptote)
```

