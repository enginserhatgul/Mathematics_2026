## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

### 1. Decomposition into Layers

Label the intermediate variables along the composition chain:

$$
x \xrightarrow{u = x^2} u \xrightarrow{v = \sin u} v \xrightarrow{y = e^v} y.
$$

Explicitly:

- Innermost layer: $u(x) = x^2$, with $\frac{du}{dx} = 2x$.
- Middle layer: $v(u) = \sin u$, with $\frac{dv}{du} = \cos u$.
- Outermost layer: $y(v) = e^v$, with $\frac{dy}{dv} = e^v$.

### 2. Why Differentiation Moves in Reverse Order (Outside-In)

Evaluating $f(x)$ works inside-out: square $x$, take $\sin$, then exponentiate. When differentiating $y(v(u(x)))$, however, the derivative measures the sensitivity of the **final output** $y$ to $x$. By the multi-step chain rule:

$$
\frac{dy}{dx} = \frac{dy}{dv}\cdot\frac{dv}{du}\cdot\frac{du}{dx}.
$$

One first peels off the outermost operation $y(v)=e^v$ (holding its inner argument $v=\sin(x^2)$ intact) to multiply by $\frac{dv}{dx}$; then peels off $v(u)=\sin u$ (holding $u=x^2$ intact) to multiply by $\frac{du}{dx}$; and finally differentiates the innermost layer $u=x^2$.

### 3. Computing the Derivative

Multiply the three layer derivatives and substitute back $v=\sin(x^2)$ and $u=x^2$:

$$
\begin{aligned}
f'(x) &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\
      &= 2x\cos(x^2)e^{\sin(x^2)}.
\end{aligned}
$$

