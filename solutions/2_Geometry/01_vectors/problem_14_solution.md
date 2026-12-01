## Question

Given a point $P=(4,1)$ and a line through the origin with direction $v=(1,2)$. Using projection, find the closest point on the line, the distance from $P$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

## Solution

### 1. Closest Point on the Line via Projection

Since the line passes through the origin $O=(0,0)$ with direction $v=(1,2)$, every point on the line is a scalar multiple $tv$. Identify the point $P=(4,1)$ with its position vector $p=\overrightarrow{OP}=(4,1)$.

Compute the required dot products:

$$
\begin{aligned}
p\cdot v &= 4\cdot 1 + 1\cdot 2 = 4 + 2 = 6, \\
v\cdot v &= 1^2 + 2^2 = 1 + 4 = 5.
\end{aligned}
$$

The closest point $Q$ on the line to $P$ is the orthogonal projection of $p$ onto $v$:

$$
Q = \mathrm{proj}_v\,p = \frac{p\cdot v}{v\cdot v}\,v = \frac{6}{5}(1,2) = \left(\frac{6}{5},\,\frac{12}{5}\right).
$$

### 2. Distance from $P$ to the Line

Form the error vector connecting the closest point $Q$ to $P$:

$$
\overrightarrow{QP} = P - Q = (4,1) - \left(\frac{6}{5},\,\frac{12}{5}\right) = \left(\frac{20-6}{5},\,\frac{5-12}{5}\right) = \left(\frac{14}{5},\,-\frac{7}{5}\right).
$$

The distance from $P$ to the line is the length of $\overrightarrow{QP}$:

$$
d = \|P - Q\| = \sqrt{\left(\frac{14}{5}\right)^2+\left(-\frac{7}{5}\right)^2} = \frac{\sqrt{196+49}}{5} = \frac{\sqrt{245}}{5} = \frac{7\sqrt{5}}{5} = \frac{7}{\sqrt{5}}.
$$

### 3. Perpendicularity Verification

Check the dot product between the displacement vector $P-Q$ and the line's direction vector $v=(1,2)$:

$$
(P-Q)\cdot v = \left(\frac{14}{5},\,-\frac{7}{5}\right)\cdot(1,2) = \frac{14}{5}\cdot 1 + \left(-\frac{7}{5}\right)\cdot 2 = \frac{14}{5} - \frac{14}{5} = 0.
$$

Because $(P-Q)\cdot v = 0$, the segment $QP$ is perpendicular to the line. By the Pythagorean theorem, for any other point $R$ on the line, $\|P-R\|^2 = \|P-Q\|^2 + \|Q-R\|^2 > \|P-Q\|^2$, which confirms geometrically that $Q$ minimizes the distance.
