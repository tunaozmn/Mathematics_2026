# Exercise 10. Paraboloids

## Problem

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

> **Why this exercise:** teaches how to distinguish two basic types of paraboloids from their cross-sections.

## Method

To find a cross-section, substitute the equation of the cutting plane into the surface equation.

The planes $x=0$ and $y=0$ give vertical cross-sections. The planes $z=c$ give horizontal cross-sections at different heights.

We identify the resulting curves and use them to reconstruct the shape of each surface.

## Solution

### 1. Vertical cross-sections of the first surface

Consider

$$
z=x^2+y^2.
$$

Setting $x=0$ gives

$$
z=y^2.
$$

This is a parabola in the $yz$-plane, with vertex at the origin and opening in the positive $z$-direction.

Setting $y=0$ gives

$$
z=x^2.
$$

This is also an upward-opening parabola, now in the $xz$-plane.

Thus, both coordinate-plane cross-sections bend upward.

### 2. Horizontal cross-sections of the first surface

Setting $z=c$ gives

$$
x^2+y^2=c.
$$

The result depends on the sign of $c$:

- If $c>0$, the cross-section is a circle of radius $\sqrt{c}$, centered at $(0,0,c)$.
- If $c=0$, the cross-section consists only of the origin.
- If $c<0$, there are no real points, because $x^2+y^2$ cannot be negative.

For example, the sections at $z=1$ and $z=4$ are circles of radii $1$ and $2$.

Therefore, the surface is an elliptic paraboloid, specifically a circular paraboloid. It has vertex $(0,0,0)$ and opens upward around the $z$-axis.

### 3. Vertical cross-sections of the second surface

Now consider

$$
z=x^2-y^2.
$$

Setting $x=0$ gives

$$
z=-y^2.
$$

This is a parabola in the $yz$-plane, with vertex at the origin and opening in the negative $z$-direction.

Setting $y=0$ gives

$$
z=x^2.
$$

This is a parabola in the $xz$-plane opening in the positive $z$-direction.

Unlike the first surface, the two vertical cross-sections bend in opposite directions.

### 4. Horizontal cross-sections of the second surface

Setting $z=c$ gives

$$
x^2-y^2=c.
$$

If $c>0$, divide by $c$:

$$
\frac{x^2}{c}-\frac{y^2}{c}=1.
$$

This is a hyperbola in the plane $z=c$, with branches opening in the positive and negative $x$-directions. Its vertices are

$$
(\sqrt{c},0,c),\qquad (-\sqrt{c},0,c).
$$

If $c<0$, rewrite the equation as

$$
y^2-x^2=-c.
$$

Since $-c>0$, this gives

$$
\frac{y^2}{-c}-\frac{x^2}{-c}=1.
$$

The cross-section is now a hyperbola opening in the positive and negative $y$-directions. Its vertices are

$$
(0,\sqrt{-c},c),\qquad (0,-\sqrt{-c},c).
$$

If $c=0$, we obtain

$$
x^2-y^2=(x-y)(x+y)=0.
$$

Thus, the cross-section consists of two intersecting lines:

$$
y=x,\qquad y=-x,\qquad z=0.
$$

The surface is a hyperbolic paraboloid. It has a saddle point at the origin: it rises along the $x$-direction and falls along the $y$-direction.

### 5. Compare the surfaces and construct the sketches

For $z=x^2+y^2$, draw the two upward-opening vertical parabolas and horizontal circles that grow as $z$ increases. Together, they describe a bowl-shaped surface lying entirely in $z\geq0$.

For $z=x^2-y^2$, draw an upward-opening parabola in the $xz$-plane and a downward-opening parabola in the $yz$-plane. Join them smoothly to obtain a saddle-shaped surface extending both above and below $z=0$.

The main difference comes from the sign of the $y^2$ term. A sum of squares produces circular horizontal sections, while a difference of squares produces hyperbolas, except at $z=0$, where the section is a pair of lines.

## Verification

For the first surface, the points $(1,0,1)$ and $(0,1,1)$ satisfy

$$
1=1^2+0^2,\qquad 1=0^2+1^2.
$$

Both lie on the circular section at height $z=1$, consistent with the upward-opening shape.

For the second surface, the points $(1,0,1)$ and $(0,1,-1)$ satisfy

$$
1=1^2-0^2,\qquad -1=0^2-1^2.
$$

This confirms that the surface rises in one coordinate direction and falls in the other.

Finally, every point of the form $(t,t,0)$ or $(t,-t,0)$ satisfies the second surface equation because

$$
t^2-t^2=0,\qquad t^2-(-t)^2=0.
$$

Thus, the horizontal section at $z=0$ really consists of two intersecting lines.<img width="2160" height="1080" alt="problem_10_paraboloids" src="https://github.com/user-attachments/assets/c74de900-242d-45ea-b6e8-d0889dccf8a3" />
