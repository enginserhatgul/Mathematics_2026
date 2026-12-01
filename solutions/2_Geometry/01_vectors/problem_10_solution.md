## Question

The points $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$ form a triangle. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$, compute the area of the parallelogram using the cross product, and then find the area of the triangle. Explain the factor $\frac{1}{2}$.

## Solution

### 1. Side Vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Construct the two side vectors originating at $A=(0,0,0)$:

$$
\begin{aligned}
\overrightarrow{AB} &= B - A = (2-0,\,1-0,\,0-0) = (2,\,1,\,0), \\
\overrightarrow{AC} &= C - A = (1-0,\,3-0,\,2-0) = (1,\,3,\,2).
\end{aligned}
$$

### 2. Cross Product and Area of the Parallelogram

Compute $\overrightarrow{AB}\times\overrightarrow{AC}$:

$$
\begin{aligned}
\overrightarrow{AB}\times\overrightarrow{AC}
&= (1\cdot 2 - 0\cdot 3,\; 0\cdot 1 - 2\cdot 2,\; 2\cdot 3 - 1\cdot 1) \\
&= (2,\,-4,\,5).
\end{aligned}
$$

The area of the parallelogram spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$ equals the magnitude of their cross product:

$$
\mathrm{Area}_{\mathrm{parallelogram}} = \|\overrightarrow{AB}\times\overrightarrow{AC}\| = \sqrt{2^2+(-4)^2+5^2} = \sqrt{4+16+25} = \sqrt{45} = 3\sqrt{5}.
$$

### 3. Area of the Triangle and Explanation of $\frac{1}{2}$

The area of triangle $\triangle ABC$ is half the area of the parallelogram:

$$
\mathrm{Area}_{\triangle ABC} = \frac{1}{2}\|\overrightarrow{AB}\times\overrightarrow{AC}\| = \frac{1}{2}(3\sqrt{5}) = \frac{3\sqrt{5}}{2}.
$$

**Why the factor $\frac{1}{2}$ appears:** Completing the sides $\overrightarrow{AB}$ and $\overrightarrow{AC}$ into a parallelogram adds a fourth vertex $D$ such that $\overrightarrow{BD}=\overrightarrow{AC}$ and $\overrightarrow{CD}=\overrightarrow{AB}$. The diagonal segment $BC$ divides the parallelogram $ABDC$ into two congruent triangles, $\triangle ABC$ and $\triangle DCB$, each occupying exactly half of the parallelogram's area.
