## Question

Recognize the curves

$$
x^2+y^2=9,
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1,
$$

$$
y^2=8x,
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

### 1. Curve 1: $x^2+y^2=9$

- **Recognition:** Both $x^2$ and $y^2$ appear with equal positive coefficients ($1$) and equal positive constant on the right ($9 = 3^2$). This is the canonical equation of a **circle** centered at the origin.
- **Key Features:**
  - Center: $(0,0)$.
  - Radius: $r = \sqrt{9} = 3$.
  - Axis intercepts: $(3,0)$, $(-3,0)$, $(0,3)$, and $(0,-3)$.

```text
          y
          ^
       3 -+-   * (0,3)
        / | \
  (-3,0)*-+-*-* (3,0) -> x
        \ | /
      -3 -+-   * (0,-3)
```

### 2. Curve 2: $\frac{x^2}{16}+\frac{y^2}{9}=1$

- **Recognition:** Both $x^2$ and $y^2$ appear with positive signs (sum of squares equal to $1$), but with **unequal** positive denominators $16 = 4^2$ and $9 = 3^2$. This identifies an **ellipse** centered at the origin.
- **Key Features:**
  - Center: $(0,0)$.
  - Semiaxes: $a = 4$ along the $x$-axis and $b = 3$ along the $y$-axis (stretched horizontally since $4 > 3$).
  - Vertices / intercepts: $(\pm 4, 0)$ and $(0, \pm 3)$.

```text
            y
            ^
        3  -+-     * (0,3)
          / | \
  (-4,0) *--+--* (4,0) -> x
          \ | /
       -3  -+-     * (0,-3)
```

### 3. Curve 3: $y^2=8x$

- **Recognition:** Only one variable ($y$) is squared while the other ($x$) appears linearly with a positive coefficient ($8$). This is the canonical equation of a **parabola** symmetric about the $x$-axis.
- **Key Features:**
  - Vertex: $(0,0)$.
  - Axis of symmetry: the $x$-axis ($y=0$).
  - Opening direction: to the right ($x \ge 0$, because $8x = y^2 \ge 0$).
  - Key points: at $x=2$, $y^2=16 \implies (2,4)$ and $(2,-4)$ (focal parameter $2p=8 \implies p=4$, focus at $(2,0)$, directrix $x=-2$).

```text
          y
          ^       * (2,4)
          |     *
          |   *
          *-----------> x
        (0,0) *
          |     *
          |       * (2,-4)
```

### 4. Curve 4: $\frac{x^2}{9}-\frac{y^2}{4}=1$

- **Recognition:** Both $x^2$ and $y^2$ appear, but with **opposite signs** ($+x^2/9$ and $-y^2/4$) equal to $+1$. This identifies a **hyperbola** centered at the origin.
- **Key Features:**
  - Center: $(0,0)$.
  - Opening direction: horizontally along the $x$-axis (since setting $y=0$ gives real solutions $x=\pm 3$, whereas $x=0$ gives $-y^2/4 = 1$, no real solution).
  - Vertices ($x$-intercepts): $(-3,0)$ and $(3,0)$; no $y$-intercepts.
  - Asymptotes (obtained from $\frac{x^2}{9}-\frac{y^2}{4}=0$): $y = \pm\frac{2}{3}x$.

```text
         \   y   /
          \  ^  /
       *   \ | /   *
      (-3,0)*+* (3,0) -> x
       *   / | \   *
          /  |  \
         /   |   \
```

