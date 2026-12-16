## Question

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

### 1. Forming and Simplifying the Difference Quotient

For $f(x) = x^2$ and $h \neq 0$:

$$
f(x+h) - f(x) = (x+h)^2 - x^2 = (x^2 + 2xh + h^2) - x^2 = 2xh + h^2.
$$

Divide by $h$ (valid since $h \neq 0$ in the limit process):

$$
\frac{f(x+h)-f(x)}{h} = \frac{2xh + h^2}{h} = \frac{h(2x+h)}{h} = 2x + h.
$$

### 2. Taking the Limit as $h\to 0$

Now apply the definition of the derivative:

$$
f'(x) = \lim_{h\to 0}\frac{f(x+h)-f(x)}{h} = \lim_{h\to 0}(2x + h) = 2x + 0 = 2x.
$$

### 3. Comparison with the Power Rule and Role of the Limit

- **Comparison with the power rule:** The power rule gives $\frac{d}{dx}(x^2) = 2x^{2-1} = 2x$, which agrees identically with the result obtained from the definition.
- **Where the limit is used:** Algebra alone simplifies the difference quotient to $2x + h$ for $h\neq 0$ (the slope of the secant line through $(x,x^2)$ and $(x+h,(x+h)^2)$). The limit $\lim_{h\to 0}$ is the crucial analytical step that sends the secant increment $h$ to $0$ without dividing by $0$, discarding the $h$ term and yielding the instantaneous slope $2x$ of the tangent line.

