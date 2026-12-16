## Question

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

### 1. Rationalizing the Numerator

Direct substitution of $x=4$ yields $\frac{\sqrt{4}-2}{4-4} = \frac{0}{0}$. Note the domain requirement $x\ge 0$ and $x\neq 4$.

Multiply both the numerator and denominator by the conjugate $\sqrt{x}+2$ (which is positive for all $x\ge 0$):

$$
\frac{\sqrt{x}-2}{x-4} = \frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)} = \frac{x-4}{(x-4)(\sqrt{x}+2)}.
$$

### 2. Canceling and Evaluating the Limit

For $x\neq 4$ (and $x\ge 0$), cancel the common factor $x-4$:

$$
\frac{x-4}{(x-4)(\sqrt{x}+2)} = \frac{1}{\sqrt{x}+2}.
$$

Now take the limit as $x\to 4$:

$$
\lim_{x\to 4}\frac{\sqrt{x}-2}{x-4} = \lim_{x\to 4}\frac{1}{\sqrt{x}+2} = \frac{1}{\sqrt{4}+2} = \frac{1}{2+2} = \frac{1}{4}.
$$

### 3. Comparison with Exercise 3

Both Exercise 3 and this problem use the exact same algebraic mechanism: multiplying by the conjugate $\sqrt{A}+B$ to invoke $( \sqrt{A}-B )(\sqrt{A}+B) = A - B^2$, which removes the square root causing hidden cancellation. In Exercise 3, conjugation transformed an $\infty-\infty$ difference of a sequence into an $\infty/\infty$ quotient; here, conjugation transforms a $0/0$ quotient of a function into a product where the vanishing factor $x-4$ cancels cleanly.

