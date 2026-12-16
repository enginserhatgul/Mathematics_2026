## Question

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

### 1. Identifying Outer and Inner Components

Express $f(x) = g(u(x))$ as a composition:

- **Outer function:** $g(u) = \sin u$, whose derivative is $g'(u) = \cos u$.
- **Inner function:** $u(x) = x^2 + 1$.
- **Derivative of the inner function:** $u'(x) = 2x$.

### 2. Computing the Derivative via the Chain Rule

Combine the components using $f'(x) = g'(u(x))\cdot u'(x)$:

$$
f'(x) = \cos(x^2 + 1)\cdot 2x = 2x\cos(x^2 + 1).
$$

### 3. Value and Sign of $f'(0)$

Substitute $x = 0$:

$$
f'(0) = 2(0)\cos(0^2 + 1) = 0\cdot\cos(1) = 0.
$$

Thus $f'(0) = 0$, which is neither positive nor negative; the graph has a horizontal tangent at $(0,\sin 1)$.

