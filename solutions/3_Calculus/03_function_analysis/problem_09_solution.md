## Question

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Solution

### 1. Domain and Vertical Asymptote

The denominator $x - 1$ vanishes at $x = 1$, so the domain is $D_f = \mathbb{R}\setminus\{1\}$.

As $x\to 1$, the numerator approaches $1^2 + 1 = 2 > 0$, while the denominator approaches $0$:

$$
\lim_{x\to 1^-}\frac{x^2+1}{x-1} = -\infty, \qquad \lim_{x\to 1^+}\frac{x^2+1}{x-1} = +\infty.
$$

Therefore, the line $x = 1$ is a **vertical asymptote**.

### 2. Polynomial Division and Oblique Asymptote

Since $\deg(x^2+1) = 2 = \deg(x-1) + 1$, divide $x^2 + 1$ by $x - 1$:

- $x^2 - 1 = (x - 1)(x + 1)$, so $x^2 + 1 = (x - 1)(x + 1) + 2$.

Dividing both sides by $x - 1$ (for $x\neq 1$) yields

$$
f(x) = \frac{(x-1)(x+1)+2}{x-1} = x + 1 + \frac{2}{x-1}.
$$

Since $\lim_{x\to\pm\infty}\bigl[f(x) - (x+1)\bigr] = \lim_{x\to\pm\infty}\frac{2}{x-1} = 0$, the line

$$
y = x + 1
$$

is an **oblique (slant) asymptote** as both $x\to +\infty$ and $x\to -\infty$ *(approached from above when $x > 1$ because $\frac{2}{x-1}>0$, and from below when $x < 1$ because $\frac{2}{x-1}<0$)*.

### 3. Why the Remainder Term Vanishes for Large $|x|$

In the decomposition $f(x) = (x+1) + \frac{2}{x-1}$, the remainder term $\frac{2}{x-1}$ has a constant numerator ($2$) of degree $0$ and a linear denominator ($x-1$) of degree $1$. As $|x|$ grows without bound, $|x-1|\to\infty$ while $2$ stays fixed, so the vertical discrepancy $\left|\frac{2}{x-1}\right|$ tends to $0$. Consequently, the graph merges asymptotically with the linear quotient $y = x + 1$ at large distances from the origin.

