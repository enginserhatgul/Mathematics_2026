## Question

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

### 1. Dividing by the Highest Power of $n$

Both the numerator and denominator are polynomials of degree $2$ in $n$. For $n\neq 0$, factor out $n^2$ from both the numerator and the denominator (equivalently, divide every term by $n^2$):

$$
\frac{4n^2-3n+1}{2n^2+5n-7} = \frac{n^2\left(4-\frac{3}{n}+\frac{1}{n^2}\right)}{n^2\left(2+\frac{5}{n}-\frac{7}{n^2}\right)} = \frac{4-\frac{3}{n}+\frac{1}{n^2}}{2+\frac{5}{n}-\frac{7}{n^2}}.
$$

### 2. Evaluating the Limit

As $n\to\infty$, the reciprocal terms satisfy

$$
\lim_{n\to\infty}\frac{3}{n} = 0, \qquad \lim_{n\to\infty}\frac{1}{n^2} = 0, \qquad \lim_{n\to\infty}\frac{5}{n} = 0, \qquad \lim_{n\to\infty}\frac{7}{n^2} = 0.
$$

Applying the limit laws for sums and quotients (since the denominator limit is $2\neq 0$):

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = \frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2.
$$

### 3. Why the Highest-Degree Terms Determine the Result

As $n$ becomes arbitrarily large, $n^2$ grows much faster than $n$ and $1$: the ratios $\frac{-3n}{4n^2} = -\frac{3}{4n}$ and $\frac{1}{4n^2}$ shrink to zero, so the lower-degree terms contribute a vanishingly small relative correction compared to the leading terms $4n^2$ and $2n^2$. Factoring out $n^2$ cancels the common growth factor, leaving only the ratio of the leading coefficients $\frac{4}{2} = 2$.

