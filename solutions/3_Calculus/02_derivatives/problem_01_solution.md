## Question

For

$$
f(x)=3x^5-2x^3+7x-4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

## Solution

### 1. Computing the Derivative $f'(x)$

Apply the linearity of differentiation and the power rule $\frac{d}{dx}(x^n) = nx^{n-1}$ term by term:

$$
\begin{aligned}
f'(x) &= 3\cdot 5x^4 - 2\cdot 3x^2 + 7\cdot 1 - 0 \\
      &= 15x^4 - 6x^2 + 7.
\end{aligned}
$$

### 2. Evaluating $f'(0)$ and $f'(1)$ and Their Signs

Substitute $x=0$ and $x=1$ into $f'(x) = 15x^4 - 6x^2 + 7$:

- **At $x = 0$:**

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 7 > 0,
$$

which is **positive**.

- **At $x = 1$:**

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16 > 0,
$$

which is also **positive**.

### 3. Geometric Meaning for the Tangent Lines

The value $f'(x_0)$ equals the slope of the tangent line to the graph $y=f(x)$ at $(x_0, f(x_0))$:

- At $(0, f(0)) = (0, -4)$, the positive derivative $f'(0) = 7$ means the tangent line slopes upward from left to right with slope $7$ (increasing at a rate of $7$ units in $y$ per unit in $x$).
- At $(1, f(1)) = (1, 4)$, the larger positive derivative $f'(1) = 16$ means the tangent line also slopes upward from left to right, and is more than twice as steep (slope $16$) as at $x=0$.
