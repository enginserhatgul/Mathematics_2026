## Question

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

### 1. Geometry of the Plane $z=0$

The plane $\Pi: z=0$ is the $xy$-plane. Written in the form $0x+0y+1z=0$, its unit normal vector is

$$
n = (0,\,0,\,1).
$$

### 2. Analysis of the First Line ($v_1 = (2,1,-1)$)

The parametric equation of the first line is

$$
L_1: (x,y,z) = (0,0,1) + t(2,1,-1) = (2t,\,t,\,1-t), \qquad t\in\mathbb{R}.
$$

Check the dot product of $v_1$ with the normal $n$:

$$
v_1\cdot n = 2\cdot 0 + 1\cdot 0 + (-1)\cdot 1 = -1 \neq 0.
$$

Since $v_1\cdot n \neq 0$, the line $L_1$ is not parallel to $z=0$ and **intersects the plane at a single point**.

To find the intersection point, substitute $z = 1 - t$ into $z = 0$:

$$
1 - t = 0 \implies t = 1.
$$

Evaluating $L_1$ at $t=1$ gives the intersection point:

$$
(2\cdot 1,\,1,\,1-1) = (2,\,1,\,0).
$$

*(Check: $z=0$ holds at $(2,1,0)$, and $(2,1,0)-(0,0,1)=(2,1,-1)=v_1$.)*

### 3. Analysis of the Second Line ($v_2 = (2,1,0)$)

The second line has equation

$$
L_2: (x,y,z) = (0,0,1) + t(2,1,0) = (2t,\,t,\,1), \qquad t\in\mathbb{R}.
$$

Its position relative to $z=0$ is recognized immediately **without solving an equation**:

- The direction vector $v_2 = (2,1,0)$ has $z$-component equal to $0$ (equivalently, $v_2\cdot n = 0$). Moving along $v_2$ changes only $x$ and $y$, leaving $z$ constant, so $v_2$ is parallel to the $xy$-plane ($z=0$).
- The starting point $P=(0,0,1)$ has $z=1 \neq 0$, so $P$ does not lie in $z=0$.

Therefore, every point on $L_2$ remains at height $z=1$, and $L_2$ is **strictly parallel** to the plane $z=0$ (no points in common).

