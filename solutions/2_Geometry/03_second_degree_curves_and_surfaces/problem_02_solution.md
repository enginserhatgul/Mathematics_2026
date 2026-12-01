## Question

Reduce

$$
x^2+y^2-6x+4y-3=0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

## Solution

### 1. Reduction to Canonical Form by Completing the Square

Group the $x$-terms and $y$-terms and move the constant to the right-hand side:

$$
(x^2 - 6x) + (y^2 + 4y) = 3.
$$

Complete the square for each variable separately (adding $\left(\frac{-6}{2}\right)^2 = 9$ for $x$ and $\left(\frac{4}{2}\right)^2 = 4$ for $y$ to both sides):

$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4.
$$

Factor the perfect squares:

$$
(x - 3)^2 + (y + 2)^2 = 16 = 4^2.
$$

### 2. Center and Radius

Comparing with the canonical circle equation $(x - x_0)^2 + (y - y_0)^2 = r^2$:

- **Center:** $C = (3,\,-2)$.
- **Radius:** $r = \sqrt{16} = 4$.

### 3. Selecting Two Simple Points and Checking Both Forms

Choose points obtained by moving $r=4$ units horizontally or vertically from the center $(3,-2)$:

- $P_1 = (3 + 4,\,-2) = (7,\,-2)$,
- $P_2 = (3,\,-2 + 4) = (3,\,2)$.

**Check $P_1 = (7,-2)$:**

- Canonical form $(x-3)^2 + (y+2)^2 = 16$:

$$
(7-3)^2 + (-2+2)^2 = 4^2 + 0^2 = 16.
$$

- General form $x^2+y^2-6x+4y-3=0$:

$$
7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 53 - 53 = 0.
$$

**Check $P_2 = (3,2)$:**

- Canonical form $(x-3)^2 + (y+2)^2 = 16$:

$$
(3-3)^2 + (2+2)^2 = 0^2 + 4^2 = 16.
$$

- General form $x^2+y^2-6x+4y-3=0$:

$$
3^2 + 2^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 21 - 21 = 0.
$$

Both points satisfy both equations.
