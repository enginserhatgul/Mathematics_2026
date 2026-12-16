## Question

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

### 1. First Limit: $\lim_{x\to 0}\frac{\sin 5x}{x}$

Multiply and divide by $5$ so that the denominator matches the argument $5x$ inside the sine function:

$$
\frac{\sin 5x}{x} = 5\cdot\frac{\sin 5x}{5x}, \qquad x\neq 0.
$$

Let $u = 5x$. As $x\to 0$, we have $u\to 0$. Applying the fundamental limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$:

$$
\lim_{x\to 0}\frac{\sin 5x}{x} = 5\lim_{u\to 0}\frac{\sin u}{u} = 5\cdot 1 = 5.
$$

### 2. Second Limit: $\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}$

Divide both the numerator and denominator by $x$ (for $x\neq 0$ near $0$), and adjust constants so each sine matches its argument:

$$
\frac{\sin 2x}{\sin 3x} = \frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}} = \frac{2\cdot\frac{\sin 2x}{2x}}{3\cdot\frac{\sin 3x}{3x}}.
$$

Setting $u = 2x \to 0$ and $v = 3x \to 0$, the fundamental limit gives $\lim_{x\to 0}\frac{\sin 2x}{2x} = 1$ and $\lim_{x\to 0}\frac{\sin 3x}{3x} = 1$. Since the denominator limit $3\cdot 1 = 3 \neq 0$, the quotient limit law yields:

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \frac{2\cdot 1}{3\cdot 1} = \frac{2}{3}.
$$

