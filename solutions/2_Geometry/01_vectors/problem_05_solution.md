## Question

Given $u=(1,1,0)$ and $v=(1,0,1)$:

1. Use the sign of $u\cdot v$ to predict the type of angle.
2. Compute the angle.
3. Compare the result with the prediction.

## Solution

### 1. Qualitative Prediction from the Sign of $u\cdot v$

Compute the dot product:

$$
u\cdot v = 1\cdot 1 + 1\cdot 0 + 0\cdot 1 = 1.
$$

Since $u\cdot v = \|u\|\,\|v\|\cos\theta$ and $\|u\|,\|v\| > 0$, a positive dot product implies $\cos\theta > 0$. Because the angle $\theta$ between two vectors lies in $[0,\pi]$, $\cos\theta > 0$ predicts that the angle is **acute** ($0 \le \theta < \frac{\pi}{2}$).

### 2. Exact Computation of the Angle

Compute the lengths of both vectors:

$$
\begin{aligned}
\|u\| &= \sqrt{1^2+1^2+0^2} = \sqrt{2}, \\
\|v\| &= \sqrt{1^2+0^2+1^2} = \sqrt{2}.
\end{aligned}
$$

Substitute into the cosine formula:

$$
\cos\theta = \frac{u\cdot v}{\|u\|\,\|v\|} = \frac{1}{\sqrt{2}\cdot\sqrt{2}} = \frac{1}{2}.
$$

Since $\theta\in[0,\pi]$,

$$
\theta = \arccos\left(\frac{1}{2}\right) = \frac{\pi}{3}\;\mathrm{rad} = 60^\circ.
$$

### 3. Comparison with the Prediction

The computed angle $\theta = \frac{\pi}{3} = 60^\circ$ satisfies $0^\circ < 60^\circ < 90^\circ$, so it is acute. This confirms the qualitative prediction obtained solely from the sign of $u\cdot v$.
