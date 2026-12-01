## Question

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Solution

### 1. First Surface: $z = x^2 + y^2$ (Circular / Elliptic Paraboloid)

- **Cross-section $x=0$:** Substituting $x=0$ gives $z = y^2$, a **parabola** in the $yz$-plane with vertex $(0,0,0)$ opening **upward** ($z \ge 0$).
- **Cross-section $y=0$:** Substituting $y=0$ gives $z = x^2$, an identical **parabola** in the $xz$-plane with vertex $(0,0,0)$ opening **upward**.
- **Cross-sections $z=c$:**
  - $c > 0$: $x^2 + y^2 = c$, a **circle** of radius $\sqrt{c}$ centered at $(0,0,c)$.
  - $c = 0$: $x^2 + y^2 = 0$, the single point $(0,0,0)$ (global minimum).
  - $c < 0$: empty (no real points).

```text
          z
          ^
     \    |    /    <- circular cross-sections z = c > 0
      \  (O)  /
       \  |  /
        \ | /       <- upward parabolas in x=0 and y=0
         \|/
    ------*------> x,y
        (0,0,0)
```

### 2. Second Surface: $z = x^2 - y^2$ (Hyperbolic Paraboloid)

- **Cross-section $x=0$:** Substituting $x=0$ gives $z = -y^2$, a **parabola** in the $yz$-plane with vertex $(0,0,0)$ opening **downward** ($z \le 0$).
- **Cross-section $y=0$:** Substituting $y=0$ gives $z = x^2$, a **parabola** in the $xz$-plane with vertex $(0,0,0)$ opening **upward** ($z \ge 0$).
- **Cross-sections $z=c$:**
  - $c > 0$: $x^2 - y^2 = c$, a **hyperbola** opening along the $\pm x$-direction (vertices $(\pm\sqrt{c}, 0, c)$).
  - $c = 0$: $x^2 - y^2 = 0 \implies (x-y)(x+y) = 0$, a pair of **intersecting lines** $y = x$ and $y = -x$ in the plane $z=0$.
  - $c < 0$: $y^2 - x^2 = |c|$, a **hyperbola** opening along the $\pm y$-direction (vertices $(0, \pm\sqrt{|c|}, c)$).

```text
              z
              ^
        \     |     /    <- y=0 opens UP (z = x^2)
         \    |    /
          \   *   /
           \ / \ /
            *---*        <- saddle at (0,0,0)
           / \ / \
          /   |   \      <- x=0 opens DOWN (z = -y^2)
```

### 3. Summary of Key Differences

- In $z=x^2+y^2$, both vertical coordinate slices bend upward, creating a **bowl** bounded below at $z=0$ with circular level curves.
- In $z=x^2-y^2$, the $xz$-slice bends upward while the $yz$-slice bends downward, creating a **saddle surface** extending to all heights $z\in\mathbb{R}$ with hyperbolic level curves.

