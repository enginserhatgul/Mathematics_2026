## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Solution

### 1. Intersection with the Plane $z=3$

Substitute $z=3$ into the sphere equation $x^2+y^2+z^2=25$:

$$
x^2 + y^2 + 3^2 = 25 \implies x^2 + y^2 + 9 = 25 \implies x^2 + y^2 = 16 = 4^2.
$$

Therefore, the intersection curve is a **circle** described by

$$
\begin{cases}
x^2 + y^2 = 16, \\
z = 3,
\end{cases}
$$

centered at $(0,0,3)$ with radius

$$
r = \sqrt{16} = 4.
$$

### 2. General Cross-Section $z=c$ Depending on $c$

Substitute $z=c$ into $x^2+y^2+z^2=25$:

$$
x^2 + y^2 = 25 - c^2, \qquad z = c.
$$

The geometry depends on the sign of $25 - c^2$:

- **Case 1 ($|c| < 5$, i.e., $-5 < c < 5$):**
  Here $25 - c^2 > 0$. The plane cuts through the interior of the sphere, producing a **circle** in the plane $z=c$ centered at $(0,0,c)$ with radius

$$
r(c) = \sqrt{25 - c^2}.
$$

  At $c=0$, this gives the largest cross-section (the great circle $x^2+y^2=25$ of radius $5$). As $|c|$ increases toward $5$, the circle shrinks.

- **Case 2 ($c = 5$ or $c = -5$):**
  Here $25 - c^2 = 0$, so $x^2 + y^2 = 0$, giving $x=0$ and $y=0$. The plane is **tangent** to the sphere at a single point (north pole $(0,0,5)$ or south pole $(0,0,-5)$, a degenerate circle of radius $0$).

- **Case 3 ($|c| > 5$, i.e., $c > 5$ or $c < -5$):**
  Here $25 - c^2 < 0$. Since $x^2 + y^2 \ge 0$ for all real $x,y$, there is **no intersection** (the plane misses the sphere completely).

