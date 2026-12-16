## Question

For

$$
f(x)=x^4-4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Solution

### 1. Symmetry, Intercepts, and First Derivative

Since $f(-x) = f(x)$, $f$ is an **even** function defined on $\mathbb{R}$. Its zeros satisfy $x^2(x^2-4)=0$, giving $(-2,0)$, $(0,0)$, and $(2,0)$.

Compute the first derivative:

$$
f'(x) = 4x^3 - 8x = 4x(x^2 - 2) = 4x(x - \sqrt{2})(x + \sqrt{2}).
$$

Setting $f'(x) = 0$ gives three critical points: $x = -\sqrt{2}$, $x = 0$, and $x = \sqrt{2}$.

Sign analysis of $f'(x)$:

- $(-\infty, -\sqrt{2})$: $f'(x) < 0$ (strictly decreasing),
- $(-\sqrt{2}, 0)$: $f'(x) > 0$ (strictly increasing),
- $(0, \sqrt{2})$: $f'(x) < 0$ (strictly decreasing),
- $(\sqrt{2}, +\infty)$: $f'(x) > 0$ (strictly increasing).

Evaluate $f$ at the critical points:

- $f(-\sqrt{2}) = (-\sqrt{2})^4 - 4(-\sqrt{2})^2 = 4 - 8 = -4$: **local (and global) minimum** at $(-\sqrt{2},\,-4)$.
- $f(0) = 0$: **local maximum** at $(0,\,0)$.
- $f(\sqrt{2}) = (\sqrt{2})^4 - 4(\sqrt{2})^2 = 4 - 8 = -4$: **local (and global) minimum** at $(\sqrt{2},\,-4)$.

### 2. Second Derivative, Convexity/Concavity, and Inflection Points

Compute the second derivative:

$$
f''(x) = 12x^2 - 8 = 4(3x^2 - 2).
$$

Set $f''(x) = 0$:

$$
3x^2 - 2 = 0 \implies x^2 = \frac{2}{3} \implies x = \pm\sqrt{\frac{2}{3}} = \pm\frac{\sqrt{6}}{3}.
$$

Sign analysis of $f''(x)$:

- **Convex (concave up, $f''(x) > 0$):** on $\left(-\infty,\,-\sqrt{\frac{2}{3}}\right)$ and on $\left(\sqrt{\frac{2}{3}},\,+\infty\right)$.
- **Concave (concave down, $f''(x) < 0$):** on $\left(-\sqrt{\frac{2}{3}},\,\sqrt{\frac{2}{3}}\right)$.

Since $f''(x)$ changes sign at both $x = -\sqrt{\frac{2}{3}}$ and $x = \sqrt{\frac{2}{3}}$, both are **inflection points**. Evaluate $f$:

$$
f\left(\pm\sqrt{\frac{2}{3}}\right) = \left(\frac{2}{3}\right)^2 - 4\left(\frac{2}{3}\right) = \frac{4}{9} - \frac{24}{9} = -\frac{20}{9} \approx -2.22.
$$

Thus the inflection points are

$$
I_1 = \left(-\sqrt{\frac{2}{3}},\,-\frac{20}{9}\right), \qquad I_2 = \left(\sqrt{\frac{2}{3}},\,-\frac{20}{9}\right).
$$

### 3. Sketch Marking All Features

```text
               y
       *       ^       *
       |       |       |
  (-2,0)*------*------*(2,0)  ---> x
        \    (0,0)    /       (local max at (0,0))
     I_1 *   /   \   * I_2    (inflection points at +-sqrt(2/3), -20/9)
          \_/     \_/
      (-sqrt2,-4) (sqrt2,-4)  (global minima)
```

