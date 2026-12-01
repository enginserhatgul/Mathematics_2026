## Question

Find the equation of the line through $A=(1,2)$ and $B=(4,-1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

### 1. Direction Vector and Parametric Form

A direction vector of the line passing through $A=(1,2)$ and $B=(4,-1)$ is the displacement vector from $A$ to $B$:

$$
v = \overrightarrow{AB} = B - A = (4-1,\,-1-2) = (3,\,-3).
$$

Using $A=(1,2)$ as the base point and $v=(3,-3)$ as the direction vector, the parametric vector equation is

$$
(x,y) = (1,2) + t(3,-3), \qquad t\in\mathbb{R},
$$

or in component form:

$$
\begin{cases}
x = 1 + 3t, \\
y = 2 - 3t,
\end{cases}
\qquad t\in\mathbb{R}.
$$

*(Note: Dividing $v$ by $3$ yields a simpler collinear direction vector $v_0 = (1,-1)$, giving the equivalent parameterization $(x,y)=(1,2)+s(1,-1)$.)*

### 2. General Form and Normal Vector

Eliminate the parameter $t$ by adding the two parametric equations $x = 1 + 3t$ and $y = 2 - 3t$:

$$
x + y = (1 + 3t) + (2 - 3t) = 3.
$$

Rearranging into the general linear form $ax + by + c = 0$ gives

$$
x + y - 3 = 0.
$$

From the coefficients of $x$ and $y$ in $ax+by+c=0$, an example of a normal vector to the line is

$$
n = (1,1).
$$

As a quick consistency check, $n\cdot v = 1\cdot 3 + 1\cdot(-3) = 0$, confirming that $n$ is perpendicular to the direction vector $v$.

### 3. Verification on Both Points

Substitute $A=(1,2)$ and $B=(4,-1)$ into both descriptions:

- **General form ($x+y-3=0$):**
  - At $A=(1,2)$: $1 + 2 - 3 = 0$ (satisfied).
  - At $B=(4,-1)$: $4 + (-1) - 3 = 0$ (satisfied).
- **Parametric form ($(x,y)=(1+3t,\,2-3t)$):**
  - $t=0$ gives $(1+0,\,2-0) = (1,2) = A$.
  - $t=1$ gives $(1+3,\,2-3) = (4,-1) = B$.

