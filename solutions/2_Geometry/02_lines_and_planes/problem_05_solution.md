## Question

Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

### 1. Checking for Parallelism

Read the direction vectors from the parametric forms:

$$
v_1 = (1,\,2,\,1), \qquad v_2 = (0,\,1,\,-1).
$$

Two lines are parallel if and only if their direction vectors are scalar multiples of one another ($v_1 = \lambda v_2$ for some $\lambda\in\mathbb{R}$). Here, the first component of $v_2$ is $0$ whereas the first component of $v_1$ is $1$, so no scalar $\lambda$ satisfies $1 = \lambda\cdot 0$. Hence $v_1$ and $v_2$ are not proportional, meaning $L_1$ and $L_2$ are **not parallel** (and not coincident).

### 2. Checking for Intersection

If $L_1$ and $L_2$ intersect, there must exist parameters $t,s\in\mathbb{R}$ producing the same point $(x,y,z)$:

$$
\begin{cases}
1 + t = 2, \\
1 + 2t = s, \\
t = 1 - s.
\end{cases}
$$

From the first equation:

$$
t = 2 - 1 = 1.
$$

Substituting $t=1$ into the second equation gives:

$$
s = 1 + 2(1) = 3.
$$

Substitute both $t=1$ and $s=3$ into the third equation to test consistency:

$$
\mathrm{LHS} = t = 1, \qquad \mathrm{RHS} = 1 - s = 1 - 3 = -2.
$$

Since $1 \neq -2$, the system is inconsistent and has **no solution**. Therefore, $L_1$ and $L_2$ **do not intersect**.

### 3. Classification and Justification

Because the lines $L_1$ and $L_2$ neither intersect nor have parallel direction vectors (they do not lie in a common plane), they are **skew lines**.

