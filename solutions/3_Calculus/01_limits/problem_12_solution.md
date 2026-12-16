## Question

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

### 1. Identifying the Indeterminate Form and Transforming the Expression

As $x\to 0$, the base $1 + 3x \to 1$ while the exponent $\frac{1}{x} \to \pm\infty$, producing the indeterminate form $1^\infty$.

To match the classical $e$-limit pattern $\lim_{t\to 0}(1+t)^{1/t} = e$ (the continuous counterpart of $\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e$ from Exercise 5), rewrite the exponent $\frac{1}{x}$ as $\frac{3}{3x}$:

$$
(1+3x)^{1/x} = (1+3x)^{\frac{3}{3x}} = \left[(1+3x)^{\frac{1}{3x}}\right]^3.
$$

### 2. Substitution and Evaluation

Introduce the new variable $t = 3x$. As $x\to 0$, we also have $t = 3x \to 0$ (with $t\neq 0$). Using the fundamental exponential limit

$$
\lim_{t\to 0}(1+t)^{1/t} = e
$$

*(which follows from Exercise 5 by setting $u = \frac{1}{t} \to \pm\infty$, yielding $\left(1+\frac{1}{u}\right)^u \to e$)*, and the continuity of the cubing function $z\mapsto z^3$:

$$
\lim_{x\to 0}(1+3x)^{1/x} = \left[\lim_{t\to 0}(1+t)^{1/t}\right]^3 = e^3.
$$

