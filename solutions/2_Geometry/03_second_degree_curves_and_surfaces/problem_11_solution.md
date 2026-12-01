## Question

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

### 1. Cross-Sections $z=c$ for Surface 1: $x^2+y^2-z^2=1$

Rewrite the equation at $z=c$ as

$$
x^2 + y^2 = 1 + c^2.
$$

Since $1 + c^2 \ge 1 > 0$ for **every** $c\in\mathbb{R}$, the cross-section **always exists** and is a circle of radius $R_1(c) = \sqrt{1 + c^2}$:

- $c = 0$: $x^2+y^2 = 1$ (circle of minimum radius $R_1(0) = 1$, the waist).
- $c = \pm 1$: $x^2+y^2 = 2$ (circle of radius $R_1(\pm 1) = \sqrt{2} \approx 1.41$).
- $c = \pm 2$: $x^2+y^2 = 5$ (circle of radius $R_1(\pm 2) = \sqrt{5} \approx 2.24$).
- $c = \pm 3$: $x^2+y^2 = 10$ (circle of radius $R_1(\pm 3) = \sqrt{10} \approx 3.16$).

### 2. Cross-Sections $z=c$ for Surface 2: $x^2+y^2-z^2=-1$

Rewrite the equation at $z=c$ as

$$
x^2 + y^2 = c^2 - 1.
$$

Here a real cross-section exists **if and only if** $c^2 - 1 \ge 0$, i.e., $|c| \ge 1$:

- $c = 0$: $x^2+y^2 = -1$ (**does not exist / empty**).
- $c = \pm\frac{1}{2}$: $x^2+y^2 = -\frac{3}{4}$ (**does not exist / empty**).
- $c = \pm 1$: $x^2+y^2 = 0$ (exists as a single point $(0,0,1)$ or $(0,0,-1)$, radius $R_2(\pm 1) = 0$).
- $c = \pm 2$: $x^2+y^2 = 3$ (circle of radius $R_2(\pm 2) = \sqrt{3} \approx 1.73$).
- $c = \pm 3$: $x^2+y^2 = 8$ (circle of radius $R_2(\pm 3) = 2\sqrt{2} \approx 2.83$).

### 3. Qualitative Comparison and Sketches

- **$x^2+y^2-z^2=1$ (Hyperboloid of One Sheet):** A single, connected hourglass-shaped surface. It never pinches off because the radius never drops below $1$, widening smoothly both above and below the neck at $z=0$.
- **$x^2+y^2-z^2=-1$ (Hyperboloid of Two Sheets):** Two completely disconnected, bowl-like sheets separated by an empty gap $-1 < z < 1$. One sheet opens upward for $z \ge 1$ (vertex $(0,0,1)$), and the other opens downward for $z \le -1$ (vertex $(0,0,-1)$).

```text
  Surface 1: x^2+y^2-z^2 = 1         Surface 2: x^2+y^2-z^2 = -1
       (One connected sheet)               (Two disconnected sheets)

         \       |       /                   \       |       /
          \  (=======)  /                     \  (=======)  /
           \     |     /                       \     *     /  (0,0,1)
            | (==+==) |  z=0 (r=1)          ---------+--------- z=0 (gap)
           /     |     \                       /     *     \  (0,0,-1)
          /  (=======)  \                     /  (=======)  \
         /       |       \                   /       |       /
```

