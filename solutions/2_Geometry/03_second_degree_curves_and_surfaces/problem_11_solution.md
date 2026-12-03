# Exercise 11. Two Similar Surfaces

## Problem

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

> **Why this exercise:** teaches how to recognize the shape of a surface from cross-sections instead of from a memorized catalog of names.

## Method

Substitute $z=c$ into each equation. The resulting equation has the form

$$
x^2+y^2=R.
$$

If $R>0$, the cross-section is a circle of radius $\sqrt{R}$ centered at $(0,0,c)$.

If $R=0$, the cross-section is a single point. If $R<0$, there are no real points.

By comparing the sections at different heights, we can reconstruct the shape of each surface.

## Solution

### 1. Cross-sections of the first surface

For

$$
x^2+y^2-z^2=1,
$$

setting $z=c$ gives

$$
x^2+y^2=1+c^2.
$$

Since $1+c^2>0$ for every real $c$, a circular cross-section exists at every height. Its radius is

$$
r_1(c)=\sqrt{1+c^2}.
$$

Some examples are:

| Height $c$ | Cross-section equation | Radius |
| --- | --- | --- |
| $-2$ | $x^2+y^2=5$ | $\sqrt{5}$ |
| $-1$ | $x^2+y^2=2$ | $\sqrt{2}$ |
| $0$ | $x^2+y^2=1$ | $1$ |
| $1$ | $x^2+y^2=2$ | $\sqrt{2}$ |
| $2$ | $x^2+y^2=5$ | $\sqrt{5}$ |

The smallest radius is $1$, occurring at $z=0$. As $|c|$ increases, the radius increases.

### 2. Shape of the first surface

The circular sections form one connected surface around the $z$-axis.

Its narrowest section is the circle

$$
x^2+y^2=1,\qquad z=0.
$$

The surface widens both above and below this circle. It is symmetric about the plane $z=0$, because the radii at $c$ and $-c$ are equal.

This is a hyperboloid of one sheet.

For the sketch, draw the central circle of radius $1$, then larger circles at positive and negative heights, and connect them smoothly. The surface has a narrow waist but never closes onto the $z$-axis.

### 3. Cross-sections of the second surface

For

$$
x^2+y^2-z^2=-1,
$$

setting $z=c$ gives

$$
x^2+y^2=c^2-1.
$$

We must distinguish three cases.

If $|c|>1$, then $c^2-1>0$, so the section is a circle with radius

$$
r_2(c)=\sqrt{c^2-1}.
$$

If $|c|=1$, then the radius is zero. The section consists of one point:

$$
(0,0,1)\quad\text{or}\quad(0,0,-1).
$$

If $|c|<1$, then $c^2-1<0$, so there are no real points.

Some examples are:

| Height $c$ | Cross-section equation | Section |
| --- | --- | --- |
| $-2$ | $x^2+y^2=3$ | Circle of radius $\sqrt{3}$ |
| $-1$ | $x^2+y^2=0$ | Point $(0,0,-1)$ |
| $0$ | $x^2+y^2=-1$ | No real points |
| $1$ | $x^2+y^2=0$ | Point $(0,0,1)$ |
| $2$ | $x^2+y^2=3$ | Circle of radius $\sqrt{3}$ |

### 4. Shape of the second surface

There are no points in the region

$$
-1<z<1.
$$

The surface therefore has two separate parts:

- an upper part beginning at $(0,0,1)$ and widening as $z$ increases;
- a lower part beginning at $(0,0,-1)$ and widening as $z$ decreases.

These parts are mirror images across the plane $z=0$.

This is a hyperboloid of two sheets.

For the sketch, mark the two vertices on the $z$-axis. Draw expanding circular sections above the upper vertex and below the lower vertex, leaving a gap between the two parts.

### 5. Compare the surfaces

Both surfaces are symmetric around the $z$-axis and across the plane $z=0$.

However, their horizontal sections behave differently:

- For the first surface, every height gives a circle, and the minimum radius is $1$.
- For the second surface, circular sections exist only when $|z|>1$, with single points at $z=\pm1$ and no points between them.

Thus, changing the right-hand side from $1$ to $-1$ changes a connected surface with a waist into two separate sheets.

## Verification

For the first surface, the point $(1,0,0)$ lies on the narrowest circle because

$$
1^2+0^2-0^2=1.
$$

At height $z=2$, the predicted radius is $\sqrt{5}$. The point $(\sqrt{5},0,2)$ satisfies

$$
(\sqrt{5})^2+0^2-2^2=5-4=1.
$$

For the second surface, both vertices satisfy the equation:

$$
0^2+0^2-(\pm1)^2=-1.
$$

At height $z=2$, the predicted radius is $\sqrt{3}$. Indeed,

$$
(\sqrt{3})^2+0^2-2^2=3-4=-1.
$$

Finally, setting $z=0$ in the second equation would require $x^2+y^2=-1$, which is impossible over the real numbers. This confirms the gap between its two sheets.<img width="1803" height="979" alt="problem_11_hyperboloids" src="https://github.com/user-attachments/assets/931f82cd-ff5f-45aa-82bb-16dd5d7b3fd4" />
