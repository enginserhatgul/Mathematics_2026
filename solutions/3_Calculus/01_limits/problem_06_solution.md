## Question

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

### 1. Computing the Limit

For $x\neq 0$, divide both the numerator and denominator by $x^2$ (the highest power of $x$ present):

$$
\frac{3x^2-x+1}{5x^2+4x-2} = \frac{3-\frac{1}{x}+\frac{1}{x^2}}{5+\frac{4}{x}-\frac{2}{x^2}}.
$$

As $x\to\infty$, the reciprocal terms satisfy $\frac{1}{x}\to 0$, $\frac{1}{x^2}\to 0$, $\frac{4}{x}\to 0$, and $\frac{2}{x^2}\to 0$. Since the denominator approaches $5\neq 0$:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}.
$$

### 2. Comparison with Exercise 1

- **What stays the same:** The algebraic technique is identical—factoring out or dividing by the highest power ($x^2$ instead of $n^2$) removes the $\infty/\infty$ indeterminate form, eliminates lower-order terms, and yields the ratio of the leading coefficients ($\frac{3}{5}$ here, matching $\frac{4}{2}=2$ in Exercise 1).
- **What changes:** In Exercise 1, $n$ is a discrete natural number ($n\in\mathbb{N}$), whereas here $x$ is a **continuous real variable** ($x\in\mathbb{R}$) passing through every real number, not just integers. Moreover, for functions of $x\in\mathbb{R}$ one can also consider $x\to -\infty$ (which here gives the same limit $\frac{3}{5}$, corresponding to a horizontal asymptote $y = \frac{3}{5}$), whereas for sequences only $n\to +\infty$ makes sense.

