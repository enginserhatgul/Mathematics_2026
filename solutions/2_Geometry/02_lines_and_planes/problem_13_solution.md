## Question

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

### 1. Finding the Closest Point on the Plane

The plane $\Pi: x+2y+2z=4$ has normal vector $n=(1,2,2)$. The closest point $Q$ on $\Pi$ to $P=(3,0,0)$ is the orthogonal projection of $P$ onto $\Pi$, obtained by intersecting $\Pi$ with the line through $P$ in the normal direction $n$:

$$
(x,y,z) = (3,0,0) + t(1,2,2) = (3+t,\,2t,\,2t), \qquad t\in\mathbb{R}.
$$

Substitute $x=3+t$, $y=2t$, $z=2t$ into $x+2y+2z=4$:

$$
(3+t) + 2(2t) + 2(2t) = 4 \implies 3 + t + 4t + 4t = 4 \implies 3 + 9t = 4 \implies 9t = 1 \implies t = \frac{1}{9}.
$$

Substitute $t=\frac{1}{9}$ into the parametric equation to find $Q$:

$$
Q = \left(3+\frac{1}{9},\; 2\cdot\frac{1}{9},\; 2\cdot\frac{1}{9}\right) = \left(\frac{28}{9},\,\frac{2}{9},\,\frac{2}{9}\right).
$$

*(Check that $Q\in\Pi$: $\frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = \frac{28+4+4}{9} = \frac{36}{9} = 4$.)*

### 2. Distance from $P$ to the Plane

Compute the displacement vector $\overrightarrow{PQ} = Q - P$:

$$
\overrightarrow{PQ} = \left(\frac{28}{9}-3,\; \frac{2}{9}-0,\; \frac{2}{9}-0\right) = \left(\frac{1}{9},\,\frac{2}{9},\,\frac{2}{9}\right) = \frac{1}{9}(1,2,2).
$$

The distance is the length of $\overrightarrow{PQ}$:

$$
d = \|\overrightarrow{PQ}\| = \frac{1}{9}\sqrt{1^2+2^2+2^2} = \frac{1}{9}\sqrt{1+4+4} = \frac{1}{9}\cdot 3 = \frac{1}{3}.
$$

*(Independent verification via the point-to-plane distance formula: $\frac{|1(3)+2(0)+2(0)-4|}{\sqrt{1^2+2^2+2^2}} = \frac{|-1|}{3} = \frac{1}{3}$.)*

### 3. Perpendicularity Check

To confirm that the segment $PQ$ is perpendicular to $\Pi$, verify that $\overrightarrow{PQ}$ is parallel to the plane's normal vector $n=(1,2,2)$:

$$
\overrightarrow{PQ} = \left(\frac{1}{9},\,\frac{2}{9},\,\frac{2}{9}\right) = \frac{1}{9}(1,2,2) = \frac{1}{9}n.
$$

Because $\overrightarrow{PQ}$ is a nonzero scalar multiple of $n$, it has the same direction line as the normal vector, so for any vector $w$ lying in the plane ($n\cdot w = 0$),

$$
\overrightarrow{PQ}\cdot w = \frac{1}{9}(n\cdot w) = 0.
$$

Hence the segment $PQ$ is perpendicular to the plane.

