## Question

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Solution

### 1. First and Second Derivatives

For every parameter $a\in\mathbb{R}$, $f_a(x) = x^3 - 3ax$ is a cubic polynomial defined on $\mathbb{R}$, with derivatives

$$
f_a'(x) = 3x^2 - 3a = 3(x^2 - a), \qquad f_a''(x) = 6x.
$$

Critical points satisfy $f_a'(x) = 0 \iff x^2 = a$. The number of real roots of $x^2 = a$ depends on the sign of $a$.

### 2. Case Analysis by Parameter $a$

#### Case 1: $a > 0$
The equation $x^2 = a$ has **two distinct critical points**:

$$
x_1 = -\sqrt{a}, \qquad x_2 = \sqrt{a}.
$$

Sign of $f_a'(x) = 3(x - \sqrt{a})(x + \sqrt{a})$:
- On $(-\infty, -\sqrt{a})$: $f_a'(x) > 0$ (increasing).
- On $(-\sqrt{a}, \sqrt{a})$: $f_a'(x) < 0$ (decreasing).
- On $(\sqrt{a}, +\infty)$: $f_a'(x) > 0$ (increasing).

Therefore:
- $x_1 = -\sqrt{a}$ is a **local maximum**, with $f_a(-\sqrt{a}) = 2a\sqrt{a}$ *(also $f_a''(-\sqrt{a}) = -6\sqrt{a} < 0$)*.
- $x_2 = \sqrt{a}$ is a **local minimum**, with $f_a(\sqrt{a}) = -2a\sqrt{a}$ *(also $f_a''(\sqrt{a}) = 6\sqrt{a} > 0$)*.

#### Case 2: $a = 0$
Here $f_0(x) = x^3$ and $f_0'(x) = 3x^2$. Setting $3x^2 = 0$ gives **one critical point**:

$$
x = 0.
$$

However, $f_0'(x) = 3x^2 > 0$ on both $(-\infty, 0)$ and $(0, +\infty)$, so $f_0'$ does not change sign across $x=0$. Thus $f_0$ is strictly increasing on all of $\mathbb{R}$, and $(0,0)$ is a **stationary inflection point** (neither a local maximum nor a local minimum).

#### Case 3: $a < 0$
Here $-a > 0$, so $f_a'(x) = 3x^2 + 3|a| \ge 3|a| > 0$ for all $x\in\mathbb{R}$. Consequently:
- There are **zero critical points** (no horizontal tangents anywhere).
- $f_a$ is strictly increasing everywhere on $\mathbb{R}$ and has **no local extrema**.

### 3. Why the Structure of the Graph Changes

The derivative $f_a'(x) = 3x^2 - 3a$ is an upward-opening parabola whose vertex sits at $(0, -3a)$. As $a$ increases from negative to positive:
- For $a < 0$, the entire derivative parabola lies strictly above the $x$-axis, forcing $f_a$ to climb monotonically everywhere.
- At $a = 0$, the vertex touches the $x$-axis tangentially at $x=0$, flattening the cubic momentarily without reversing its upward climb.
- For $a > 0$, the parabola dips below the $x$-axis between $-\sqrt{a}$ and $\sqrt{a}$, creating a negative-slope interval bounded by two turning points (a local maximum and a local minimum).

