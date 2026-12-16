## Question

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

### 1. Identifying the Indeterminate Form and Factoring

Direct substitution of $x=3$ gives $\frac{3^2-4(3)+3}{3-3} = \frac{0}{0}$, an indeterminate form.

Factor the quadratic polynomial in the numerator:

$$
x^2 - 4x + 3 = (x - 1)(x - 3).
$$

### 2. Canceling the Common Factor and Evaluating the Limit

For every $x\neq 3$, the factor $x-3$ is nonzero and cancels:

$$
\frac{x^2-4x+3}{x-3} = \frac{(x-1)(x-3)}{x-3} = x - 1, \qquad x\neq 3.
$$

Therefore,

$$
\lim_{x\to 3}\frac{x^2-4x+3}{x-3} = \lim_{x\to 3}(x - 1) = 3 - 1 = 2.
$$

### 3. Why the Function Value at $x=3$ Is Not Needed

By definition, $\lim_{x\to 3} f(x)$ depends **only** on the values of $f(x)$ in a punctured neighborhood of $3$ (that is, for $x$ arbitrarily close to $3$ with $x\neq 3$). At $x=3$ itself, $f(x)=\frac{x^2-4x+3}{x-3}$ is undefined because division by zero is not permitted; however, at all nearby points $x\neq 3$, $f(x)$ agrees identically with the continuous function $x-1$, whose values approach $2$. Graphically, the function is the line $y=x-1$ with a single removable hole at $(3,2)$.

