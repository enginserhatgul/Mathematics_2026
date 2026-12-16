## Question

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

### 1. Applying a Trigonometric Identity

Direct substitution at $x=0$ yields $\frac{1-\cos 0}{0^2} = \frac{0}{0}$.

Use the half-angle identity $\cos x = 1 - 2\sin^2\left(\frac{x}{2}\right)$, rearranged as

$$
1 - \cos x = 2\sin^2\left(\frac{x}{2}\right).
$$

Substitute this into the fraction:

$$
\frac{1-\cos x}{x^2} = \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}.
$$

### 2. Reducing to the Fundamental Trigonometric Limit

Rewrite $x^2 = 4\left(\frac{x}{2}\right)^2$ so that the denominator matches the squared sine argument $\left(\frac{x}{2}\right)^2$:

$$
\frac{2\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2} = \frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2.
$$

Let $u = \frac{x}{2}$. As $x\to 0$, $u\to 0$, so by the fundamental trigonometric limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$:

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2} = \frac{1}{2}\left(\lim_{u\to 0}\frac{\sin u}{u}\right)^2 = \frac{1}{2}\cdot 1^2 = \frac{1}{2}.
$$

*(Alternative verification using the Pythagorean identity without half-angles: multiplying numerator and denominator by $1+\cos x$ gives $\frac{1-\cos^2 x}{x^2(1+\cos x)} = \left(\frac{\sin x}{x}\right)^2\cdot\frac{1}{1+\cos x} \to 1^2\cdot\frac{1}{1+1} = \frac{1}{2}$.)*

