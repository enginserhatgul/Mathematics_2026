## Question

Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

### 1. Reduction to Canonical Form by Completing the Square

Group the terms by coordinate and move the constant term to the right-hand side:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2.
$$

Complete the square for each coordinate (adding $(-2)^2=4$, $1^2=1$, and $(-3)^2=9$ to both sides):

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9.
$$

Factor each trinomial into a square:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16 = 4^2.
$$

### 2. Center and Radius

Comparing with $(x-x_0)^2 + (y-y_0)^2 + (z-z_0)^2 = R^2$:

- **Center:** $C = (2,\,-1,\,3)$.
- **Radius:** $R = \sqrt{16} = 4$.

### 3. Two Points on the Sphere and Verification

Move $R=4$ units from $C=(2,-1,3)$ along two coordinate directions:

- $P_1 = (2 + 4,\,-1,\,3) = (6,\,-1,\,3)$,
- $P_2 = (2,\,-1,\,3 + 4) = (2,\,-1,\,7)$.

**Verification in the original equation $x^2+y^2+z^2-4x+2y-6z-2=0$:**

- At $P_1 = (6,-1,3)$:

$$
6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 46 - 46 = 0.
$$

*(Canonical check: $(6-2)^2 + (-1+1)^2 + (3-3)^2 = 16$.)*

- At $P_2 = (2,-1,7)$:

$$
2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2 = 4 + 1 + 49 - 8 - 2 - 42 - 2 = 54 - 54 = 0.
$$

*(Canonical check: $(2-2)^2 + (-1+1)^2 + (7-3)^2 = 16$.)*

Both points satisfy both forms of the sphere equation.
