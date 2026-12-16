## Question

For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

## Solution

### 1. Computing and Simplifying the Derivative

Apply the sum rule, differentiating $x\sin x$ with the product rule and $\cos x$ directly:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}(x\sin x) + \frac{d}{dx}(\cos x) \\
      &= \bigl(1\cdot\sin x + x\cdot\cos x\bigr) - \sin x \\
      &= \sin x + x\cos x - \sin x \\
      &= x\cos x.
\end{aligned}
$$

### 2. Computing $f'(0)$ and Interpreting the Tangent Line

Evaluate $f'(x) = x\cos x$ at $x=0$:

$$
f'(0) = 0\cdot\cos(0) = 0\cdot 1 = 0.
$$

At the point $(0, f(0)) = (0, 0\cdot\sin 0 + \cos 0) = (0, 1)$, the slope of the tangent line is $0$. Therefore, the tangent line to the graph at $(0,1)$ is **horizontal** (specifically, the horizontal line $y = 1$).

