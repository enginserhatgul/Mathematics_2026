## Question

Find the intersection point of

$$
(x,y,z)=(1,0,2)+t(1,2,-1)
$$

with the plane $x+y+z=4$. Check the result by substituting it into both descriptions.

## Solution

### 1. Solving for the Parameter $t$

Write the line in component form:

$$
x = 1 + t, \qquad y = 2t, \qquad z = 2 - t.
$$

Substitute these expressions into the plane equation $x+y+z=4$:

$$
(1 + t) + (2t) + (2 - t) = 4.
$$

Combine like terms:

$$
3 + 2t = 4 \implies 2t = 1 \implies t = \frac{1}{2}.
$$

### 2. Intersection Point

Substitute $t = \frac{1}{2}$ back into the parametric equation of the line:

$$
(x,y,z) = (1,0,2) + \frac{1}{2}(1,2,-1) = \left(1+\frac{1}{2},\; 0+1,\; 2-\frac{1}{2}\right) = \left(\frac{3}{2},\,1,\,\frac{3}{2}\right).
$$

### 3. Verification in Both Descriptions

- **Check in the plane equation ($x+y+z=4$):**

$$
\frac{3}{2} + 1 + \frac{3}{2} = \frac{6}{2} + 1 = 3 + 1 = 4.
$$

- **Check in the line equation:** At $t=\frac{1}{2}$,

$$
\left(1+\frac{1}{2},\; 2\cdot\frac{1}{2},\; 2-\frac{1}{2}\right) = \left(\frac{3}{2},\,1,\,\frac{3}{2}\right),
$$

confirming that $\left(\frac{3}{2},1,\frac{3}{2}\right)$ belongs to both the line and the plane.

