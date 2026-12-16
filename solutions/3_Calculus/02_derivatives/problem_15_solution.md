## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

### 1. Chosen Function, Point, and Exact Derivative

Choose $f(x) = x^2 - 3x + 1$ at $x_0 = 2$ (from Problem 10).

First compute $f(2)$ and the exact derivative $f'(2)$:

$$
\begin{aligned}
f(2) &= 2^2 - 3(2) + 1 = 4 - 6 + 1 = -1, \\
f'(x) &= 2x - 3 \implies f'(2) = 2(2) - 3 = 1.
\end{aligned}
$$

### 2. Difference Quotients for $h = 1$, $0.1$, and $0.01$

Evaluate $Q(h) = \frac{f(2+h)-f(2)}{h}$:

- **For $h = 1$:**

$$
f(3) = 3^2 - 3(3) + 1 = 1 \implies Q(1) = \frac{1 - (-1)}{1} = \frac{2}{1} = 2.
$$

- **For $h = 0.1$:**

$$
f(2.1) = (2.1)^2 - 3(2.1) + 1 = 4.41 - 6.3 + 1 = -0.89 \implies Q(0.1) = \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1.
$$

- **For $h = 0.01$:**

$$
f(2.01) = (2.01)^2 - 3(2.01) + 1 = 4.0401 - 6.03 + 1 = -0.9899 \implies Q(0.01) = \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01.
$$

### 3. Comparison and Distinction Between Observation and Limit Proof

| $h$ | Secant Slope $\frac{f(2+h)-f(2)}{h}$ | Deviation from $f'(2)=1$ |
| :--- | :--- | :--- |
| $1$ | $2$ | $+1$ |
| $0.1$ | $1.1$ | $+0.1$ |
| $0.01$ | $1.01$ | $+0.01$ |

As $h$ shrinks toward $0$, the secant slopes $2$, $1.1$, $1.01$ approach the exact tangent slope $f'(2) = 1$, which is completely consistent with the definition $f'(2) = \lim_{h\to 0}\frac{f(2+h)-f(2)}{h}$.

However, checking three positive step sizes $h=1, 0.1, 0.01$ **does not prove** that the limit exists:
1. It tests only three discrete positive $h$ values and omits negative $h < 0$ (where a corner could produce a different left-hand slope).
2. A function could oscillate or deviate for smaller $|h| < 0.01$.
3. Only the general algebraic identity $\frac{f(2+h)-f(2)}{h} = \frac{h+h^2}{h} = 1 + h$ (for all $h\neq 0$) followed by $\lim_{h\to 0}(1+h)=1$ proves rigorously that the limit exists for all $h\to 0$ from both sides.

