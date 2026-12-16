## Question

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Solution

### 1. Computing the Derivative Using the Product Rule

Here $f(x) = u(x)v(x)$ is a product of two nonconstant functions:

$$
u(x) = x^2 + 1, \qquad v(x) = e^x.
$$

Their individual derivatives are $u'(x) = 2x$ and $v'(x) = e^x$. Applying the product rule $(uv)' = u'v + uv'$:

$$
\begin{aligned}
f'(x) &= u'(x)v(x) + u(x)v'(x) \\
      &= (2x)e^x + (x^2+1)e^x \\
      &= (x^2 + 2x + 1)e^x \\
      &= (x + 1)^2 e^x.
\end{aligned}
$$

### 2. Comparison with the Incorrect Formula and Explanation

Comparing the true derivative $f'(x) = (2x)e^x + (x^2+1)e^x$ with the incorrect guess $(2x)e^x$ reveals that the missing term is

$$
(x^2 + 1)e^x.
$$

The incorrect guess differentiates only the first factor $x^2+1$ while treating $e^x$ as if it were a constant. Because **both** factors depend on $x$, changing $x$ changes $(x^2+1)$ and also changes $e^x$, so the total rate of change must include both $u'(x)v(x)$ and $u(x)v'(x)$. *(Quick check at $x=0$: the true slope is $f'(0) = (0+1)^2 e^0 = 1$, whereas the incorrect formula would predict $0$.)*

