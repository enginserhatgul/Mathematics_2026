## Question

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

### 1. Proposed Equation

A simple equation satisfying all three properties is the **circular paraboloid**:

$$
z = x^2 + y^2.
$$

*(More generally, $z = k(x^2 + y^2)$ for any positive constant $k > 0$ also works; $k=1$ is the simplest choice.)*

### 2. Step-by-Step Justification

Check each required geometric property against $z = x^2 + y^2$:

1. **Cross-section $z=0$ is a point:**
   Setting $z=0$ gives

$$
x^2 + y^2 = 0.
$$

Since $x^2 \ge 0$ and $y^2 \ge 0$, the only real solution is $x=0$ and $y=0$, which is the single point $(0,0,0)$.

2. **For $z>0$, the cross-sections $z = c = \mathrm{const}$ are circles with increasing radius:**
   Setting $z = c > 0$ gives

$$
x^2 + y^2 = c = \left(\sqrt{c}\right)^2.
$$

In each plane $z=c>0$, this is a circle centered on the $Oz$-axis at $(0,0,c)$ with radius $r(c) = \sqrt{c}$. As $c > 0$ increases, $r(c) = \sqrt{c}$ strictly increases. *(Furthermore, for $z<0$ there are no real solutions, matching a surface starting at $z=0$ and rising for $z>0$.)*

3. **Vertical cross-sections through the $Oz$-axis are parabolas:**
   Any vertical plane containing the $Oz$-axis can be parameterized in cylindrical coordinates by fixing an angle $\theta_0$ so that $(x,y) = (s\cos\theta_0,\, s\sin\theta_0)$ for $s\in\mathbb{R}$. Substituting into $z = x^2 + y^2$ yields

$$
z = s^2\cos^2\theta_0 + s^2\sin^2\theta_0 = s^2.
$$

In particular, setting $y=0$ gives the parabola $z=x^2$ in the $xz$-plane, and setting $x=0$ gives the parabola $z=y^2$ in the $yz$-plane. Every vertical slice through the $Oz$-axis is a congruent upward parabola $z = s^2$.

