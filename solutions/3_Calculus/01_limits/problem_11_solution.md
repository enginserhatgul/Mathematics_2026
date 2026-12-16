## Question

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

### 1. Factoring Out the Dominant Exponential Term

Between $5^n$ and $2^n$, the base $5 > 2$ grows exponentially faster, so $5^n$ is the dominant term. Factor $5^n$ out from inside the $n$-th root:

$$
\sqrt[n]{5^n+2^n} = \sqrt[n]{5^n\left(1 + \left(\frac{2}{5}\right)^n\right)} = \sqrt[n]{5^n}\cdot\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 5\sqrt[n]{1 + \left(\frac{2}{5}\right)^n}.
$$

### 2. Bounding and Evaluating the Limit

Since $0 < \left(\frac{2}{5}\right)^n < 1$ for all $n \ge 1$, we have

$$
1 < 1 + \left(\frac{2}{5}\right)^n < 2.
$$

Taking the $n$-th root preserves inequalities for positive numbers, so multiplying by $5$ gives

$$
5 < 5\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} < 5\sqrt[n]{2}.
$$

Because $\lim_{n\to\infty}\sqrt[n]{2} = 1$, the right-hand bound satisfies $\lim_{n\to\infty} 5\sqrt[n]{2} = 5$. By the **squeeze theorem**:

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n} = 5.
$$

*(Note: one may also bound the original expression directly without factoring as $5 = \sqrt[n]{5^n} < \sqrt[n]{5^n+2^n} < \sqrt[n]{2\cdot 5^n} = 5\sqrt[n]{2} \to 5$.)*

### 3. Why the Transformation Differs from Polynomial Quotients

- In a quotient of polynomials $\frac{P(n)}{Q(n)}$, dividing numerator and denominator by $n^k$ cancels powers directly between top and bottom and leaves finite ratios of coefficients.
- Here there is **exponential** growth inside an **$n$-th root** ($\sqrt[n]{\cdot} = (\cdot)^{1/n}$). Factoring out the faster-growing exponential $5^n$ leaves $\left(\frac{2}{5}\right)^n \to 0$ inside the root, while taking the $n$-th root turns the dominant factor $5^n$ into the constant base $5$ and compresses the residual factor $\sqrt[n]{1+(2/5)^n}$ toward $1$.

