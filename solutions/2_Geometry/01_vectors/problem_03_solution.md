## Question

For $v=(3,4)$ find a unit vector $e$ with the same direction and orientation. Check that $\|e\|=1$, reconstruct $v$ in the form $v=\|v\|e$, and explain what changes during normalization and what remains unchanged.

## Solution

### 1. Length of $v$ and Normalization

First compute the Euclidean length of $v=(3,4)$:

$$
\|v\| = \sqrt{3^2+4^2} = \sqrt{9+16} = \sqrt{25} = 5.
$$

A unit vector $e$ with the same direction and orientation as a nonzero vector $v$ is obtained by dividing $v$ by $\|v\|$:

$$
e = \frac{v}{\|v\|} = \frac{1}{5}(3,4) = \left(\frac{3}{5},\,\frac{4}{5}\right).
$$

### 2. Verification of Unit Length

Compute the norm of $e$:

$$
\|e\| = \sqrt{\left(\frac{3}{5}\right)^2+\left(\frac{4}{5}\right)^2} = \sqrt{\frac{9}{25}+\frac{16}{25}} = \sqrt{\frac{25}{25}} = \sqrt{1} = 1.
$$

### 3. Reconstruction of $v$

Multiplying the unit direction vector $e$ by the magnitude $\|v\|=5$ recovers $v$:

$$
\|v\|e = 5\left(\frac{3}{5},\,\frac{4}{5}\right) = (3,\,4) = v.
$$

### 4. Geometric Interpretation of Normalization

- **What changes:** The length (magnitude) is scaled from $\|v\|=5$ to $\|e\|=1$.
- **What remains unchanged:** Both the line of action (direction) and the pointing sense (orientation) remain identical, because $v$ is multiplied by the strictly positive scalar $\frac{1}{\|v\|}=\frac{1}{5}>0$.
