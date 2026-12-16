## Question

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Solution

### 1. Computing the Derivative

Differentiate the two exponential terms separately:

- For $e^{2x-3}$, apply the chain rule with outer function $e^u$ and inner function $u(x) = 2x - 3$ ($u'(x) = 2$):

$$
\frac{d}{dx}\left(e^{2x-3}\right) = e^{2x-3}\cdot\frac{d}{dx}(2x-3) = 2e^{2x-3}.
$$

- For $5^x$, apply the general exponential rule $\frac{d}{dx}(a^x) = a^x\ln a$ (equivalently, write $5^x = e^{x\ln 5}$ and apply the chain rule):

$$
\frac{d}{dx}\left(5^x\right) = \frac{d}{dx}\left(e^{x\ln 5}\right) = e^{x\ln 5}\cdot\ln 5 = 5^x\ln 5.
$$

Adding both derivatives gives:

$$
f'(x) = 2e^{2x-3} + 5^x\ln 5.
$$

### 2. Origin of the Factors $2$ and $\ln 5$

- **Why $2$ appears in the first term:** By the chain rule, differentiating the composite exponent $2x-3$ multiplies $e^{2x-3}$ by the inner derivative $\frac{d}{dx}(2x-3) = 2$, reflecting the fact that $2x-3$ increases twice as fast as $x$.
- **Why $\ln 5$ appears in the second term:** Only the natural exponential $e^x$ satisfies $\frac{d}{dx}(e^x) = e^x$ with proportionality constant $1$. To differentiate base $5$, converting $5^x = e^{(\ln 5)x}$ rescales the exponent by $\ln 5$, so the chain rule brings down the constant conversion factor $\ln 5$.

