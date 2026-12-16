## Question

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

### 1. One-Sided Limits as $x\to 2$

- **Right-hand limit ($x\to 2^+$):** When $x$ approaches $2$ from the right ($x > 2$), the denominator $x - 2$ is strictly positive and approaches $0$ ($x - 2 \to 0^+$). Dividing the positive numerator $1$ by arbitrarily small positive numbers makes the fraction grow without bound:

$$
\lim_{x\to 2^+}\frac{1}{x-2} = +\infty.
$$

- **Left-hand limit ($x\to 2^-$):** When $x$ approaches $2$ from the left ($x < 2$), the denominator $x - 2$ is strictly negative and approaches $0$ ($x - 2 \to 0^-$). Dividing $+1$ by arbitrarily small negative numbers yields arbitrarily large negative values:

$$
\lim_{x\to 2^-}\frac{1}{x-2} = -\infty.
$$

### 2. Existence of the Two-Sided Limit

The two-sided limit $\lim_{x\to 2}\frac{1}{x-2}$ **does not exist**. Not only is the function unbounded near $x=2$ (so no finite limit exists), but even in the extended real sense the two sides tend to opposite infinities ($-\infty \neq +\infty$).

### 3. Vertical Asymptote and Graph Interpretation

Because at least one one-sided limit at $x=2$ is infinite, the vertical line

$$
x = 2
$$

is a **vertical asymptote** of $f(x)=\frac{1}{x-2}$. *(Moreover, as $x\to\pm\infty$, $f(x)\to 0$, so $y=0$ is a horizontal asymptote.)*

```text
          y
          ^   |
          |   | *
          |   | *       (x -> 2+, f(x) -> +inf)
          |   |  *
          |   |    *  *
    ------+---*-------------> x
       * *|   |  x = 2
         *|   |
          *   |         (x -> 2-, f(x) -> -inf)
          *   |
```

