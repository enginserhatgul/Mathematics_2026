## Question

Determine the type of object described by:

1. $4x^2+9y^2=36$,
2. $x^2-y^2=1$,
3. $x^2-4y=0$,
4. $x^2+y^2+1=0$.

In the last case, explain why there are no real points.

## Solution

### 1. $4x^2+9y^2=36$

Divide both sides by $36$ to put the equation into canonical form:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1.
$$

Both squared terms have positive coefficients with unequal denominators ($9 \neq 4$). Thus this is an **ellipse** centered at $(0,0)$ with semiaxes $a=3$ (along the $x$-axis) and $b=2$ (along the $y$-axis).

### 2. $x^2-y^2=1$

Written in canonical form:

$$
\frac{x^2}{1} - \frac{y^2}{1} = 1.
$$

The squared terms have opposite signs ($+x^2$ and $-y^2$). Thus this is a **hyperbola** (specifically a rectangular/equilateral hyperbola) centered at $(0,0)$, opening horizontally along the $x$-axis with vertices $(\pm 1,0)$ and asymptotes $y = \pm x$.

### 3. $x^2-4y=0$

Isolate the squared variable:

$$
x^2 = 4y.
$$

Here $x$ is squared and $y$ appears linearly. Thus this is a **parabola** with vertex $(0,0)$, axis of symmetry along the $y$-axis ($x=0$), opening upward ($y \ge 0$).

### 4. $x^2+y^2+1=0$

Rewrite the equation by moving $1$ to the right-hand side:

$$
x^2 + y^2 = -1.
$$

This equation describes the **empty set** (no points in the real plane $\mathbb{R}^2$; sometimes referred to algebraically as an imaginary circle).

**Why there are no real points:** For every real number $t\in\mathbb{R}$, its square is nonnegative ($t^2 \ge 0$). Consequently, for any $(x,y)\in\mathbb{R}^2$,

$$
x^2 + y^2 + 1 \ge 0 + 0 + 1 = 1 > 0.
$$

The left-hand side is strictly positive everywhere on $\mathbb{R}^2$ and can never equal $0$ (equivalently, $x^2+y^2 \ge 0$ can never equal $-1$).

