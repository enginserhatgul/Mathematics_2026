## Question

The points are $A=(1,2,3)$ and $B=(4,-2,6)$.

1. Construct $\overrightarrow{AB}$.
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

## Solution

### 1. Construction of $\overrightarrow{AB}$

The displacement vector from initial point $A=(x_A,y_A,z_A)$ to terminal point $B=(x_B,y_B,z_B)$ is obtained by subtracting the coordinates of $A$ from those of $B$:

$$
\overrightarrow{AB} = B - A = (4-1,\,-2-2,\,6-3) = (3,\,-4,\,3).
$$

### 2. Length of $\overrightarrow{AB}$

The Euclidean norm (length) of a vector $w=(w_1,w_2,w_3)$ is $\|w\|=\sqrt{w_1^2+w_2^2+w_3^2}$:

$$
\|\overrightarrow{AB}\| = \sqrt{3^2+(-4)^2+3^2} = \sqrt{9+16+9} = \sqrt{34}.
$$

### 3. Distance via the Coordinate Formula

The Euclidean distance formula between $A=(x_A,y_A,z_A)$ and $B=(x_B,y_B,z_B)$ is

$$
\begin{aligned}
d(A,B) &= \sqrt{(x_B-x_A)^2+(y_B-y_A)^2+(z_B-z_A)^2} \\
       &= \sqrt{(4-1)^2+(-2-2)^2+(6-3)^2} \\
       &= \sqrt{3^2+(-4)^2+3^2} \\
       &= \sqrt{34}.
\end{aligned}
$$

### 4. Why Both Calculations Agree

The coordinate differences $x_B-x_A$, $y_B-y_A$, and $z_B-z_A$ inside the distance formula are precisely the components of the displacement vector $\overrightarrow{AB}=B-A$. Consequently, $d(A,B)=\|\overrightarrow{AB}\|$ by definition: the distance between two points in Euclidean space is the length of the vector connecting them.
