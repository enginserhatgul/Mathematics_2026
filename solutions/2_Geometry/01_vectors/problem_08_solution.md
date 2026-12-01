## Question

Check whether $w=(5,1)$ can be written as

$$
w=au+bv,
$$

where $u=(1,1)$ and $v=(2,-1)$. If so, find $a,b$, reconstruct $w$ from them, and explain the geometric meaning of the existence of such coefficients.

## Solution

### 1. Setting Up the System

Substitute $u=(1,1)$, $v=(2,-1)$, and $w=(5,1)$ into $au+bv=w$:

$$
a(1,1) + b(2,-1) = (a+2b,\,a-b) = (5,1).
$$

Equating corresponding coordinates gives the system

$$
\begin{cases}
a + 2b = 5, \\
a - b = 1.
\end{cases}
$$

### 2. Solving for $a$ and $b$

Subtract the second equation from the first to eliminate $a$:

$$
(a+2b) - (a-b) = 5 - 1 \implies 3b = 4 \implies b = \frac{4}{3}.
$$

Substitute $b=\frac{4}{3}$ into $a - b = 1$:

$$
a = 1 + \frac{4}{3} = \frac{7}{3}.
$$

Thus $w$ can indeed be written as a linear combination of $u$ and $v$, with $a = \frac{7}{3}$ and $b = \frac{4}{3}$.

### 3. Reconstruction Check

Evaluate $\frac{7}{3}u + \frac{4}{3}v$:

$$
\frac{7}{3}(1,1) + \frac{4}{3}(2,-1) = \left(\frac{7}{3}+\frac{8}{3},\,\frac{7}{3}-\frac{4}{3}\right) = \left(\frac{15}{3},\,\frac{3}{3}\right) = (5,1) = w.
$$

### 4. Geometric Meaning

Because $u=(1,1)$ and $v=(2,-1)$ are not parallel, they span the entire plane $\mathbb{R}^2$ and form a basis for it. The unique existence of $(a,b)=\left(\frac{7}{3},\frac{4}{3}\right)$ means that any target point/vector $w$ in the plane can be reached uniquely by moving $\frac{7}{3}$ units along direction $u$ and then $\frac{4}{3}$ units along direction $v$ (forming a parallelogram in skewed coordinates).
