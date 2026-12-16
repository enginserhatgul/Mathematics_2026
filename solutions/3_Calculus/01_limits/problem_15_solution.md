## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

### 1. Chosen Sequence: $a_n = \frac{4n^2-3n+1}{2n^2+5n-7}$ (Exercise 1)

Compute $a_n$ for increasing values of $n \ge 2$ (noting $n=1$ has denominator $2+5-7=0$):

- $n = 2$: $a_2 = \frac{16-6+1}{8+10-7} = \frac{11}{11} = 1.0000$.
- $n = 5$: $a_5 = \frac{100-15+1}{50+25-7} = \frac{86}{68} \approx 1.2647$.
- $n = 10$: $a_{10} = \frac{400-30+1}{200+50-7} = \frac{371}{243} \approx 1.5267$.
- $n = 100$: $a_{100} = \frac{40000-300+1}{20000+500-7} = \frac{39701}{20493} \approx 1.9373$.
- $n = 1000$: $a_{1000} = \frac{4000000-3000+1}{2000000+5000-7} = \frac{3997001}{2004993} \approx 1.9935$.

```text
  a_n
   ^
 2 + - - - - - - - - - - - - * - - - * - - (limit = 2)
   |                    *
   |          *
 1 + *  *
   +----+-----+----+---------+-------+----> n
        2     5   10        100     1000
```

### 2. Chosen Function: $f(x) = \frac{\sqrt{x}-2}{x-4}$ as $x\to 4$ (Exercise 8)

Select points $x = (2+h)^2$ approaching $4$ from both sides so that $\sqrt{x} = 2+h$ is exact:

| $x$ (left of $4$) | $f(x)$ | $x$ (right of $4$) | $f(x)$ |
| :--- | :--- | :--- | :--- |
| $3.61$ ($1.9^2$) | $\frac{-0.1}{-0.39} \approx 0.25641$ | $4.41$ ($2.1^2$) | $\frac{0.1}{0.41} \approx 0.24390$ |
| $3.9601$ ($1.99^2$) | $\frac{-0.01}{-0.0399} \approx 0.25063$ | $4.0401$ ($2.01^2$) | $\frac{0.01}{0.0401} \approx 0.24938$ |
| $3.996001$ ($1.999^2$) | $\frac{-0.001}{-0.003999} \approx 0.25006$ | $4.004001$ ($2.001^2$) | $\frac{0.001}{0.004001} \approx 0.24994$ |

```text
     f(x)
      ^
 0.25 +-------o-------   (open hole at x = 4, height 0.25)
      |       :
    0 +-------+------> x
      0       4
```

### 3. Comparison with Analytical Results and Why Observation Is Not Proof

- **Comparison:** The table for $a_n$ climbs slowly toward $2$ (still $1.9373$ at $n=100$), agreeing with the analytical limit $\lim_{n\to\infty} a_n = 2$ found in Exercise 1. Similarly, $f(x)$ approaches $0.25$ from above on the left and from below on the right, matching $\lim_{x\to 4} f(x) = \frac{1}{4}$ from Exercise 8.
- **Why finite calculations or a sketch do not prove existence:**
  1. A limit makes a universal claim about **infinitely many** points: for every $\varepsilon > 0$, there must exist a threshold ($N$ for sequences, $\delta > 0$ for functions) beyond which *every* term/value stays within $\varepsilon$ of the limit.
  2. Any finite table tests only isolated sample values; the expression could oscillate wildly or diverge outside the sampled points (for instance, at even smaller $|x-4|$ or beyond $n=1000$).
  3. A sketch has finite resolution and cannot distinguish between $0.25$, $0.2500001$, or tiny oscillations/jumps smaller than a pixel. Only an algebraic transformation and limit laws prove that the limit exists and equals its exact value.

