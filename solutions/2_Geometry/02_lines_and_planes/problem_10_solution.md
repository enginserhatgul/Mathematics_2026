## Question

Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

### 1. Orthogonal Projection of $P$ onto the Plane

The plane $\Pi: x+y+z=3$ has normal vector $n=(1,1,1)$. The line passing through $P=(2,1,3)$ perpendicular to $\Pi$ uses $n$ as its direction vector:

$$
(x,y,z) = (2,1,3) + t(1,1,1) = (2+t,\,1+t,\,3+t), \qquad t\in\mathbb{R}.
$$

The orthogonal projection $Q$ of $P$ onto $\Pi$ is the intersection of this perpendicular line with $\Pi$. Substitute $x=2+t$, $y=1+t$, $z=3+t$ into $x+y+z=3$:

$$
(2+t) + (1+t) + (3+t) = 3 \implies 6 + 3t = 3 \implies 3t = -3 \implies t = -1.
$$

Substitute $t=-1$ into the line equation to obtain $Q$:

$$
Q = (2-1,\,1-1,\,3-1) = (1,\,0,\,2).
$$

*(Check: $1+0+2=3$, so $Q$ lies on $\Pi$, and $\overrightarrow{QP} = (1,1,1) = n$ is perpendicular to $\Pi$.)*

### 2. Reflection of $P$ Across the Plane

Let $P'$ be the reflection of $P$ across $\Pi$. Since $Q$ is the foot of the perpendicular from $P$ to $\Pi$, $Q$ is the midpoint of the segment $PP'$:

$$
Q = \frac{P + P'}{2} \implies P' = 2Q - P.
$$

*(Equivalently, moving along the normal line twice as far as to $Q$ corresponds to $t = 2(-1) = -2$.)*

Compute $P'$:

$$
P' = 2(1,0,2) - (2,1,3) = (2,0,4) - (2,1,3) = (0,\,-1,\,1).
$$

### 3. Midpoint Verification

Compute the midpoint $M$ of the segment joining $P=(2,1,3)$ and $P'=(0,-1,1)$:

$$
M = \frac{P+P'}{2} = \left(\frac{2+0}{2},\,\frac{1+(-1)}{2},\,\frac{3+1}{2}\right) = (1,\,0,\,2) = Q.
$$

Substitute $M=(1,0,2)$ into the plane equation $x+y+z=3$:

$$
1 + 0 + 2 = 3.
$$

The equation holds, confirming that the midpoint of $PP'$ lies directly on the plane $\Pi$.

