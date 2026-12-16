## Question

For $f(x)=x^2-4x+1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

## Solution

### 1. Finding the Minimum Using the Derivative

The function $f(x) = x^2 - 4x + 1$ is defined and differentiable on $\mathbb{R}$. Compute its first derivative:

$$
f'(x) = 2x - 4.
$$

Set $f'(x) = 0$ to locate the critical point:

$$
2x - 4 = 0 \implies x = 2.
$$

Analyze the sign of $f'(x)$ on either side of $x=2$:

- For $x < 2$: $f'(x) = 2(x - 2) < 0$, so $f$ is strictly decreasing on $(-\infty, 2)$.
- For $x > 2$: $f'(x) = 2(x - 2) > 0$, so $f$ is strictly increasing on $(2, +\infty)$.

*(Equivalently, $f''(2) = 2 > 0$.)* Thus $f$ attains its **global minimum** at $x = 2$, with minimum value

$$
f(2) = 2^2 - 4(2) + 1 = 4 - 8 + 1 = -3,
$$

at the point $(2, -3)$.

### 2. Comparison with the Vertex Form

Complete the square to rewrite $f(x)$ in vertex form:

$$
f(x) = (x^2 - 4x + 4) - 4 + 1 = (x - 2)^2 - 3.
$$

Because $(x - 2)^2 \ge 0$ for all $x\in\mathbb{R}$, we have $f(x) \ge -3$ everywhere, with equality if and only if $x - 2 = 0$, i.e., $x = 2$. This yields the exact same vertex and minimum point $(2, -3)$.

### 3. Why Both Approaches Lead to the Same Point

Geometrically, the vertex of an upward-opening parabola is the unique turning point where the graph stops descending and begins ascending. At that lowest point, the tangent line must be horizontal (slope $f'(x) = 0$). Algebraically, differentiating the vertex form $f(x) = (x - 2)^2 - 3$ gives $f'(x) = 2(x - 2)$, so setting $f'(x)=0$ directly isolates the vertex coordinate $x = 2$ where the squared term vanishes.

