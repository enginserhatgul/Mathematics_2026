## Question

Compute:

1. the distance from $P=(2,3)$ to the line $3x+4y-10=0$,
2. the distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

### 1. Distance from $P=(2,3)$ to the Line $3x+4y-10=0$

For a line $ax+by+c=0$ in $\mathbb{R}^2$ and a point $P=(x_0,y_0)$, the perpendicular distance is

$$
d(P,L) = \frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}.
$$

Here $(a,b)=(3,4)$, $c=-10$, and $(x_0,y_0)=(2,3)$:

$$
d(P,L) = \frac{|3(2)+4(3)-10|}{\sqrt{3^2+4^2}} = \frac{|6+12-10|}{\sqrt{9+16}} = \frac{|8|}{\sqrt{25}} = \frac{8}{5}.
$$

### 2. Distance from $Q=(2,-1,3)$ to the Plane $2x-2y+z-4=0$

For a plane $Ax+By+Cz+D=0$ in $\mathbb{R}^3$ and a point $Q=(x_0,y_0,z_0)$, the perpendicular distance is

$$
d(Q,\Pi) = \frac{|Ax_0+By_0+Cz_0+D|}{\sqrt{A^2+B^2+C^2}}.
$$

Here $(A,B,C)=(2,-2,1)$, $D=-4$, and $(x_0,y_0,z_0)=(2,-1,3)$:

$$
d(Q,\Pi) = \frac{|2(2)-2(-1)+1(3)-4|}{\sqrt{2^2+(-2)^2+1^2}} = \frac{|4+2+3-4|}{\sqrt{4+4+1}} = \frac{|5|}{\sqrt{9}} = \frac{5}{3}.
$$

### 3. Comparison and Connection with the Normal Direction

Both formulas share the exact same structure:

$$
d = \frac{|n\cdot X_0 + D|}{\|n\|}.
$$

If $X_1$ is any point on the line (or plane), then $n\cdot X_1 + D = 0$, so $D = -n\cdot X_1$ and the formula becomes

$$
d = \frac{|n\cdot X_0 - n\cdot X_1|}{\|n\|} = \left|(X_0 - X_1)\cdot \frac{n}{\|n\|}\right|.
$$

Geometrically, the shortest distance from a point $X_0$ to a line in $\mathbb{R}^2$ or a plane in $\mathbb{R}^3$ is measured perpendicular to the object—that is, along its unit normal vector $\frac{n}{\|n\|}$. In both dimensions, the formula simply projects the displacement vector $X_0 - X_1$ onto the unit normal direction.

