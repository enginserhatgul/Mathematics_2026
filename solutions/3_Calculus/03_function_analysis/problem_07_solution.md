## Question

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x)=\sin x+\cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

## Solution

### 1. Derivative and Critical Points in $[0, 2\pi]$

Compute the derivative of $f(x) = \sin x + \cos x$:

$$
f'(x) = \cos x - \sin x.
$$

Set $f'(x) = 0$:

$$
\cos x - \sin x = 0 \implies \sin x = \cos x.
$$

Since $\cos x \neq 0$ at any solution (if $\cos x = 0$, then $\sin x = \pm 1 \neq 0$), dividing by $\cos x$ gives $\tan x = 1$. Inside $(0, 2\pi)$, the solutions are

$$
x_1 = \frac{\pi}{4}, \qquad x_2 = \frac{5\pi}{4}.
$$

### 2. Intervals of Monotonicity

Partition $[0, 2\pi]$ at $x_1 = \frac{\pi}{4}$ and $x_2 = \frac{5\pi}{4}$ and test the sign of $f'(x) = \cos x - \sin x$:

- **On $\left[0, \frac{\pi}{4}\right)$:** At $x = 0$, $f'(0) = 1 - 0 = 1 > 0$. Thus $f$ is **strictly increasing** on $\left[0, \frac{\pi}{4}\right]$.
- **On $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$:** At $x = \frac{\pi}{2}$, $f'\left(\frac{\pi}{2}\right) = 0 - 1 = -1 < 0$. Thus $f$ is **strictly decreasing** on $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$.
- **On $\left(\frac{5\pi}{4}, 2\pi\right]$:** At $x = \frac{3\pi}{2}$, $f'\left(\frac{3\pi}{2}\right) = 0 - (-1) = 1 > 0$. Thus $f$ is **strictly increasing** on $\left[\frac{5\pi}{4}, 2\pi\right]$.

### 3. Comparing Values at Critical Points and Endpoints

Evaluate $f(x) = \sin x + \cos x$ at all critical points and both endpoints:

- **Left endpoint ($x = 0$):** $f(0) = \sin 0 + \cos 0 = 0 + 1 = 1$.
- **First critical point ($x = \frac{\pi}{4}$):** $f\left(\frac{\pi}{4}\right) = \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.414$.
- **Second critical point ($x = \frac{5\pi}{4}$):** $f\left(\frac{5\pi}{4}\right) = -\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2} = -\sqrt{2} \approx -1.414$.
- **Right endpoint ($x = 2\pi$):** $f(2\pi) = \sin(2\pi) + \cos(2\pi) = 0 + 1 = 1$.

### 4. Classification of Extrema on $[0, 2\pi]$

Comparing $-\sqrt{2} < 1 < \sqrt{2}$ and using the monotonicity chart:

- **Global maximum:** $\sqrt{2}$ at $x = \frac{\pi}{4}$ (also a local maximum).
- **Global minimum:** $-\sqrt{2}$ at $x = \frac{5\pi}{4}$ (also a local minimum).
- **Endpoint local extrema:** Because $f$ increases immediately to the right of $x=0$, $(0,1)$ is a **local minimum** on $[0,2\pi]$; because $f$ increases into $x=2\pi$, $(2\pi, 1)$ is a **local maximum** on $[0,2\pi]$ (neither endpoint value is global).

