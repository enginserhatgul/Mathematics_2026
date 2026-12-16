## Question

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

### 1. First Limit: $\lim_{n\to\infty}\frac{3n+1}{n^2+4}$

The numerator has degree $1$ and the denominator has degree $2$. Divide both the numerator and denominator by $n^2$ (the highest power in the denominator):

$$
\frac{3n+1}{n^2+4} = \frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}}.
$$

As $n\to\infty$, $\frac{3}{n}\to 0$, $\frac{1}{n^2}\to 0$, and $\frac{4}{n^2}\to 0$, so

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4} = \frac{0 + 0}{1 + 0} = 0.
$$

### 2. Second Limit: $\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}$

The numerator has degree $3$ and the denominator has degree $2$. Divide both the numerator and denominator by $n^2$ (the highest power in the denominator):

$$
\frac{2n^3-n}{5n^2+1} = \frac{2n-\frac{1}{n}}{5+\frac{1}{n^2}}.
$$

As $n\to\infty$, the numerator $2n - \frac{1}{n} \to +\infty$, while the denominator $5 + \frac{1}{n^2} \to 5 > 0$. Therefore:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty.
$$

### 3. Comparison and General Rule on Polynomial Degrees

In the first limit, the denominator grows strictly faster than the numerator ($n^2$ versus $n$), pulling the quotient to $0$. In the second limit, the numerator grows strictly faster than the denominator ($n^3$ versus $n^2$), causing the quotient to grow without bound.

In general, for a rational sequence $\frac{P(n)}{Q(n)}$ where $P(n) = a_p n^p + \dots + a_0$ ($a_p\neq 0$) has degree $p$ and $Q(n) = b_q n^q + \dots + b_0$ ($b_q\neq 0$) has degree $q$:

- **If $p < q$:** the denominator dominates, so $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = 0$.
- **If $p = q$:** both grow at the same rate, so $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$.
- **If $p > q$:** the numerator dominates, so the sequence diverges to $+\infty$ if $\frac{a_p}{b_q} > 0$, or to $-\infty$ if $\frac{a_p}{b_q} < 0$.

