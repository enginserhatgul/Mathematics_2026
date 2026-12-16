## Question

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

### 1. Computing the Three Quantities at $x=2$

For $f$ to be continuous at $x=2$, the left-hand limit, right-hand limit, and function value must all exist and be equal.

1. **Left-hand limit ($x\to 2^-$):** For $x < 2$, $f(x) = ax + 1$:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^-}(ax+1) = 2a + 1.
$$

2. **Right-hand limit ($x\to 2^+$):** For $x > 2$, $f(x) = x^2 - 1$:

$$
\lim_{x\to 2^+} f(x) = \lim_{x\to 2^+}(x^2-1) = 2^2 - 1 = 3.
$$

3. **Function value at $x=2$:** Using the branch $x \ge 2$:

$$
f(2) = 2^2 - 1 = 3.
$$

### 2. Continuity Condition and Solving for $a$

Continuity at $x=2$ requires

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2).
$$

Notice that $\lim_{x\to 2^+} f(x) = f(2) = 3$ already holds. Equating the left-hand limit to $3$ gives

$$
2a + 1 = 3 \implies 2a = 2 \implies a = 1.
$$

### 3. Verification

With $a = 1$, the left branch is $x + 1$, giving $\lim_{x\to 2^-} f(x) = 2 + 1 = 3$, which matches $\lim_{x\to 2^+} f(x) = 3$ and $f(2) = 3$. Hence $f$ is continuous at $x=2$ (and everywhere on $\mathbb{R}$) if and only if $a=1$.

