## Question

For $u=(1,2,0)$ and $v=(0,1,3)$ compute $u\times v$. Use dot products to check perpendicularity to both vectors, compute $v\times u$, and compare the results.

## Solution

### 1. Computing $u\times v$

Using the determinant expansion for $u=(u_1,u_2,u_3)=(1,2,0)$ and $v=(v_1,v_2,v_3)=(0,1,3)$:

$$
\begin{aligned}
u\times v &= (u_2 v_3 - u_3 v_2,\; u_3 v_1 - u_1 v_3,\; u_1 v_2 - u_2 v_1) \\
          &= (2\cdot 3 - 0\cdot 1,\; 0\cdot 0 - 1\cdot 3,\; 1\cdot 1 - 2\cdot 0) \\
          &= (6,\,-3,\,1).
\end{aligned}
$$

### 2. Perpendicularity Checks

Compute the dot products of $u\times v = (6,-3,1)$ with both $u$ and $v$:

$$
\begin{aligned}
(u\times v)\cdot u &= 6\cdot 1 + (-3)\cdot 2 + 1\cdot 0 = 6 - 6 + 0 = 0, \\
(u\times v)\cdot v &= 6\cdot 0 + (-3)\cdot 1 + 1\cdot 3 = 0 - 3 + 3 = 0.
\end{aligned}
$$

Both dot products equal $0$, confirming that $u\times v$ is perpendicular to both $u$ and $v$.

### 3. Computing $v\times u$ and Comparing

Compute $v\times u$ directly by swapping the roles of $u$ and $v$:

$$
\begin{aligned}
v\times u &= (1\cdot 0 - 3\cdot 2,\; 3\cdot 1 - 0\cdot 0,\; 0\cdot 2 - 1\cdot 1) \\
          &= (-6,\,3,\,-1).
\end{aligned}
$$

Comparing the two results gives

$$
v\times u = (-6,\,3,\,-1) = -(6,\,-3,\,1) = -(u\times v).
$$

Thus the cross product is **anti-commutative**: reversing the order of the factors preserves the magnitude and perpendicular line of action, while reversing the orientation (pointing in the opposite direction according to the right-hand rule).
