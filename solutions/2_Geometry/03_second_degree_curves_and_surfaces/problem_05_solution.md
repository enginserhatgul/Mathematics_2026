## Question

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### 1. Intercepts with the $x$-Axis

Set $y=0$ in $\frac{x^2}{16} - \frac{y^2}{9} = 1$:

$$
\frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = \pm 4.
$$

Thus the $x$-intercepts (the vertices of the hyperbola) are $(-4,0)$ and $(4,0)$.

*(Note: setting $x=0$ gives $-\frac{y^2}{9}=1$, which has no real solution, so the curve does not cross the $y$-axis.)*

### 2. Asymptotes

For $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ with $a=4$ and $b=3$, the asymptotes satisfy $\frac{x^2}{16} - \frac{y^2}{9} = 0$:

$$
\frac{y^2}{9} = \frac{x^2}{16} \implies y = \pm\frac{3}{4}x.
$$

### 3. Sketch

```text
          \     y     /
           \    ^    /   y = (3/4)x
        *   \   |   /   *
             \  |  /
     (-4,0) *---+---* (4,0)  ---> x
             /  |  \
        *   /   |   \   *
           /    |    \   y = -(3/4)x
          /     |     \
```

### 4. Why Asymptotes Describe the Behavior Far from the Center

Solve the hyperbola equation for $y$ in terms of $x$ (for $|x| \ge 4$):

$$
y^2 = 9\left(\frac{x^2}{16} - 1\right) = \frac{9}{16}x^2\left(1 - \frac{16}{x^2}\right) \implies y = \pm\frac{3}{4}|x|\sqrt{1 - \frac{16}{x^2}}.
$$

When $|x|$ becomes very large (far from the origin), the fraction $\frac{16}{x^2}$ approaches $0$, so $\sqrt{1 - \frac{16}{x^2}} \to 1$. Even stronger, for the positive branch ($x>0, y>0$):

$$
\frac{3}{4}x - y = \frac{3}{4}\left(x - \sqrt{x^2-16}\right) = \frac{3}{4}\cdot\frac{16}{x + \sqrt{x^2-16}} = \frac{12}{x + \sqrt{x^2-16}} \xrightarrow[x\to\infty]{} 0.
$$

Therefore, the vertical distance between the branches of the hyperbola and the lines $y = \pm\frac{3}{4}x$ shrinks to $0$ as $|x|\to\infty$.

