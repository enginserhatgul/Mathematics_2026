## Question

Find a parametric equation of the line that is the intersection of

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

### 1. Parametric Equation and Direction Vector from the System of Equations

Solve the linear system formed by the two planes:

$$
\begin{cases}
x + y + z = 3, \\
x - y + z = 1.
\end{cases}
$$

Subtract the second equation from the first:

$$
(x+y+z) - (x-y+z) = 3 - 1 \implies 2y = 2 \implies y = 1.
$$

Substitute $y=1$ into the first equation:

$$
x + 1 + z = 3 \implies x + z = 2 \implies x = 2 - z.
$$

Setting $z = t$ as the free parameter ($t\in\mathbb{R}$) gives the parametric representation of the intersection line:

$$
\begin{cases}
x = 2 - t, \\
y = 1, \\
z = t,
\end{cases}
\qquad t\in\mathbb{R},
$$

or in vector form, $(x,y,z) = (2,1,0) + t(-1,0,1)$.

*(Checking any point on the line: $(2-t) + 1 + t = 3$ and $(2-t) - 1 + t = 1$, both satisfied identically.)*

From the coefficients of $t$, the algebraic method gives the direction vector

$$
v_{\mathrm{sys}} = (-1,\,0,\,1).
$$

### 2. Direction Vector from the Cross Product of the Normal Vectors

Read the normal vectors of the two planes:

$$
n_1 = (1,\,1,\,1), \qquad n_2 = (1,\,-1,\,1).
$$

Since the intersection line lies in both planes, its direction vector must be perpendicular to both $n_1$ and $n_2$. Compute $v_{\mathrm{cross}} = n_1\times n_2$:

$$
\begin{aligned}
v_{\mathrm{cross}} = n_1\times n_2
&= (1\cdot 1 - 1\cdot(-1),\; 1\cdot 1 - 1\cdot 1,\; 1\cdot(-1) - 1\cdot 1) \\
&= (1 + 1,\; 1 - 1,\; -1 - 1) \\
&= (2,\,0,\,-2).
\end{aligned}
$$

### 3. Comparison of Both Results

Comparing $v_{\mathrm{sys}} = (-1,0,1)$ and $v_{\mathrm{cross}} = (2,0,-2)$ gives

$$
v_{\mathrm{cross}} = (2,\,0,\,-2) = -2(-1,\,0,\,1) = -2\,v_{\mathrm{sys}}.
$$

Because one vector is a nonzero scalar multiple of the other, both methods yield the exact same geometric direction (parallel vectors spanning the same $1$-dimensional direction line), confirming the equivalence of the algebraic and vector-geometric approaches.
