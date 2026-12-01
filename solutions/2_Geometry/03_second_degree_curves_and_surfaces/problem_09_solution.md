## Question

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Solution

### 1. Identification and Semiaxis Lengths

Comparing $\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1$ with the canonical ellipsoid equation $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_0^2} = 1$, this surface is an **ellipsoid** centered at $(0,0,0)$ with semiaxis lengths:

- along the $x$-axis: $a = \sqrt{9} = 3$,
- along the $y$-axis: $b = \sqrt{4} = 2$,
- along the $z$-axis: $c_0 = \sqrt{16} = 4$.

### 2. Cross-Section $z=0$

Setting $z=0$ gives

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1, \qquad z = 0.
$$

This is an **ellipse** lying in the $xy$-plane, centered at $(0,0,0)$, with semiaxes $3$ along $x$ and $2$ along $y$ (the horizontal equator of the ellipsoid).

### 3. Behavior of Cross-Sections $z=c$ for $|c|<4$

Substitute $z=c$ (with $|c|<4$) into the equation:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}.
$$

Since $|c|<4$, we have $\frac{c^2}{16} < 1$, so the scale factor $k(c) = 1 - \frac{c^2}{16}$ satisfies $0 < k(c) \le 1$. Dividing both sides by $k(c)$ gives

$$
\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1, \qquad z = c.
$$

For every $c\in(-4,4)$, the horizontal slice $z=c$ is an **ellipse** centered at $(0,0,c)$ with semiaxes:

$$
a(c) = 3\sqrt{1 - \frac{c^2}{16}}, \qquad b(c) = 2\sqrt{1 - \frac{c^2}{16}}.
$$

- **Size evolution:** The ellipse is largest at $c=0$ (with semiaxes $3$ and $2$). As $|c|$ increases from $0$ toward $4$, both semiaxes shrink symmetrically toward $0$, while maintaining the constant aspect ratio $\frac{a(c)}{b(c)} = \frac{3}{2}$.
- **Boundary behavior:** At $c=\pm 4$, the right-hand side vanishes and the cross-sections collapse to the single vertices $(0,0,4)$ and $(0,0,-4)$; for $|c|>4$, the intersection is empty.

