## Question

Analyze the monotonicity and extrema of

$$
f(x)=x^3-3x^2+2.
$$

Sketch the graph based on the results and mark the critical points.

## Solution

### 1. Domain and Critical Points

Since $f(x) = x^3 - 3x^2 + 2$ is a polynomial, its domain is $D_f = \mathbb{R}$, and it is differentiable everywhere.

Compute the first derivative:

$$
f'(x) = 3x^2 - 6x = 3x(x - 2).
$$

Solve $f'(x) = 0$ to find the critical points:

$$
3x(x - 2) = 0 \implies x = 0, \qquad x = 2.
$$

### 2. Monotonicity and Local Extrema

Analyze the sign of $f'(x) = 3x(x - 2)$ on the three intervals determined by $x=0$ and $x=2$:

- **On $(-\infty, 0)$:** $3x < 0$ and $x - 2 < 0$, so $f'(x) > 0$. Thus $f$ is **strictly increasing** on $(-\infty, 0]$.
- **On $(0, 2)$:** $3x > 0$ and $x - 2 < 0$, so $f'(x) < 0$. Thus $f$ is **strictly decreasing** on $[0, 2]$.
- **On $(2, +\infty)$:** $3x > 0$ and $x - 2 > 0$, so $f'(x) > 0$. Thus $f$ is **strictly increasing** on $[2, +\infty)$.

Classify the critical points:

- At $x = 0$, $f'$ changes sign from $+$ to $-$, giving a **local maximum** at $(0,\,f(0)) = (0,\,2)$.
- At $x = 2$, $f'$ changes sign from $-$ to $+$, giving a **local minimum** at $(2,\,f(2)) = (2,\,8 - 12 + 2) = (2,\,-2)$.

*(Additional reference points: $f(1) = 1 - 3 + 2 = 0$ is an inflection point where $f''(x) = 6x - 6 = 0$; $f(-1) = -2$ and $f(3) = 2$.)*

### 3. Sketch Marking the Critical Points

```text
          y
          ^
       2 -+   * (0,2) local max      * (3,2)
          |  / \                    /
       0 -+-/---+-------*----------/----> x
          |/    |     (1,0)       /
      -2 -+     |         * (2,-2) local min
          |     |
```
