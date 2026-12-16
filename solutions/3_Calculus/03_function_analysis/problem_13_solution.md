## Question

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Solution

### 1. Domain, Zeros, and Sign

The domain is given as $D_f = (0, +\infty)$.

- **Zero:** $f(x) = 0 \iff \ln x = 0 \iff x = 1$, giving the unique $x$-intercept $(1, 0)$.
- **Sign:** Since $x > 0$ on $D_f$:
  - $f(x) < 0$ on $(0, 1)$ (because $\ln x < 0$),
  - $f(x) > 0$ on $(1, +\infty)$ (because $\ln x > 0$).

### 2. Behavior at the Ends of the Domain (Asymptotes)

- **As $x\to 0^+$:** $\ln x \to -\infty$ and $\frac{1}{x} \to +\infty$, so their product tends to $-\infty$ (no indeterminate form):

$$
\lim_{x\to 0^+}\frac{\ln x}{x} = -\infty.
$$

Thus the $y$-axis ($x = 0$) is a **vertical asymptote**.

- **As $x\to +\infty$:** This is an $\frac{\infty}{\infty}$ indeterminate form. Applying l'Hôpital's rule:

$$
\lim_{x\to +\infty}\frac{\ln x}{x} = \lim_{x\to +\infty}\frac{1/x}{1} = 0.
$$

Thus $y = 0$ (the positive $x$-axis) is a **horizontal asymptote** approached from above ($f(x) > 0$ for $x > 1$).

### 3. Derivative, Monotonicity, and Maximum

Differentiate $f(x) = \frac{\ln x}{x}$ using the quotient rule for $x > 0$:

$$
f'(x) = \frac{\frac{1}{x}\cdot x - (\ln x)\cdot 1}{x^2} = \frac{1 - \ln x}{x^2}.
$$

Set $f'(x) = 0$:

$$
1 - \ln x = 0 \implies \ln x = 1 \implies x = e.
$$

Since $x^2 > 0$, the sign of $f'(x)$ follows $1 - \ln x$:
- **On $(0, e)$:** $\ln x < 1 \implies f'(x) > 0$ (strictly increasing).
- **On $(e, +\infty)$:** $\ln x > 1 \implies f'(x) < 0$ (strictly decreasing).

Therefore, $f$ attains its **global (and local) maximum** at $x = e$, with maximum value

$$
f(e) = \frac{\ln e}{e} = \frac{1}{e} \approx 0.368.
$$

*(Note: computing $f''(x) = \frac{2\ln x - 3}{x^3}$ shows an inflection point at $x = e^{3/2} \approx 4.48$, where concavity switches from concave down to concave up as the curve flattens toward $y=0$.)*

### 4. Sketch and Essential Information

```text
          y
          ^
      1/e +      * (e, 1/e) global max
          |    /    \    *
          |   /         *  *  (y -> 0+ as x -> +inf)
    0 ----+--*-----------------------> x
          | /(1,0)
          |/
          |   (x -> 0+, f(x) -> -inf)
```

**Information necessary for a correct sketch:**
1. The restricted domain $(0, +\infty)$ (nothing is drawn for $x \le 0$).
2. The vertical asymptote behavior $f(x)\to -\infty$ as $x\to 0^+$ and the single intercept $(1,0)$.
3. The exact peak at $\left(e, \frac{1}{e}\right)$ separating increasing and decreasing regions.
4. The horizontal asymptote $y = 0$ approached from above as $x\to +\infty$ (showing that the curve stays positive for $x > 1$ rather than dropping below the $x$-axis).

