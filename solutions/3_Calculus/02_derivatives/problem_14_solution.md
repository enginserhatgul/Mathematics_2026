## Question

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

### 1. Continuity at $x=0$

Compare the one-sided limits and the function value at $x=0$:

- Function value: $f(0) = 0^2 = 0$.
- Right-hand limit: $\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+} x^2 = 0$.
- Left-hand limit: $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^-} (ax) = 0$ for every $a\in\mathbb{R}$.

Since $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^+} f(x) = f(0) = 0$ regardless of $a$, the function $f$ is **continuous at $x=0$ for all $a\in\mathbb{R}$**.

### 2. One-Sided Derivatives at $x=0$

Use the difference quotient definition for $h\to 0^+$ and $h\to 0^-$:

- **Right-hand derivative:**

$$
f'_+(0) = \lim_{h\to 0^+}\frac{f(0+h)-f(0)}{h} = \lim_{h\to 0^+}\frac{h^2 - 0}{h} = \lim_{h\to 0^+} h = 0.
$$

- **Left-hand derivative:**

$$
f'_-(0) = \lim_{h\to 0^-}\frac{f(0+h)-f(0)}{h} = \lim_{h\to 0^-}\frac{ah - 0}{h} = \lim_{h\to 0^-} a = a.
$$

Both one-sided derivatives **exist for all $a\in\mathbb{R}$**, and they **agree** ($f'_-(0) = f'_+(0)$) if and only if

$$
a = 0.
$$

### 3. Differentiability and Why Continuity Alone Is Insufficient

A function is differentiable at $x=0$ if and only if the two-sided limit of the difference quotient exists, which holds precisely when $f'_-(0) = f'_+(0)$. Therefore, $f$ is **differentiable at $x=0$ only for $a = 0$** (in which case $f'(0) = 0$).

**Why continuity alone is not sufficient:** Continuity requires only that the left and right branches meet at the same point $(0,0)$ without a break or jump (which holds for every $a$). Differentiability additionally requires that the two branches meet **smoothly with the same slope** so that a single well-defined tangent line exists. Whenever $a \neq 0$, the graph enters $(0,0)$ from the left with slope $a\neq 0$ and leaves to the right with slope $0$, creating a sharp corner at the origin.

