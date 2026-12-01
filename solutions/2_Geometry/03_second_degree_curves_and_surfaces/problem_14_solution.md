## Question

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Solution

### 1. First Surface: $x^2 + y^2 = z^2$ (Circular Cone)

- **Horizontal cross-sections ($z=c$):** Substituting $z=c$ gives $x^2+y^2=c^2$.
  - For $c \neq 0$, this is a **circle** of radius $r(c) = |c|$ centered at $(0,0,c)$.
  - For $c = 0$, $x^2+y^2=0$ gives the single vertex point $(0,0,0)$.
- **Cross-section $x=0$:** $y^2 = z^2 \implies z = \pm y$, a pair of **intersecting straight lines** through the origin in the $yz$-plane.
- **Cross-section $y=0$:** $x^2 = z^2 \implies z = \pm x$, a pair of **intersecting straight lines** through the origin in the $xz$-plane.

### 2. Second Surface: $x^2 + y^2 = 4$ (Circular Cylinder)

- **Horizontal cross-sections ($z=c$):** Substituting $z=c$ leaves the equation unchanged: $x^2+y^2=4 = 2^2$. For **every** $c\in\mathbb{R}$, the cross-section is a **circle of constant radius $r = 2$** centered at $(0,0,c)$.
- **Cross-section $x=0$:** $y^2 = 4 \implies y = \pm 2$, a pair of **parallel vertical lines** ($y=2$ and $y=-2$) in the $yz$-plane.
- **Cross-section $y=0$:** $x^2 = 4 \implies x = \pm 2$, a pair of **parallel vertical lines** ($x=2$ and $x=-2$) in the $xz$-plane.

### 3. Sketches

```text
   Cone: x^2+y^2 = z^2              Cylinder: x^2+y^2 = 4
       (radius = |z|)                   (radius = 2)

       \     |     /                    |   |   |
        \ (==+==) /                     | (===) |
         \   |   /                      |   |   |
          \  |  /                       |   |   |
    ---------*--------- z=0        -----+---+---+----- z=0
          /  |  \                       |   |   |
         /   |   \                      |   |   |
        / (==+==) \                     | (===) |
       /     |     \                    |   |   |
```

### 4. Why the Radius Depends on $z$ in One Case and Is Constant in the Other

- In $x^2 + y^2 = z^2$, the variable $z$ appears **explicitly** in the equation: the radial distance $\sqrt{x^2+y^2}$ from the $z$-axis is constrained to equal $|z|$. Moving vertically along $z$ changes the allowable horizontal radius linearly, producing a **cone** that narrows to a point at $z=0$ and flares outward as $|z|$ grows.
- In $x^2 + y^2 = 4$, the variable $z$ **does not appear** in the equation at all (it is completely unconstrained). Any point $(x,y)$ satisfying $x^2+y^2=4$ remains on the surface for all $z\in\mathbb{R}$, so translating the base circle vertically generates a **cylinder** of unchanging radius $2$.

