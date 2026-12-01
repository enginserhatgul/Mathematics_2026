## Question

Given

$$
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3).
$$

For each pair, compute

$$
\frac{u\cdot v}{\|u\|\,\|v\|}.
$$

Order the pairs by increasing angle between the vectors. Explain why for $a$ and $b$ the value is $1$ even though the vectors have different lengths.

## Solution

### 1. Vector Lengths

First compute the Euclidean norm of each vector:

$$
\begin{aligned}
\|a\| &= \sqrt{1^2+2^2+1^2} = \sqrt{1+4+1} = \sqrt{6}, \\
\|b\| &= \sqrt{2^2+4^2+2^2} = \sqrt{4+16+4} = \sqrt{24} = 2\sqrt{6}, \\
\|c\| &= \sqrt{2^2+0^2+3^2} = \sqrt{4+0+9} = \sqrt{13}.
\end{aligned}
$$

### 2. Cosine Values for All Three Pairs

**Pair $(a,b)$:**

$$
\begin{aligned}
a\cdot b &= 1\cdot 2 + 2\cdot 4 + 1\cdot 2 = 2 + 8 + 2 = 12, \\
\cos\theta_{ab} &= \frac{a\cdot b}{\|a\|\,\|b\|} = \frac{12}{\sqrt{6}\cdot 2\sqrt{6}} = \frac{12}{12} = 1.
\end{aligned}
$$

**Pair $(a,c)$:**

$$
\begin{aligned}
a\cdot c &= 1\cdot 2 + 2\cdot 0 + 1\cdot 3 = 2 + 0 + 3 = 5, \\
\cos\theta_{ac} &= \frac{a\cdot c}{\|a\|\,\|c\|} = \frac{5}{\sqrt{6}\cdot\sqrt{13}} = \frac{5}{\sqrt{78}}.
\end{aligned}
$$

**Pair $(b,c)$:**

$$
\begin{aligned}
b\cdot c &= 2\cdot 2 + 4\cdot 0 + 2\cdot 3 = 4 + 0 + 6 = 10, \\
\cos\theta_{bc} &= \frac{b\cdot c}{\|b\|\,\|c\|} = \frac{10}{2\sqrt{6}\cdot\sqrt{13}} = \frac{5}{\sqrt{78}}.
\end{aligned}
$$

### 3. Ordering by Increasing Angle

Notice that $\frac{5}{\sqrt{78}} < \frac{5}{\sqrt{25}} = 1$. Because $\cos\theta$ is strictly decreasing on $[0,\pi]$, larger cosine values correspond to smaller angles. Therefore:

- $\theta_{ab} = \arccos(1) = 0$,
- $\theta_{ac} = \theta_{bc} = \arccos\left(\frac{5}{\sqrt{78}}\right) > 0$.

Ordering the pairs from smallest angle to largest angle gives $(a,b)$ first (angle $0$), followed by the tie between $(a,c)$ and $(b,c)$:

$$
\theta_{ab} < \theta_{ac} = \theta_{bc}.
$$

### 4. Why the Value for $a$ and $b$ Equals $1$

Observing the coordinates shows $b = 2a$. Multiplying a vector by a positive scalar stretches its length ($\|b\| = 2\|a\|$) without changing its direction or orientation. Since the formula $\frac{u\cdot v}{\|u\|\,\|v\|} = \frac{u}{\|u\|}\cdot\frac{v}{\|v\|}$ normalizes both vectors to unit length before taking the dot product, length differences cancel out completely, leaving only the directional alignment ($\cos 0 = 1$).
