## Question

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### 1. First Equation: $4x^2+9y^2-8x+36y+4=0$

Group the $x$-terms and $y$-terms and factor out the leading coefficients:

$$
4(x^2 - 2x) + 9(y^2 + 4y) = -4.
$$

Complete the square for each variable:

$$
\begin{aligned}
x^2 - 2x &= (x - 1)^2 - 1, \\
y^2 + 4y &= (y + 2)^2 - 4.
\end{aligned}
$$

Substitute back and simplify:

$$
\begin{aligned}
4\bigl((x - 1)^2 - 1\bigr) + 9\bigl((y + 2)^2 - 4\bigr) &= -4 \\
4(x - 1)^2 - 4 + 9(y + 2)^2 - 36 &= -4 \\
4(x - 1)^2 + 9(y + 2)^2 &= 36.
\end{aligned}
$$

Divide both sides by $36$ to reach canonical form:

$$
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1.
$$

- **Curve Type:** Shifted **ellipse** (because both squared terms are added with unequal positive denominators $9$ and $4$).
- **Key Features:**
  - Center: $C = (1,\,-2)$.
  - Semiaxes: $a = \sqrt{9} = 3$ (along the $x$-direction) and $b = \sqrt{4} = 2$ (along the $y$-direction).
  - Horizontal vertices: $(1\pm 3,\,-2) = (-2,\,-2)$ and $(4,\,-2)$.
  - Vertical co-vertices: $(1,\,-2\pm 2) = (1,\,0)$ and $(1,\,-4)$ (notice $(1,0)$ touches the $x$-axis!).

```text
               y
               ^
      ---------+---* (1,0) ---------> x
               | /   \
    (-2,-2) *--+--C(1,-2)---* (4,-2)
               | \   /
               |   * (1,-4)
```

### 2. Second Equation: $4x^2+y^2=z^2$

First examine all principal cross-sections directly from the equation:

1. **Horizontal cross-sections ($z=c$):**
   Substituting $z=c$ gives

$$
4x^2 + y^2 = c^2.
$$

   - **When $c=0$:** $4x^2+y^2=0 \implies x=0$ and $y=0$, yielding the single point $(0,0,0)$.
   - **When $c \neq 0$:** Dividing both sides by $c^2 > 0$ gives

$$
\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1, \qquad z = c.
$$

     Each horizontal slice is an **ellipse** centered at $(0,0,c)$ with semiaxis $\frac{|c|}{2}$ along the $x$-axis and $|c|$ along the $y$-axis. Thus every elliptical cross-section is **twice as wide along the $y$-axis as along the $x$-axis**, and both semiaxes grow linearly with $|c|$.

2. **Vertical cross-section $x=0$:**
   Setting $x=0$ yields

$$
y^2 = z^2 \implies z = \pm y.
$$

   In the $yz$-plane, the slice consists of **two straight lines** passing through $(0,0,0)$ with slopes $\pm 1$ (making a $45^\circ$ angle with the $z$-axis).

3. **Vertical cross-section $y=0$:**
   Setting $y=0$ yields

$$
4x^2 = z^2 \implies z = \pm 2x.
$$

   In the $xz$-plane, the slice consists of **two steeper straight lines** passing through $(0,0,0)$ with slopes $\pm 2$.

- **Surface Identification:** Because horizontal slices at $z=c\neq 0$ are similar ellipses scaling linearly with $|c|$ around a single apex $(0,0,0)$, and vertical slices through the origin are pairs of intersecting straight lines (steeper in $x$ than in $y$), the surface is a **double elliptic cone** centered at $(0,0,0)$ opening along the $z$-axis (compressed by a factor of $2$ in the $x$-direction relative to the $y$-direction).

```text
          z
          ^
       \  |  /      <- elliptic cross-sections z = c != 0
      ( ==+== )        (semiaxis |c|/2 in x, |c| in y)
        \ | /
         \|/        <- lines z = +-2x (y=0) and z = +-y (x=0)
    ------*------> x, y
         /|\
        / | \
      ( ==+== )
       /  |  \
```

