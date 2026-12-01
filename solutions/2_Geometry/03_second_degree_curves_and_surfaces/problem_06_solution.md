## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

### 1. Completing the Square and Canonical Form

Group the $x$-terms and $y$-terms, factor out their leading coefficients, and move the constant term to the right-hand side:

$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11.
$$

Complete the square inside each pair of parentheses:

$$
\begin{aligned}
x^2 - 4x &= (x - 2)^2 - 4, \\
y^2 + 2y &= (y + 1)^2 - 1.
\end{aligned}
$$

Substitute these back into the equation:

$$
\begin{aligned}
4\bigl((x - 2)^2 - 4\bigr) + 9\bigl((y + 1)^2 - 1\bigr) &= 11 \\
4(x - 2)^2 - 16 + 9(y + 1)^2 - 9 &= 11 \\
4(x - 2)^2 + 9(y + 1)^2 &= 11 + 16 + 9 \\
4(x - 2)^2 + 9(y + 1)^2 &= 36.
\end{aligned}
$$

Divide both sides by $36$:

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1.
$$

### 2. Center and Semiaxis Lengths

Comparing with $\frac{(x-x_0)^2}{a^2} + \frac{(y-y_0)^2}{b^2} = 1$:

- **Type:** Shifted ellipse.
- **Center:** $C = (2,\,-1)$.
- **Semiaxis lengths:** $a = \sqrt{9} = 3$ (parallel to the $x$-axis) and $b = \sqrt{4} = 2$ (parallel to the $y$-axis).

### 3. Center Substitution Check

Evaluate the left-hand side $L(x,y) = 4x^2 + 9y^2 - 16x + 18y - 11$ at the center $(x,y) = (2,-1)$:

$$
L(2,-1) = 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = 25 - 61 = -36.
$$

This is fully consistent with the completed-square form: rewriting the equation as

$$
L(x,y) = 4(x - 2)^2 + 9(y + 1)^2 - 36 = 0
$$

shows that at the center $(2,-1)$ both squared terms vanish, so $L(2,-1)$ must equal $-36$ (the negative of the right-hand constant $36$ before dividing by $36$).

