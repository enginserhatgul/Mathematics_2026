## Question

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

### 1. Recognizing the Indeterminate Form and Conjugating

As $n\to\infty$, both $\sqrt{n^2+5n}\to\infty$ and $n\to\infty$, so the expression has the indeterminate form $\infty-\infty$.

Multiply and divide by the conjugate expression $\sqrt{n^2+5n}+n$ (which is positive for all $n\ge 1$):

$$
\sqrt{n^2+5n}-n = \frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n}.
$$

Apply the difference-of-squares identity $(a-b)(a+b)=a^2-b^2$ to the numerator:

$$
\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} = \frac{5n}{\sqrt{n^2+5n}+n}.
$$

### 2. Evaluating the Resulting Quotient Limit

Since $n > 0$, factor $n = \sqrt{n^2}$ out of the square root in the denominator and divide numerator and denominator by $n$:

$$
\frac{5n}{\sqrt{n^2\left(1+\frac{5}{n}\right)}+n} = \frac{5n}{n\left(\sqrt{1+\frac{5}{n}}+1\right)} = \frac{5}{\sqrt{1+\frac{5}{n}}+1}.
$$

Taking the limit as $n\to\infty$, since $\frac{5}{n}\to 0$:

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \frac{5}{\sqrt{1+0}+1} = \frac{5}{1+1} = \frac{5}{2}.
$$

### 3. Why Conjugation Removes the Difficulty

In the original form $\sqrt{n^2+5n}-n$, two unbounded quantities are subtracted, so their leading $n$ terms cancel in a hidden way. Multiplying by the conjugate uses $(a-b)(a+b)=a^2-b^2$ to eliminate the square root from the numerator, canceling $n^2 - n^2 = 0$ explicitly and exposing the linear residual $5n$, while leaving a **sum** $\sqrt{n^2+5n}+n$ of positive terms in the denominator where no cancellation occurs.

