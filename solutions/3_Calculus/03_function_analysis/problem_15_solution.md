## Question

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

### 1. Finding the Error in the Student's Reasoning

Knowing only the zeros $x = -1$ and $x = 1$ of $f'(x)$ tells you where $f'(x) = 0$, **not** whether $f'(x)$ is positive or negative on the intervals between and outside those zeros. Both $3(x-1)(x+1)$ and $-3(x-1)(x+1)$ have the exact same zeros $\pm 1$, yet they have completely opposite signs on every interval.

**The student's error:** The student assumed that a quadratic is "positive between its zeros and negative outside them," which applies only to a **downward-opening** parabola (negative leading coefficient). Here $f'(x) = 3(x-1)(x+1) = 3x^2 - 3$ has a **positive** leading coefficient ($+3 > 0$), so it opens **upward**—it is positive outside the roots and negative between them. *(Also note that even if the signs had been negative outside $(-1,1)$, writing $(-\infty,-1)\cup(1,\infty)$ as a single decreasing region is risky because monotonicity should be stated separately on each interval.)*

### 2. Correct Sign Chart for $f'(x) = 3(x-1)(x+1)$

Analyze the factors $(x-1)$ and $(x+1)$ (with positive multiplier $3 > 0$):

| Interval | Sign of $x + 1$ | Sign of $x - 1$ | Sign of $f'(x) = 3(x-1)(x+1)$ |
| :--- | :--- | :--- | :--- |
| $(-\infty,\,-1)$ | $-$ | $-$ | $+$ (positive) |
| $(-1,\,1)$ | $+$ | $-$ | $-$ (negative) |
| $(1,\,+\infty)$ | $+$ | $+$ | $+$ (positive) |

### 3. Correct Monotonicity and Character of the Extrema

- **Strictly increasing:** on $(-\infty, -1]$ and on $[1, +\infty)$.
- **Strictly decreasing:** on $[-1, 1]$.
- **At $x = -1$:** $f'$ changes sign from $+$ to $-$, so $f$ has a **local maximum** at $(-1,\,f(-1)) = (-1,\,2)$.
- **At $x = 1$:** $f'$ changes sign from $-$ to $+$, so $f$ has a **local minimum** at $(1,\,f(1)) = (1,\,-2)$.

### 4. Verification Using Test Points in Each Interval

Substitute one simple test point from the interior of each interval into $f'(x) = 3(x-1)(x+1)$:

- **Interval $(-\infty, -1)$, test point $x = -2$:**

$$
f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = +9 > 0,
$$

confirming $f$ is strictly increasing on $(-\infty, -1)$.

- **Interval $(-1, 1)$, test point $x = 0$:**

$$
f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0,
$$

confirming $f$ is strictly decreasing on $(-1, 1)$.

- **Interval $(1, +\infty)$, test point $x = 2$:**

$$
f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = +9 > 0,
$$

confirming $f$ is strictly increasing on $(1, +\infty)$.

