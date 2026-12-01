## Question

For

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

### 1. Dot Product of Direction and Normal Vectors

From the equations of $L$ and $\Pi$, identify the line's base point $P_0$, its direction vector $v$, and the plane's normal vector $n$:

$$
P_0 = (1,\,1,\,0), \qquad v = (1,\,-1,\,0), \qquad n = (1,\,1,\,1).
$$

Compute $v\cdot n$:

$$
v\cdot n = 1\cdot 1 + (-1)\cdot 1 + 0\cdot 1 = 1 - 1 + 0 = 0.
$$

Because $v\cdot n = 0$, the direction vector $v$ is orthogonal to the normal $n$, meaning the line $L$ runs parallel to the plane $\Pi$. Thus $L$ either lies entirely in $\Pi$ or has no points in common with $\Pi$.

### 2. Testing the Base Point $P_0$ in $\Pi$

Substitute $P_0=(1,1,0)$ into the plane equation $x+y+z=2$:

$$
1 + 1 + 0 = 2.
$$

Since $P_0$ satisfies the plane equation and $v$ is parallel to the plane, every point $(1+t,\,1-t,\,0)$ on $L$ satisfies

$$
(1+t) + (1-t) + 0 = 2
$$

for all $t\in\mathbb{R}$. Therefore, **the line $L$ lies entirely in the plane $\Pi$**.

### 3. Role of the Dot Product $v\cdot n$

Substituting $X(t)=P_0+tv$ into $n\cdot X = d$ gives $(v\cdot n)t = d - n\cdot P_0$:

- If $v\cdot n \neq 0$, the line is not parallel to the plane and crosses it at a **single unique point** ($t = \frac{d-n\cdot P_0}{v\cdot n}$).
- If $v\cdot n = 0$, the direction vector lies parallel to the plane, so the line can never cross it transversely; checking one point $P_0$ then distinguishes whether $L$ is strictly parallel to $\Pi$ or completely contained in $\Pi$.

