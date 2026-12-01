## Question

Given

$$
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

### 1. Normal Vectors and Parallelism Test

Read the normal vectors directly from the coefficients of $x,y,z$ in each plane equation:

$$
n_1 = (1,\,1,\,1), \qquad n_2 = (1,\,-1,\,0).
$$

Two planes are parallel if and only if their normal vectors are proportional ($n_1 = \lambda n_2$). Comparing the third components ($1$ versus $0$) shows immediately that no scalar $\lambda$ satisfies $1 = \lambda\cdot 0$ (also the first two components give conflicting ratios $1/1=1$ and $1/(-1)=-1$). Hence the planes $\Pi_1$ and $\Pi_2$ are **not parallel**; they intersect along a line.

### 2. Angle Between the Planes

The acute angle $\theta \in \left[0,\frac{\pi}{2}\right]$ between two planes is determined by the angle between their normal vectors:

$$
\cos\theta = \frac{|n_1\cdot n_2|}{\|n_1\|\,\|n_2\|}.
$$

Compute the dot product $n_1\cdot n_2$:

$$
n_1\cdot n_2 = 1\cdot 1 + 1\cdot(-1) + 1\cdot 0 = 1 - 1 + 0 = 0.
$$

Since $n_1\cdot n_2 = 0$ (and $\|n_1\|=\sqrt{3}\neq 0$, $\|n_2\|=\sqrt{2}\neq 0$), we obtain

$$
\cos\theta = 0 \implies \theta = \frac{\pi}{2}\;\mathrm{rad} = 90^\circ.
$$

Thus the planes $\Pi_1$ and $\Pi_2$ are **perpendicular**.

### 3. Why Normal Vectors Alone Suffice

A normal vector stands at $90^\circ$ to every direction inside its plane, so rotating a plane rotates its normal by the exact same angle. In a cross-section perpendicular to the line of intersection of $\Pi_1$ and $\Pi_2$, the two planes appear as two lines and their normal vectors appear as lines rotated by $90^\circ$ from each; consequently, the dihedral angle between the planes equals the angle between $n_1$ and $n_2$ (taking $|n_1\cdot n_2|$ selects the acute angle in $[0,\pi/2]$). The constant terms ($1$ and $2$) only shift the planes without changing their angle.

