## Question

Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$. Check

$$
u=u_{\parallel}+u_{\perp},\qquad u_{\perp}\cdot v=0.
$$

Explain why these are two independent checks of correctness.

## Solution

### 1. Parallel Component $u_{\parallel}$

The component of $u=(3,4)$ parallel to $v=(1,2)$ is the orthogonal projection of $u$ onto $v$. Compute the dot products:

$$
\begin{aligned}
u\cdot v &= 3\cdot 1 + 4\cdot 2 = 3 + 8 = 11, \\
v\cdot v &= 1^2 + 2^2 = 1 + 4 = 5.
\end{aligned}
$$

Therefore,

$$
u_{\parallel} = \mathrm{proj}_v\,u = \frac{u\cdot v}{v\cdot v}\,v = \frac{11}{5}(1,2) = \left(\frac{11}{5},\,\frac{22}{5}\right).
$$

### 2. Perpendicular Component $u_{\perp}$

Subtract $u_{\parallel}$ from $u$:

$$
u_{\perp} = u - u_{\parallel} = (3,4) - \left(\frac{11}{5},\,\frac{22}{5}\right) = \left(\frac{15}{5}-\frac{11}{5},\,\frac{20}{5}-\frac{22}{5}\right) = \left(\frac{4}{5},\,-\frac{2}{5}\right).
$$

### 3. Verification Checks

First check reconstruction:

$$
u_{\parallel} + u_{\perp} = \left(\frac{11}{5}+\frac{4}{5},\,\frac{22}{5}-\frac{2}{5}\right) = \left(\frac{15}{5},\,\frac{20}{5}\right) = (3,4) = u.
$$

Second check orthogonality:

$$
u_{\perp}\cdot v = \frac{4}{5}\cdot 1 + \left(-\frac{2}{5}\right)\cdot 2 = \frac{4}{5} - \frac{4}{5} = 0.
$$

### 4. Why These Are Two Independent Checks

- Checking $u_{\parallel}+u_{\perp}=u$ verifies **conservation of the vector** (no arithmetic mistake when subtracting), yet this equation alone would hold for *any* arbitrary split $u = a + (u-a)$, even if $a$ were not parallel to $v$ or $u-a$ were not perpendicular to $v$.
- Checking $u_{\perp}\cdot v = 0$ verifies the **geometric right-angle condition**, yet this alone would hold even if $u_{\perp}$ had the wrong length or $u_{\parallel}$ were omitted.

Together with the construction $u_{\parallel} = \lambda v$ (parallelism), both checks establish that the orthogonal decomposition is uniquely correct.
